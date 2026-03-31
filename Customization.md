# Customization

This config is designed to be extended without editing core files. The primary
mechanisms are the **override system**, **custom keybindings**, **custom
pickers**, and **custom colorschemes**.

## Using the override system

The `overrides/` directory is git-ignored and supports four override targets.
Each target has an `init.lua` entry point that is loaded via `require`:

| Override                      | Entry point                    | What it overrides                        | Merge strategy                                 |
| ----------------------------- | ------------------------------ | ---------------------------------------- | ---------------------------------------------- |
| `overrides/config/init.lua`   | `require "overrides.config"`   | Final WezTerm config values (non-keymap) | `tbl.merge("force", final_config, overrides)`  |
| `overrides/opts/init.lua`     | `require "overrides.opts"`     | Option tables (`opts/`)                  | Deep merge with `"force"` (your values win)    |
| `overrides/events/init.lua`   | `require "overrides.events"`   | Event handler behavior                   | Loaded via `pcall`                             |
| `overrides/mappings/init.lua` | `require "overrides.mappings"` | `keys` + `key_tables` transformations    | Applied by `utils.keymapper.apply_overrides()` |

### Overriding options

Create `overrides/opts/init.lua`. The returned table must **mirror the structure
of `opts/`** and is deep-merged with `"force"` behavior (your values always
win).

**Option A - single `init.lua` with everything:**

```lua
-- overrides/opts/init.lua
return {
  config = {
    color = {
      opacity = 0.95,
      default_schemes = {
        dark = "catppuccin-mocha",
        light = "catppuccin-latte",
      },
    },
  },
  statusbar = {
    position = "top",
    layout = {
      left = { "mode" },
      right = { "cwd", "clock" },
    },
  },
  events = {
    augment_command_palette = { enabled = false },
  },
}
```

**Option B - multiple files mirroring `opts/` structure:**

```
overrides/opts/
  init.lua          -- aggregates sub-files
  config.lua        -- mirrors opts/config.lua
  statusbar.lua     -- mirrors opts/statusbar.lua
  events.lua        -- mirrors opts/events.lua
```

```lua
-- overrides/opts/init.lua
return {
  config = require "overrides.opts.config",
  statusbar = require "overrides.opts.statusbar",
  events = require "overrides.opts.events",
}
```

```lua
-- overrides/opts/config.lua
return {
  color = {
    default_schemes = {
      dark = "catppuccin-mocha",
      light = "catppuccin-latte",
    },
  },
}
```

```lua
-- overrides/opts/statusbar.lua
return {
  enabled = false,
}
```

### Overriding config values

Create `overrides/config/init.lua`. It must return a flat table of WezTerm
config keys. This table is merged onto the final config at
`Configuration:init()` time.

**Example - change window padding and font size:**

```lua
-- overrides/config/init.lua
return {
  window_padding = {
    left = 10,
    right = 10,
    top = 10,
    bottom = 5,
  },
  font_size = 12,
}
```

`overrides/config/init.lua` cannot define `keys` or `key_tables`. Use
`overrides/mappings/init.lua` for all keybinding changes.

### Overriding events

Create `overrides/events/init.lua`. It is loaded via `pcall` at the end of
`events/init.lua` (after all default events are registered). Its structure should
mirror the event registration pattern - requiring additional event modules:

```lua
-- overrides/events/init.lua
require "overrides.events.my-custom-event"
```

**To disable specific events**, use an opts override instead (since event
enabling is controlled by `opts/events.lua`):

```lua
-- overrides/opts/init.lua
return {
  events = {
    augment_command_palette = { enabled = false },
    update_status = { enabled = false },
  },
}
```

---

## Adding custom keybindings

Keybindings are defined in `mappings/default.lua` using Vim-style notation. The
keymapper automatically translates them to WezTerm's native format.

### Syntax reference

