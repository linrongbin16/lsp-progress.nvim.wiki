# The [$/progress](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#progress) method

This plugin registers the `$/progress` method into Neovim's [vim.lsp.handlers](https://neovim.io/doc/user/lsp.html#vim.lsp.handlers) table,
once there's any lsp progress messages, the registered callback function will be invoked.

Here we use a producer/consumer design pattern:

- Producer: callback function registered on `$/progress` method. It receives lsp progress messages and saves in plugin context, then produces user event.
- Consumer: auto command listens to the user event, and get the lsp progress messages, then print to ui component, e.g. statusline.

That's why we provide two APIs:

- `setup`: register the callback function on `$/progress` method.
- `progress`: get the lsp progress messages.

And one user event:

- `LspProgressStatusUpdated`: once there's a message, callback function will emit this event to notify user.

# Data structure

One vim buffer (the file you edit) can have multiple lsp cilents, each lsp client can have multiple progress messages (each message has a unique token), each message is a time-based data series from beginning to end, e.g. the progress status.

Based on this scenario, we have a 2-layer hash table:

![lsp-progress-data-structure1](https://github.com/linrongbin16/lsp-progress.nvim/assets/6496887/cc882c03-d045-482a-8ddc-9cb45440a223)

The layer-1 maps from a client id to a client, the layer-2 maps from a unique token to a message series.

# Accurate animation

# Performance