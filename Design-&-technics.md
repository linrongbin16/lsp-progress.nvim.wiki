# The [$/progress](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#progress) method

This plugin registers the `$/progress` method into Neovim's [vim.lsp.handlers](https://neovim.io/doc/user/lsp.html#vim.lsp.handlers) table,
once there's any lsp progress messages, the registered callback function will be invoked.

Here we use a producer/consumer design pattern:

- Producer: callback function registered on `$/progress` method. It receives lsp progress messages and saves in plugin context, then produces user event.
- Consumer: auto command listens to the user event, and get the lsp progress messages, then print to ui component, e.g. statusline.

That's why this plugin provides two API:

- `setup`: register the callback function on `$/progress` method.
- `progress`: get the lsp progress messages.

And one user event:

- `LspProgressStatusUpdated`: once there's a message, callback function will emit this event to notify user.

# Data structure

# Accurate animation

# Performance