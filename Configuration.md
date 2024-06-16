# Defaults

Huez comes with the following defaults, as implemented in source.

```lua
{
  path = vim.fs.normalize(vim.fn.stdpath("data") --[[@as string]]) .. "/huez",
  fallback = "default",
  suppress_messages = true,
  exclude = { "desert", "evening", "industry", "koehler", "morning", "murphy", "pablo", "peachpuff", "ron", "shine", "slate", "torte", "zellner", "blue", "darkblue", "delek", "quiet", "elflord", "habamax", "lunaperche", "zaibatsu", "wildcharm", "sorbet", "vim", },
  picker = {
    themes = {
      layout = "right",
      opts = {},
    },
    favorites = {
      layout = "right",
      opts = {},
    },
    live = {
      layout = "right",
      opts = {},
    },
    ensured = {
      layout = "right",
      opts = {},
    },
  },
}
```

### `path`
This is the **directory** *(not file path)*, where Huez will place it's files necessary for different functionalities across Huez.

### `fallback`
Fallback is a specific theme you would like to fallback to incase issue occurs with Huez *(assuming it's not an issue that would make lazy panic)*.

### `suppress_messages`
All `vim.notify` calls will not go through if this value is true. I would recommended leaving this as true if you use `:HuezLive` often and have notify-nvim installed, as it can be a bit overwhelming and distracting. If you use a different notification daemon, feel free to try turning this off and see if you'd rather have notifications enabled.

### `exclude`
A list of themes that come with neovim that not many people use and that are in my humble opinion, ugly.

### `picker`
Allows you to customize different aspects of each picker freely. Each picker name reflects the command name, for example...
```lua
-- picker opts for `:HuezLive`
picker = {
    live = {
       -- opts here
    }
}
```
#### `layout`
For the lazies out there who don't want to deal with telescope's opts for customizing pickers, I created 4 "presets" of layouts you can use, being "top", "bottom", "left", "right". I made sure these pickers were as out of the way as possible. Depending on the size of your monitor you may need to adjust these presets or create your own layout, see opts below.

#### `opts`
If a preset is not enough, or you just want to create your own layout. You can use telescopes customization opts, which you will need to find the docs for if you don't know about it already.
> NOTE: If you are using a preset, and you pass values into opts. Any values passed into opts will be *FORCEFULLY MERGED* into the presets values. aka, opts values take priority over preset values.