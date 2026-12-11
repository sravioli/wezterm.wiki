# Recipes

Each recipe is an override file: save it as `overrides/<any-name>.lua`. Files
can be combined, or merged into one table. See
[Customization](Customization#override-files) for the format.

---

## Changing the default colorscheme

Pick a theme with `<leader>p` then `c`: Lantern remembers it across restarts.
To set a fixed default instead:

```lua
-- overrides/theme.lua
---@type Override
return {
  config = function(config)
    local color = require("lantern.api").color
    color.apply_scheme(config, color.scheme "catppuccin-mocha", "catppuccin-mocha")
  end,
}
```

This wins over the picker on every start. For another Kanagawa variant,
`plugins = { kanagawa = { scheme = "dragon" } }` is enough.

Built-in schemes (29):

| Family     | Variants                                                                            |
| ---------- | ----------------------------------------------------------------------------------- |
| Kanagawa   | `kanagawa-wave`, `kanagawa-dragon`, `kanagawa-lotus`                                |
| Catppuccin | `catppuccin-mocha`, `catppuccin-macchiato`, `catppuccin-frappe`, `catppuccin-latte` |
| Tokyonight | `tokyonight-night`, `tokyonight-storm`, `tokyonight-moon`, `tokyonight-day`         |
| Rose Pine  | `rose-pine`, `rose-pine-moon`, `rose-pine-dawn`                                     |
| Nightfox   | `nightfox`, `nordfox`, `dawnfox`, `dayfox`, `duskfox`, `terafox`, `carbonfox`       |
| Bamboo     | `bamboo`, `bamboo-multiplex`, `bamboo-light`                                        |
| Poimandres | `poimandres`, `poimandres-storm`                                                    |
| Others     | `dracula`, `eldritch`, `hardhacker`                                                 |

---

## Moving the bars to the top

```lua
-- overrides/top.lua
---@type Override
return {
  plugins = { mosaic = { position = "top" } },
}
```

---

## Minimalist status bar

The mode, its key hints, the directory and the time:

```lua
-- overrides/minimal-bar.lua
---@type Override
return {
  plugins = {
    mosaic = {
      preset = "minimal",
      layout = {
        left = { "mode" },
        right = { "hints", { "cwd", "clock" } },
      },
    },
  },
}
```

---

## Adding system modules to the bar

mosaic ships `cpu`, `ram`, `network`, `disk`, `git` and more:

```lua
-- overrides/system-bar.lua
---@type Override
return {
  plugins = {
    mosaic = {
      layout = {
        left = { "leader", "zoomed", "workspace", "harbor.session", "mode" },
        center = { "notice" },
        right = { "hints", { "git", "cpu", "ram", "cwd", "clock", "battery" } },
      },
    },
  },
}
```

---

## Disabling the status bar entirely

```lua
-- overrides/no-bar.lua
---@type Override
return {
  opts = { events = { update_status = { enabled = false } } },
}
```

The tab bar then falls back to WezTerm's own.

---

## Adjusting window transparency

```lua
-- overrides/opacity.lua
---@type Override
return {
  opts = { config = { color = { opacity = 0.9 } } },
}
```

`0.0` is fully transparent, `1.0` opaque. The opacity picker (`<leader>p` then
`o`) changes it without a reload.

---

## Custom window padding

```lua
-- overrides/padding.lua
---@type Override
return {
  config = function(config)
    config.window_padding = { left = 10, right = 10, top = 10, bottom = 5 }
  end,
}
```

---

## Adding entries to the launch menu

```lua
-- overrides/launch-menu.lua
---@type Override
return {
  config = function(config)
    config.launch_menu = config.launch_menu or {}
    table.insert(config.launch_menu, { label = "Nushell", args = { "nu" } })
    table.insert(config.launch_menu, { label = "Python REPL", args = { "python3" } })
  end,
}
```

They appear when you press `<S-M-t>` or right-click the new tab button.

---

## Project folders for Harbor

[Harbor](https://github.com/sravioli/harbor.wz)'s picker (`<leader>o`) lists
the projects under `~/source`. To scan other folders:

```lua
-- overrides/projects.lua
---@type Override
return {
  plugins = {
    harbor = { sources = { projects = { roots = { "~/work", "~/oss" } } } },
  },
}
```

The list replaces the default, so include `~/source` if you still want it.

---

## Adding a direct GPU picker key

The GPU picker is already in Lantern mode (`<leader>p`, then `g`) and the
command palette. For one key:

```lua
-- overrides/gpu-key.lua
---@type Override
return {
  config = function(config)
    local lantern = require "lantern.api"
    require("chord.api").apply_overrides(config, {
      keys = { add = { { "<leader>g", lantern.light.gpu(), "GPU picker" } } },
    })
  end,
}
```

Plugin actions are bound from `config`: the `mappings` field is read before
the plugins load.

---

## Keymap recipes

### Disable one default binding

```lua
-- overrides/keys.lua
---@type Override
return {
  mappings = { keys = { disable = { "<C-S-l>" } } },
}
```

### Disable an entire mode

```lua
---@type Override
return {
  mappings = { key_tables = { window_mode = { enabled = false } } },
}
```

### Replace an existing mapping

```lua
local act = require("wezterm").action

---@type Override
return {
  mappings = {
    key_tables = {
      window_mode = {
        override = {
          ["v"] = { rhs = act.SplitHorizontal { domain = "CurrentPaneDomain" }, desc = "vsplit" },
        },
      },
    },
  },
}
```

### Keep only your own top-level keys

```lua
local act = require("wezterm").action

---@type Override
return {
  mappings = {
    enabled = { keys = false },
    keys = {
      add = {
        { "<leader>h", act.ActivateKeyTable { name = "help_mode", one_shot = true }, "help" },
      },
    },
  },
}
```

---

## Changing the leader key or its timeout

The leader is `<C-Space>` with a 1500 ms timeout:

```lua
-- overrides/leader.lua
---@type Override
return {
  config = function(config)
    config.leader = { key = "a", mods = "CTRL", timeout_milliseconds = 2000 }
  end,
}
```

---

## Forcing a GPU backend

```lua
-- overrides/gpu.lua
---@type Override
return {
  config = function(config)
    config.front_end = "OpenGL" -- or "WebGpu", "Software"
  end,
}
```

To keep one adapter, pick it in the GPU picker, or set it here:

```lua
config = function(config)
  local gpus = require("wezterm").gui.enumerate_gpus()
  config.webgpu_preferred_adapter = gpus[1]
end,
```

---

## Changing the font without the picker

```lua
-- overrides/font.lua
local wezterm = require "wezterm"

---@type Override
return {
  config = function(config)
    config.font = wezterm.font "JetBrains Mono"
    config.font_size = 12
    config.font_rules = {} -- drop the Monaspace rules for italic and bold
  end,
}
```

This wins over a font picked with Lantern on every start.

---

## Debug logging

```lua
-- overrides/debug.lua
---@type Override
return {
  log = { threshold = "DEBUG" },
}
```

Open the debug overlay (`<C-S-l>`) to read it. Turn logging off with
`log = { enabled = false }`.

---

## Community gallery

> This section is a placeholder for community-contributed setups. If you have a
> cool configuration or colorscheme, consider
> [contributing](Contributing) a screenshot and description!

<!-- Add community setups here:
### @username's setup
![Screenshot](url)
Description of what makes it unique.
-->
