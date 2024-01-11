# The [$/progress](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#progress) method

This plugin registers the `$/progress` method into Neovim's [vim.lsp.handlers](https://neovim.io/doc/user/lsp.html#vim.lsp.handlers) table (or use the `LspProgress` event for Neovim v0.10+),
once there's any lsp progress messages, the registered callback function will be invoked.

Here we use the producer/consumer design pattern:

- Producer: callback function registered on `$/progress` method (or `LspProgress` event). It receives lsp progress messages and saves in plugin context, then produces user event.
- Consumer: auto command listens to the user event, and get the lsp progress messages, then print to ui component, e.g. statusline.

That's why we provide two APIs:

- `setup`: register the callback `function(err, msg, ctx)` on `$/progress` method (or `LspProgress` event).
- `progress`: get the lsp progress messages.

And one user event:

- `LspProgressStatusUpdated`: once there's a message, callback function will emit this event to notify user.

# Data structure

One vim buffer (the file you edit) can have multiple lsp cilents, each lsp client can have multiple progress messages (each message has a unique token), each message is a time-based data series from beginning to end, e.g. the progress status.

Based on this scenario, we have a 2-layer hash table:

![lsp-progress1](https://github.com/linrongbin16/lsp-progress.nvim/assets/6496887/02344d8d-1503-48aa-bc35-2db9914e5866)

The layer-1 maps from a client id to a client, the layer-2 maps from a unique token to a message series.

# Performance

Formatting the 2-layer hash table is a **O(n \* m)** time complexity calculation.

> **n** is the active client count, **m** is the unique token count.

If we format message during statusline refreshing, it can lead to user operation blocking, which actually happened to me. Since I have installed over 10+ lsp servers for the super large git monorepo (much bigger than [linux kernel](https://github.com/torvalds/linux)), which belongs to the company I'm working for, which contains over 10+ programming languages.

There're 3 steps to optimize:

1. Add format cache to both message series layer and client layer:
   
   ![lsp-progress2](https://github.com/linrongbin16/lsp-progress.nvim/assets/6496887/3286cb60-2b57-47df-8008-53161587bf6a)

2. Split the **O(n \* m)** calculation on each series update. Every time a series updates, it will:

   1. On message series level, invokes the `series_format` function to format the messages and save to its `formatted` cache.
   2. On client level, invokes the `client_format` function to concatenate multiple message serieses formatted caches and save to its `formatted` cache.

3. When statusline refreshing, the `progress` function invokes the `format` function to concatenate the client level `formatted` caches, which is quite cheap and avoid blocking.

# Customization

There're 3 formatting functions that maximize customizations, from bottoms to tops they are:

## `series_format`

```lua
--- @param title string?
---     Message title.
--- @param message string?
---     Message body.
--- @param percentage integer?
---     Progress in percentage numbers: 0-100.
--- @param done boolean
---     Indicate whether this series is the last one in progress.
--- @return lsp_progress.SeriesFormatResult 
---     The returned value will be passed to function `client_format` as
---     one of the `series_messages` array, or ignored if return nil.
series_format = function(title, message, percentage, done)
```

Format the message series level data, the returned value will be passed to next level `client_format` function, as one of `series_messages` array parameter.

By default the returned string looks like:

```
formatting isort (100%) - done
formatting black (50%)
```

## `client_format`

```lua
--- @param client_name string
---     Client name.
--- @param spinner string
---     Spinner icon.
--- @param series_messages string[]|table[]
---     Messages array.
--- @return lsp_progress.ClientFormatResult
---     The returned value will be passed to function `format` as one of the
---     `client_messages` array, or ignored if return nil.
client_format = function(client_name, spinner, series_messages)
```

Format the client level data, the parameter `series_messages` is an array, each of them is returned from `series_format` function, the returned value will be passed to next level `format` function, as one of `client_messages` array parameter.

By default the returned string looks like:

```
[null-ls] ⣷ formatting isort (100%) - done, formatting black (50%)
```

## `format`

```lua
--- @param client_messages string[]|table[]
---     Client messages array.
--- @return string
---     The returned value will be returned as the result of `progress` API.
format = function(client_messages)
```

Format the top level data, the parameter `client_messages` is an array, each of them is returned from `client_format` function, the returned value will be passed as the result of `progress` API.

By default the returned string looks like:

```
 LSP [null-ls] ⣷ formatting isort (100%) - done, formatting black (50%)
```

> [!NOTE]
>
> There's no such requirement that these formatting functions have to return `string` value, actually you can return anything, e.g. `table`, `array`, `number`. But `nil` value will be ignored and throw away.

# Other enhancements

## Accurate spinning animation

The `$/progress` method doesn't guarantee when to update, but we want an accurate spinning animation, that keeps spinning in a fixed rate. Thus we schedule a background fixed-timeout loop job to update the spin icon (via emitting user event), implement with `vim.defer_fn` API and Lua closure.

## Decay last message

Lsp progress status can be really fast (appear and disappear in an instant), thus people cannot see it clearly. A decay time is set to cache the last message for a while. And during this decay, the animation still needs to keep spinning!

## Duplicate messages

Again in the super large mono git repository, which contains tens of programming languages (I installed even more LSP servers and formatters/linters via mason), using `javascript` and `jsx` (`react`) as fundamental frontend language, `flow` as static type checking. I have seen four duplicated `formatting (100%)` and `diagnostics (100%)` messages show at the same time, turns out they come from the multiple flow-cli background processes, which is quite noisy.

I introduced another hash table (simply map `title+message` to `token`) to detect the duplicates and reduce them.