```
<C-a>       --> Ctrl+a
<S-Tab>     --> Shift+Tab
<M-CR>      --> Alt+Enter
<C-S-a>     --> Ctrl+Shift+a
<leader>w   --> Leader then w  (leader = Ctrl+Space)
<W-q>       --> Super/Windows+q
```

### Adding a binding

Edit `mappings/default.lua` and add an entry to the `mappings` table. Each entry
is `{ lhs, action, description }`:

```lua
local act = require("wezterm").action

-- In the mappings table:
{ "<C-S-d>", act.ShowDebugOverlay, "debug overlay" },
```

The `description` field is used by the hint system - entries with a non-empty
description appear in modal prompts. Set it to `""` to hide a binding from
hints.

### Adding bindings via overrides

Use the dedicated mappings override system in `overrides/mappings/init.lua`:

```lua
-- overrides/mappings/init.lua
local act = require("wezterm").action

return {
  enabled = {
    keys = true,
    key_tables = true,
  },

  keys = {
    disable = { "<C-S-l>" },
    override = {
      ["<C-S-d>"] = { rhs = act.ShowDebugOverlay, desc = "debug overlay" },
    },
    add = {
      { "<C-S-o>", act.ShowLauncherArgs { flags = "FUZZY" }, "launcher" },
    },
  },

  key_tables = {
    window_mode = {
      disable = { "q" },
      override = {
        ["v"] = { rhs = act.SplitHorizontal { domain = "CurrentPaneDomain" }, desc = "vsplit" },
      },
      add = {
        { "n", act.SpawnWindow, "new window" },
      },
    },
  },
}
```

`overrides/config/init.lua` cannot define `keys` or `key_tables`.

### Disabling all keymaps in one table

To disable an entire modal table:

```lua
-- overrides/mappings/init.lua
return {
  key_tables = {
    window_mode = { enabled = false },
  },
}
```

To disable all modal tables globally:

```lua
-- overrides/mappings/init.lua
return {
  enabled = {
    key_tables = false,
  },
}
```

---

## Creating custom pickers

