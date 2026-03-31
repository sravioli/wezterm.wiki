# Recipes

Practical examples for common customization tasks. Each recipe is self-contained
and uses the [override system](Customization#using-the-override-system) so you
never have to edit core files.

---

## Changing the default colorscheme

Create an override (all opts overrides go through `overrides/opts/init.lua`):

```lua
-- overrides/opts/init.lua
return {
  config = {
    color = {
      default_schemes = {
        dark = "catppuccin-mocha",
        light = "catppuccin-latte",
      },
    },
  },
}
```

Available built-in schemes (29):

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

## Moving the tab/status bar to the top

```lua
-- overrides/opts/init.lua
return {
  statusbar = {
    position = "top",
  },
}
```

---

## Minimalist status bar

Show only the current directory and time:

```lua
-- overrides/opts/init.lua
return {
  statusbar = {
    layout = {
      left = { "mode" },
      right = { "cwd", "clock" },
    },
  },
}
```

---

## Disabling the status bar entirely

```lua
-- overrides/opts/init.lua
return {
  statusbar = {
    enabled = false,
  },
}
```

---

## Adjusting window transparency

```lua
-- overrides/opts/init.lua
return {
  config = {
    color = {
      opacity = 0.9,  -- 0.0 (fully transparent) to 1.0 (fully opaque)
    },
  },
}
```

---

## Custom window padding

```lua
-- overrides/config/init.lua
return {
  window_padding = {
    left = 10,
    right = 10,
    top = 10,
    bottom = 5,
  },
}
```

---

## Adding a new entry to the launch menu (Windows)

```lua
-- overrides/config/init.lua
return {
  launch_menu = {
    { label = "Nushell", args = { "nu" } },
    { label = "Python REPL", args = { "python3" } },
  },
}
```

These entries appear alongside the defaults when you press `Shift+Alt+T` or
right-click the new tab button.

---

## Adding a GPU picker keybinding

The GPU picker is already defined in `picker/gpu.lua` but isn't bound to a key
by default. To add it to pick mode, you'd modify `mappings/modes.lua` — but it's
easier to launch it from the command palette (`<C-S-p>`).

For a direct keybinding via overrides:

```lua
-- overrides/mappings/init.lua
return {
  keys = {
    add = {
      { "<leader>g", require("picker.gpu"):pick(), "gpu picker" },
    },
  },
}
```

---

## Keymap recipes

All keymap overrides belong in `overrides/mappings/init.lua`.

### Disable one default binding

```lua
-- overrides/mappings/init.lua
return {
  keys = {
    disable = { "<C-S-l>" },
  },
}
```

### Disable an entire key table

```lua
-- overrides/mappings/init.lua
return {
  key_tables = {
    window_mode = { enabled = false },
  },
}
```

### Disable all modal key tables

```lua
-- overrides/mappings/init.lua
return {
  enabled = {
    key_tables = false,
  },
}
```

### Replace an existing mapping

```lua
-- overrides/mappings/init.lua
local act = require("wezterm").action

return {
  key_tables = {
    window_mode = {
      override = {
        ["v"] = { rhs = act.SplitHorizontal { domain = "CurrentPaneDomain" }, desc = "vsplit" },
      },
    },
  },
}
```

### Disable all default `keys` and keep only your own

```lua
-- overrides/mappings/init.lua
local act = require("wezterm").action

return {
  enabled = {
    keys = false,
  },
  keys = {
    add = {
      { "<leader>h", act.ActivateKeyTable { name = "help_mode", one_shot = true }, "help" },
    },
  },
}
```

---

## Forcing a specific GPU backend

```lua
-- overrides/config/init.lua
return {
  front_end = "OpenGL",  -- Options: "WebGpu", "OpenGL", "Software"
}
```

For WebGpu with a specific adapter:

```lua
-- overrides/config/init.lua
local wezterm = require "wezterm"
local gpus = wezterm.gui.enumerate_gpus()

return {
  front_end = "WebGpu",
  webgpu_preferred_adapter = gpus[1],  -- Select first available
}
```

---

## Changing the font without the picker

```lua
-- overrides/config/init.lua
local wezterm = require "wezterm"

return {
  font = wezterm.font("JetBrains Mono NF"),
  font_size = 12,
  font_rules = {},  -- Clear default font rules for a clean start
}
```

---

## Customizing key timeout

The leader key has a 1000ms timeout by default. To change it:

```lua
-- overrides/config/init.lua
return {
  leader = {
    key = "Space",
    mods = "CTRL",
    timeout_milliseconds = 2000,  -- 2 seconds
  },
}
```

---

## Performance tuning for low-powered machines

1. **Reduce logging overhead:**

   ```lua
   -- overrides/opts/init.lua
   return {
     utils = {
       config = {
         log = { enabled = false },
       },
     },
   }
   ```

2. **Use a lighter GPU backend:**

   ```lua
   -- overrides/config/init.lua
   return {
     front_end = "OpenGL",
     webgpu_force_fallback_adapter = true,
   }
   ```

3. **Simplify the status bar:**

   ```lua
   -- overrides/opts/init.lua  (merge with the table above)
   return {
     statusbar = {
       layout = {
         left = { "mode" },
         right = { "clock" },
       },
     },
   }
   ```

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
