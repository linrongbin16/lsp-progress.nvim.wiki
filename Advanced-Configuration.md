Table of contents

- [Client count & names](#client-count-&-names)
- [Split LSP icon from message](#split-lsp-icon-from-message)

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

# Split LSP icon from message

Split the ` LSP` part away from lsp messages, and keep ` LSP` always in statusline.

https://github.com/linrongbin16/lsp-progress.nvim/assets/6496887/158bc4bc-31de-41d2-a177-03a5f1eb81c2

setup

```lua
require("lsp-progress").setup()
```

progress

```lua
local function LspIcon()
    return require("lsp-progress").progress({
        format = function(messages)
            return " LSP"
        end,
    })
end

local function LspMessage()
    return require("lsp-progress").progress({
        format = function(messages)
            return #messages > 0 and table.concat(messages, " ") or ""
        end,
    })
end

require("lualine").setup({
  sections = {
    lualine_c = {
      LspIcon,
      LspMessage,
    }
  },
  ...
})
```