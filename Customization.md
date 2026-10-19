# Customization

You can change most behavior without editing core files. Use overrides for
local config, [Chord](https://github.com/sravioli/chord.wz) for keymaps,
[Lantern](https://github.com/sravioli/lantern.wz) for selectors, and
`opts/statusbar.lua` for status bar layout.

## Using the override system

The `overrides/` directory is git-ignored and supports four override targets.
Each target has an `init.lua` entry point that is loaded via `require`:

| Override                      | Entry point                    | What it overrides                        | Merge strategy                              |
| ----------------------------- | ------------------------------ | ---------------------------------------- | ------------------------------------------- |
| `overrides/config/init.lua`   | `require "overrides.config"`   | Final WezTerm config values (non-keymap) | `tbl.merge("force", final_config, overrides)` |
| `overrides/opts/init.lua`     | `require "overrides.opts"`     | Option tables (`opts/`)                  | Deep merge with `"force"`                   |
| `overrides/events/init.lua`   | `require "overrides.events"`   | Event handler behavior                   | Loaded via `pcall`                          |
| `overrides/mappings/init.lua` | `require "overrides.mappings"` | `keys` and `key_tables` transformations  | Applied by `plugs.chord`                    |

### Overriding options

Create `overrides/opts/init.lua`. The returned table must mirror the structure
of `opts/` and is deep-merged with `"force"` behavior.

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

You can split options into multiple files, but an aggregating
`overrides/opts/init.lua` is still required:

```lua
-- overrides/opts/init.lua
return {
  config = require "overrides.opts.config",
  statusbar = require "overrides.opts.statusbar",
  tabtitle = require "overrides.opts.tabtitle",
  events = require "overrides.opts.events",
}
```

### Overriding config values

Create `overrides/config/init.lua`. It must return a flat table of WezTerm
config keys. This table is merged onto the final config at
`Configuration:init()` time.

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
`overrides/mappings/init.lua` for keybinding changes.

### Overriding events

Create `overrides/events/init.lua`. It is loaded via `pcall` at the end of
`events/init.lua`, after all default events are registered.

```lua
-- overrides/events/init.lua
require "overrides.events.my-custom-event"
```

To disable built-in events, use an opts override:

```lua
-- overrides/opts/init.lua
return {
  events = {
    augment_command_palette = { enabled = false },
    update_status = { enabled = false },
  },
}
```

## Adding custom keybindings

Keybindings use [Chord](https://github.com/sravioli/chord.wz), so mappings can
be written in Vim-style notation.

### Syntax reference

```text
<C-a>       -> Ctrl+a
<S-Tab>     -> Shift+Tab
<M-CR>      -> Alt+Enter
<C-S-a>     -> Ctrl+Shift+a
<leader>w   -> Leader then w  (leader = Ctrl+Space)
<W-q>       -> Super/Windows+q
```

### Adding bindings via overrides

Use `overrides/mappings/init.lua`:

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
        ["v"] = {
          rhs = act.SplitHorizontal { domain = "CurrentPaneDomain" },
          desc = "vsplit",
        },
      },
      add = {
        { "n", act.SpawnWindow, "new window" },
      },
    },
  },
}
```

To disable an entire modal table:

```lua
-- overrides/mappings/init.lua
return {
  key_tables = {
    window_mode = { enabled = false },
  },
}
```

## Creating custom Lantern wicks

[Lantern](https://github.com/sravioli/lantern.wz) wraps WezTerm's
[InputSelector](https://wezfurlong.org/wezterm/config/lua/keyassignment/InputSelector.html).
A wick is the selector. A flame supplies choices with `glow()` and applies the
selected choice with `ignite(config, ctx)`.

The main config loads it through `plugs/lantern.lua`, so user code should also
import it through `plugs.lantern`.

### Inline wick

Register small selectors directly from an override or event module:

```lua
-- overrides/events/init.lua
local lantern = require "plugs.lantern"

lantern.add_wick("scrollback-size", {
  title = "Lantern: scrollback size",
  flames = {
    {
      glow = function()
        return {
          { id = "3500", label = "Default" },
          { id = "10000", label = "Long" },
          { id = "50000", label = "Archive" },
        }
      end,

      ignite = function(config, ctx)
        config.scrollback_lines = tonumber(ctx.choice.id)
      end,
    },
  },
})
```

Bind it through [Chord](https://github.com/sravioli/chord.wz) overrides:

```lua
-- overrides/mappings/init.lua
return {
  key_tables = {
    lantern_mode = {
      add = {
        { "m", require("plugs.lantern").light "scrollback-size", "scrollback" },
      },
    },
  },
}
```

### Folder-backed flames

For larger preset collections, use `flame_dirs`. The wick scans the directory
when it opens and then caches the discovered modules.

```lua
-- overrides/events/init.lua
local wezterm = require "wezterm"
local lantern = require "plugs.lantern"

