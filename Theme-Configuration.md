Huez checks for a theme configuration in a directory inside your neovim config, similiar to how Lazy checks for plugins using it's `import` property. Here's how to make sure Huez can see this directory.

```lua
require("huez").setup({
    theme_config_module="my.theme.directory"
})
```

Each of the theme files needs to be named after the theme(base theme name). You can find the name of your theme by checking the `huez` scheme selector. The theme file returns a table of type `Huez.ThemeConfig`. A sample is given below for `tokyonight`.

If you notice, `set_theme` has a function signature of `fun(theme: string): boolean` and always ends in a `vim.cmd.colorscheme` call.

This is to protect the colorscheme from being set, *(internally `pcall` is used along with value overriding)* to make sure that Huez falls back to the appropriate colorscheme if your config does not work.

```lua
---@type Huez.ThemeConfig
local M = {
    styles = { "moon", "day", "night", "storm" },
    set_theme = function(theme)
        ---@type tokyonight.Config
        local base_conf = {
            styles = {
                functions = { bold = true, italic = true },
                variables = { italic = true },
                keywords = { bold = true, italic = true },
            },
            on_colors = function(colors) end,
            on_highlights = function(highlights, colors)
                highlights["Type"] = { bold = true, italic = true }
                highlights["@string.javascript"] = { bold = true, italic = true, fg = colors.green }
            end,
        }

        require("tokyonight").setup(base_conf)
        vim.cmd("colorscheme " .. theme)
        return true
    end,
}
```

We can also add conditional themes within a theme. For example:

```lua
--- rose-pine.lua
---@type Huez.ThemeConfig
local M = {
    styles = { "dawn", "main", "moon" },
    set_theme = function(theme)
        local base_conf = {
            highlight_groups = {
                Comment = { italic = true },
                Keyword = { bold = true, italic = true },
                TelescopeSelectionCaret = { fg = "none", bg = "none" },
            },
            styles = {
                transparency = false,
            },
        }
        local additional_conf = {}

        -- Only add transaparency mode for darker themes
        if theme ~= "rose-pine-dawn" then
            additional_conf = vim.tbl_extend("force", additional_conf, {
                highlight_groups = {
                    TelescopeBorder = { fg = "highlight_high", bg = "none" },
                    TelescopeNormal = { bg = "none" },
                    TelescopePromptNormal = { bg = "base" },
                    TelescopeResultsNormal = { fg = "subtle", bg = "none" },
                    TelescopeSelection = { fg = "text", bg = "base" },
                    TelescopeSelectionCaret = { fg = "rose", bg = "rose" },
                },
                styles = {
                    transparency = true,
                },
            })
        end
        require("rose-pine").setup(vim.tbl_deep_extend("force", base_conf, additional_conf))
        vim.cmd("colorscheme " .. theme)
        return true
    end,
}
```