Pickers wrap WezTerm's
[InputSelector](https://wezfurlong.org/wezterm/config/lua/keyassignment/InputSelector.html)
with a convenient API.

### Step 1: Define the picker

Create a file in `picker/` (e.g., `picker/my-picker.lua`):

```lua
local Picker = require "utils.picker"

return Picker.new {
  title = "My Picker",  -- Displayed in the selector UI
  name = "my-items",    -- Matches the assets subdirectory name
}
```

### Step 2: Create asset files

Create the assets directory `picker/assets/my-items/` and add one `.lua` file
per choice. Each file must return a table with `get()` and `activate()`:

```lua
-- picker/assets/my-items/example.lua
local M = {}

---Returns the choice label shown in the picker.
---@return string|{ id: string?, label: string|table? }
function M.get()
  return { id = "example", label = "Example Item" }
end

---Called when this choice is selected.
---@param Config table  The WezTerm config overrides table
---@param opts { window: table, pane: table, id: string?, label: string? }
function M.activate(Config, opts)
  -- Apply changes to Config
  Config.color_scheme = "Example Scheme"
  opts.window:set_config_overrides(Config)
end

return M
```

### Step 3: Register a keybinding

Add the picker to a key table or the default bindings. In pick mode
(`mappings/modes.lua`), the pattern is:

```lua
{ "m", require("picker.my-picker"):pick(), "my picker" },
```

### Picker options

The `Picker.new()` constructor accepts:

| Option           | Default              | Description                         |
| ---------------- | -------------------- | ----------------------------------- |
| `title`          | `"Pick a value"`     | Selector window title               |
| `name`           | -                    | Assets subdirectory name (required) |
| `sort_by`        | `"id"`               | Sort choices by `"id"` or `"label"` |
| `fuzzy`          | `true`               | Enable fuzzy matching               |
| `alphabet`       | `"1234567890abc..."` | Quick-select keys                   |
| `comp`           | -                    | Custom comparator function          |
| `format_choices` | -                    | Custom choice formatter             |

---

## Adding a colorscheme

### Using a built-in WezTerm scheme

If the scheme is already available in WezTerm, create a minimal asset file:

```lua
-- picker/assets/colorschemes/my-scheme.lua
local M = {}

function M.get()
  return { id = "My Scheme", label = "My Scheme" }
end

function M.activate(Config, opts)
  local color = require("utils.fn").color
  color.set_scheme(Config, nil, "My Scheme")
  opts.window:set_config_overrides(Config)
end

return M
```

### Using a custom color definition

For custom themes, define the full color table:

```lua
-- picker/assets/colorschemes/my-custom.lua
local M = {}

M.scheme = {
  foreground = "#c8d3f5",
  background = "#222436",
  cursor_bg = "#c8d3f5",
  cursor_border = "#c8d3f5",
  cursor_fg = "#222436",
  selection_bg = "#2d3f76",
  selection_fg = "#c8d3f5",
  ansi = { "#1b1d2b", "#ff757f", "#c3e88d", "#ffc777",
           "#82aaff", "#c099ff", "#86e1fc", "#828bb8" },
  brights = { "#444a73", "#ff757f", "#c3e88d", "#ffc777",
              "#82aaff", "#c099ff", "#86e1fc", "#c8d3f5" },
}

function M.get()
  return { id = "my-custom", label = "My Custom Theme" }
end

function M.activate(Config, opts)
  local color = require("utils.fn").color
  color.set_scheme(Config, nil, "my-custom")
  opts.window:set_config_overrides(Config)
end

return M
```

The colorscheme picker automatically renders inline color swatches from the
`ansi` and `brights` arrays.

---

## Adding a font family

Create a file in `picker/assets/fonts/`:

```lua
-- picker/assets/fonts/my-font.lua
local wezterm = require "wezterm"
local M = {}

function M.get()
  return { id = "My Font", label = "My Font NF" }
end

function M.activate(Config, opts)
  Config.font = wezterm.font("My Font NF")
  Config.font_size = 11
  -- Clear font rules if you don't need style variants:
  Config.font_rules = {}
  opts.window:set_config_overrides(Config)
end

return M
```

A `reset.lua` asset is provided to restore the default font configuration.

---

## Toggling event handlers

Each event handler can be individually enabled or disabled via `opts/events.lua`
(or its override):

```lua
-- opts/events.lua (or via overrides/opts/init.lua)
return {
  augment_command_palette = { enabled = true },
  format_window_title = { enabled = true },
  new_tab_button_click = { enabled = true },
  update_status = { enabled = true },
}
```

To disable a handler via overrides:

```lua
-- overrides/opts/init.lua
return {
  events = {
    update_status = { enabled = false },
  },
}
```

Set `enabled = false` for any handler you want to disable. The `format-tab-title`
event is always loaded regardless of this setting.

---

## Customizing the status bar

The status bar is configured in `opts/statusbar.lua`. Key options:

```lua
{
  enabled = true,           -- Set to false to disable entirely
  position = "bottom",      -- "bottom" or "top"
  fancy = false,            -- Use fancy (non-retro) tab bar
  flexible = true,          -- Enable responsive fallback rendering

  layout = {
    left = { "leader", "workspace", "mode" },
    right = { "keys", { "cwd", "hostname", "clock", "battery" } },
  },
}
```

Override via `overrides/opts/init.lua`:

```lua
-- overrides/opts/init.lua
return {
  statusbar = {
    position = "top",
    layout = {
      right = { "cwd", "clock" },
    },
  },
}
```

**Layout rules:**

- Items in the `left` or `right` arrays are rendered in order.
- Items wrapped in a nested table (e.g., `{ "cwd", "hostname" }`) form a
  **group** - the renderer distributes available width among group members using
  greedy best-fit.
- Available modules: `leader`, `workspace`, `mode`, `keys`, `cwd`, `hostname`,
  `clock`, `battery`.

See the [Architecture](Architecture) page for details on the budget-aware
rendering system and the 4-stop color palette.