lantern.add_wick("profiles", {
  title = "Lantern: profile",
  flame_dirs = {
    wezterm.config_dir .. "/lantern/profiles",
  },
})
```

Each flame module returns a table:

```lua
-- lantern/profiles/work.lua
local M = {}

function M.glow()
  return { id = "work", label = "Work" }
end

function M.ignite(config, ctx)
  config.default_prog = { "pwsh.exe", "-NoLogo" }
  config.launch_menu = {
    { label = ctx.choice.label, args = config.default_prog },
  }
end

return M
```

### Wick options

| Option              | Description                                      |
| ------------------- | ------------------------------------------------ |
| `title`             | Selector window title                            |
| `flames`            | Inline flame tables or module names              |
| `flame_dirs`        | Directories scanned for `.lua` flame modules     |
| `sort_by`           | Choice field used for default sorting            |
| `fuzzy`             | Enable fuzzy matching                            |
| `alphabet`          | Quick-select shortcut alphabet                   |
| `description`       | Prompt text in exact mode                        |
| `fuzzy_description` | Prompt text in fuzzy mode                        |
| `persist`           | Persist selected choices for `lantern.rekindle()` |
| `comp`              | Custom comparator                                |
| `format_choices`    | Custom choice formatter                          |

## Adding colorschemes

For a user colorscheme, register a custom
[Lantern](https://github.com/sravioli/lantern.wz) wick or add a flame directory
under your config. The flame can write either `color_scheme` or `colors` into
the config override table.

```lua
-- lantern/colors/my-scheme.lua
local M = {}

function M.glow()
  return { id = "my-scheme", label = "My Scheme" }
end

function M.ignite(config)
  config.color_scheme = "My Scheme"
end

return M
```

Register the directory:

```lua
-- overrides/events/init.lua
local wezterm = require "wezterm"
local lantern = require "plugs.lantern"

lantern.add_wick("my-colors", {
  title = "Lantern: colors",
  flame_dirs = {
    wezterm.config_dir .. "/lantern/colors",
  },
})
```

Built-in color tables are available through
`require("plugs.lantern").color`.

## Adding a font preset

Font presets are just flames that set font-related config fields.

```lua
-- lantern/fonts/my-font.lua
local wezterm = require "wezterm"
local M = {}

function M.glow()
  return { id = "my-font", label = "My Font NF" }
end

function M.ignite(config)
  config.font = wezterm.font "My Font NF"
  config.font_size = 11
  config.font_rules = {}
end

return M
```

## Toggling event handlers

Each event handler can be individually enabled or disabled via `opts/events.lua`
or an override:

```lua
-- overrides/opts/init.lua
return {
  events = {
    augment_command_palette = { enabled = true },
    format_window_title = { enabled = true },
    new_tab_button_click = { enabled = true },
    update_status = { enabled = true },
  },
}
```

Set `enabled = false` for any handler you want to disable. The
`format-tab-title` event is always loaded.

## Customizing the status bar

The status bar is configured in `opts/statusbar.lua`.

```lua
{
  enabled = true,
  position = "bottom",
  fancy = false,
  flexible = true,
  fit = "exhaustive", -- "exhaustive" | "balanced" | "greedy"

  layout = {
    left = { "leader", "workspace", "mode" },
    right = { "keys", { "cwd", "hostname", "clock", "battery" } },
  },
}
```

Override it with `overrides/opts/init.lua`:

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

Layout rules:

- Items in the `left` or `right` arrays are rendered in order.
- Items wrapped in a nested table form a group. The renderer distributes
  available width among group members using the `fit` strategy. With
  `"exhaustive"` (default) every combination is scored by how much information
  it preserves, and the least complete cells grow first. With `"balanced"`
  every member shrinks to its icon before any is hidden; leftover width goes
  to members with the highest `priority` (ties follow layout order), and
  trimmed text is used only when it shows at least `min_text` columns.
- A module's `text.variants` lists shorter forms (longest first) tried before
  icon-only; `text.trim = false` disables ellipsis truncation.
- Available modules: `leader`, `workspace`, `mode`, `keys`, `cwd`, `hostname`,
  `clock`, `battery`.

See [Architecture](Architecture) for details on budget-aware rendering and the
four-stop color palette.

## Customizing tab titles

Tab titles are formatted by `events/format-tab-title.lua`. When a title does
not fit the tab, it is truncated with an ellipsis. The truncation side is
configured per title kind in `opts/tabtitle.lua`:

```lua
{
  truncate = {
    copilot_idle = "right", -- Copilot idle pane cwd
    copilot_chat = "right", -- Copilot chat/session title
    shell = "right",        -- shell cwd
    neovim = "right",       -- Neovim cwd
    default = "right",      -- any other title
  },
}
```

Valid modes are `"left"` (`…ator.rebupk`), `"middle"` (`plasm…ator`), and
`"right"` (`plasma-csd-gen…`). Override them with `overrides/opts/init.lua`:

```lua
-- overrides/opts/init.lua
return {
  tabtitle = {
    truncate = {
      shell = "left",
      neovim = "middle",
    },
  },
}
```
