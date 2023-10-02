Table of contents

- [Client count & names](#client-count--names)
- [Permanent LSP icon](#permanent-lsp-icon)
- [Show green check on message complete](#show-green-check-on-message-complete)

# Client count & names

Show active lsp clients count and names.

https://github.com/linrongbin16/lsp-progress.nvim/assets/6496887/e925871f-c46d-4dd5-9492-de20d8fb11b3

setup:

```lua
require("lsp-progress").setup()
```

progress:

```lua
return require("lsp-progress").progress({
    format = function(messages)
        local active_clients = vim.lsp.get_active_clients()
        local client_count = #active_clients
        if #messages > 0 then
            return " LSP:"
                .. client_count
                .. " "
                .. table.concat(messages, " ")
        end
        if #active_clients <= 0 then
            return " LSP:" .. client_count
        else
            local client_names = {}
            for i, client in ipairs(active_clients) do
                if client and client.name ~= "" then
                    table.insert(client_names, "[" .. client.name .. "]")
                    print(
                        "client[" .. i .. "]:" .. vim.inspect(client.name)
                    )
                end
            end
            return " LSP:"
                .. client_count
                .. " "
                .. table.concat(client_names, " ")
        end
    end,
})
```

# Permanent LSP icon

Split the ` LSP` part away from lsp messages, and keep ` LSP` always in statusline.

https://github.com/linrongbin16/lsp-progress.nvim/assets/6496887/158bc4bc-31de-41d2-a177-03a5f1eb81c2

setup

```lua
require("lsp-progress").setup()
```

progress

```lua
local function LspIcon()
    local active_clients_count = #vim.lsp.get_active_clients()
    return active_clients_count > 0 and " LSP" or ""
end

local function LspStatus()
    return require("lsp-progress").progress({
        format = function(messages)
            return #messages > 0 and table.concat(messages, " ") or ""
        end,
    })
end

require("lualine").setup({
  sections = {
    ...
    lualine_c = {
      LspIcon,
      LspStatus,
    }
  },
  ...
})
```

# Show green check on message complete

Show green check on lsp message complete, just like [fidget.nvim](https://github.com/j-hui/fidget.nvim) style.

Credit: [@ryanmsnyder](https://github.com/ryanmsnyder), see: https://github.com/linrongbin16/lsp-progress.nvim/discussions/59.

https://github.com/linrongbin16/lsp-progress.nvim/assets/6496887/fd60e24a-d31a-4d2a-8ec5-032c61e5701a

setup:

```lua
vim.cmd([[ hi LspProgressMessageCompleted ctermfg=Green guifg=Green ]])

require("lsp-progress").setup({
    series_format = function(title, message, percentage, done)
        local builder = {}
        local has_title = false
        local has_message = false
        if title and title ~= "" then
            table.insert(builder, title)
            has_title = true
        end
        if message and message ~= "" then
            table.insert(builder, message)
            has_message = true
        end
        if percentage and (has_title or has_message) then
            table.insert(builder, string.format("(%.0f%%%%)", percentage))
        end
        if done and (has_title or has_message) then
            table.insert(builder, "- done")
        end
        -- return table.concat(builder, " ")
        return { msg = table.concat(builder, " "), done = done }
    end,
    client_format = function(client_name, spinner, series_messages)
        if #series_messages == 0 then
            return nil
        end
        local builder = {}
        local done = true
        for _, series in ipairs(series_messages) do
            if not series.done then
                done = false
            end
            table.insert(builder, series.msg)
        end
        if done then
            spinner = "%#LspProgressMessageCompleted#✓%*" -- replace your check mark
        end
        return "["
            .. client_name
            .. "] "
            .. spinner
            .. " "
            .. table.concat(builder, ", ")
    end,
})
```

progress:

```lua
local function LspIcon()
    local active_clients_count = #vim.lsp.get_active_clients()
    return active_clients_count > 0 and " LSP" or ""
end

local function LspStatus()
    return require("lsp-progress").progress({
        format = function(messages)
            return #messages > 0 and table.concat(messages, " ") or ""
        end,
    })
end

require('lualine').setup({
  sections = {
    lualine_a = { "mode" },
    lualine_b = {
      "branch",
      "diff",
    },
    lualine_c = {
      "filename",
      "diagnostics",
      LspIcon,
      LspStatus,
    },
    ...
  }
})

vim.api.nvim_create_augroup("lualine_augroup", { clear = true })
vim.api.nvim_create_autocmd("User LspProgressStatusUpdated", {
    group = "lualine_augroup",
    callback = require("lualine").refresh,
})
```

