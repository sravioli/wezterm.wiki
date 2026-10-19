# Architecture

This page maps the project structure, load order, and extension points. It is
for contributors and for users who want to change internals without guessing.

## Project structure

```text
wezterm.lua                  -- Entry point
config/                      -- Core configuration modules
  init.lua                   -- Chains all config modules
  appearance.lua             -- Colors, cursor, bell, window frame, exit behavior
  font.lua                   -- Font families, sizes, rules, harfbuzz features
  general.lua                -- Default program, WSL domains, launch menu, cwd
  gpu.lua                    -- WebGpu backend and Lantern GPU selection
  tab-bar.lua                -- Tab bar visibility, position, max width
mappings/                    -- Keybinding definitions
  default.lua                -- Default bindings and leader key
  modes.lua                  -- Copy, search, font, window, help, Lantern tables
events/                      -- WezTerm event handlers
  init.lua                   -- Conditional event registration based on opts
  format-tab-title.lua       -- Smart tab title, process icons, budget-aware truncation
  update-status.lua          -- Status bar rendering pipeline
  format-window-title.lua    -- Window title: zoom indicator, tab index, process name
  augment-command-palette.lua -- Lantern actions and cache invalidation
  new-tab-button-click.lua   -- Right-click new tab button shows launcher
opts/                        -- Configuration options and feature flags
  init.lua                   -- Aggregates option modules and applies overrides
  config.lua                 -- Color opacity and default dark/light schemes
  events.lua                 -- Feature flags for each event handler
  statusbar.lua              -- Status bar modules, layout, palette system
  tabtitle.lua               -- Tab title truncation modes
  utils/
    init.lua                 -- Aggregates utility options
    config.lua               -- Logger settings and config builder flags
plugs/                       -- Centralized plugin requires
  chord.lua                  -- Vim-style mappings, key tables, hint bars
  kanagawa.lua               -- Colorscheme provider
  lantern.lua                -- Selectors for colors, fonts, GPU, appearance
  log.lua                    -- Logging framework
  memo.lua                   -- Memoization and state persistence
  ribbon.lua                 -- `wezterm.format()` item builder
  sigil.lua                  -- Icons and identity colors
  warp.lua                   -- String, filesystem, path, table, maths
utils/                       -- Shared local utilities
  assert/core.lua            -- Custom assertion helpers
  bar-budget.lua             -- Width budget oracle for tab bar + status bar
  color.lua                  -- Colorscheme helpers and tab button styling
  conditions.lua             -- Condition combinators
  config.lua                 -- Configuration class (fluent builder pattern)
  renderer.lua               -- Status bar rendering engine
plugins/                     -- Local plugin source checkouts for development
  chord.wz/
  kanagawa.wz/
  lantern.wz/
  log.wz/
  memo.wz/
  nap.wz/
  ribbon.wz/
  sigil.wz/
  warp.wz/
overrides/                   -- User customization (git-ignored)
  config/
  events/
  mappings/
  opts/
```

## External plugins

`plugs/` is the boundary between the config and external plugins. Files in the
rest of the config use `require "plugs.<name>"`; only plug wrappers call
`wezterm.plugin.require()`.

| Plugin                                                 | Description                                              |
| ------------------------------------------------------ | -------------------------------------------------------- |
| [chord.wz](https://github.com/sravioli/chord.wz)       | Vim-style key notation, modal tables, key hints          |
| [kanagawa.wz](https://github.com/sravioli/kanagawa.wz) | Colorscheme provider                                     |
| [lantern.wz](https://github.com/sravioli/lantern.wz)   | InputSelector-backed wicks and flames                    |
| [log.wz](https://github.com/sravioli/log.wz)           | Structured logging framework                             |
| [memo.wz](https://github.com/sravioli/memo.wz)         | Memoization and state persistence                        |
| [ribbon.wz](https://github.com/sravioli/ribbon.wz)     | Chainable builder for `wezterm.format()` item arrays     |
| [sigil.wz](https://github.com/sravioli/sigil.wz)       | Icons, symbols, and identity colors                      |
| [warp.wz](https://github.com/sravioli/warp.wz)         | String, filesystem, path, table, and maths utilities     |

## Configuration load order

The entry point is `wezterm.lua`. The load order is:

```text
wezterm.lua
    |
    |--> local chord = require "plugs.chord"
    |--> local lantern = require "plugs.lantern"
    |--> require "events"                         -- registers event handlers
    |       '--> events/init.lua
    |             |--> Checks opts.events flags
    |             |--> Conditionally loads each event module
    |             |--> pcall(require, "overrides.events")
    |             '--> require "events.format-tab-title"  (always)
    |
    '--> require("config")
          :add(require "mappings.default")         -- default keybindings
          :add(require("mappings.modes").config)   -- modal key tables
          :init()
            |
            |--> config/init.lua chains:
            |     appearance -> font -> tab-bar -> general -> gpu
            |
            |--> Shallow-merges queued modules
            |--> pcall(require, "overrides.config")
            '--> Wraps in wezterm.config_builder()

      wezterm.lua (post-init)
        |
        |--> lantern.rekindle(config)              -- persisted Lantern state
        |
        '--> pcall(require, "overrides.mappings")
        |     '--> require("plugs.chord").apply_overrides(config, overrides)
        |
        '--> chord.apply(config)                   -- command picker, overlay, conflicts
```

## Override system

The `overrides/` directory is git-ignored. Use it for local changes instead of
editing core files. Each target has an `init.lua` entry point.

| Override                      | Entry point                    | Merge point                       | Strategy                                      |
| ----------------------------- | ------------------------------ | --------------------------------- | --------------------------------------------- |
| `overrides/config/init.lua`   | `require "overrides.config"`   | `Configuration:init()`            | `tbl.merge("force", final_config, overrides)` |
| `overrides/opts/init.lua`     | `require "overrides.opts"`     | `opts/init.lua`                   | `tbl.merge("force", opts, overrides)`         |
| `overrides/events/init.lua`   | `require "overrides.events"`   | `events/init.lua`                 | `pcall` - silently skipped if absent          |
| `overrides/mappings/init.lua` | `require "overrides.mappings"` | `wezterm.lua` after config init   | `chord.apply_overrides(config, overrides)`    |

### overrides/config

The entry point is `overrides/config/init.lua`. It must return a flat table of
WezTerm config keys. This table is merged onto the final configuration at the
end of `Configuration:init()`.

```lua
-- overrides/config/init.lua
return {
  window_padding = { left = 10, right = 10, top = 10, bottom = 5 },
  font_size = 12,
}
```

`overrides/config` should not define `keys` or `key_tables`; keymaps are handled
by `overrides/mappings`.

### overrides/opts

The entry point is `overrides/opts/init.lua`. It must return a table that
**mirrors the structure of `opts/`**. The returned table is deep-merged with
`"force"` behavior, so user values win.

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
  statusbar = {
    enabled = true,
    position = "top",
  },
  events = {
    augment_command_palette = { enabled = false },
  },
}
```

You can split this into sub-files, but an aggregating
`overrides/opts/init.lua` is still required because `opts/init.lua` requires
`"overrides.opts"`.

### overrides/events

The entry point is `overrides/events/init.lua`. It is loaded after all default
events are registered.

```lua
-- overrides/events/init.lua
require "overrides.events.my-custom-event"
```

### overrides/mappings

The entry point is `overrides/mappings/init.lua`.
[Chord](https://github.com/sravioli/chord.wz) applies these overrides to
top-level `keys` and modal `key_tables`.

```lua
-- overrides/mappings/init.lua
local act = require("wezterm").action

return {
  keys = {
    disable = { "<C-S-l>" },
    add = {
      { "<leader>g", require("plugs.lantern").light.gpu(), "GPU selector" },
    },
  },
  key_tables = {
    window_mode = { enabled = false },
    lantern_mode = {
      add = {
        { "m", require("plugs.lantern").light "my-wick", "my wick" },
      },
    },
  },
}
```

See [Customization](Customization) for more examples.

## Design patterns

### Fluent config builder

The `Configuration` class (`utils/config.lua`) uses a fluent API:

```lua
return Config:add("config.appearance")
  :add("config.font")
  :add(require "mappings.default")
  :init()
```

Each `:add()` call accepts a module path, table, or function. All queued modules
are shallow-merged in order at `:init()` time. Strict mode is enabled through
`wezterm.config_builder()` when `opts.utils.config.builder.enabled` is true.

### Plugin delegation

Local code delegates reusable behavior to standalone plugins:

- [Chord](https://github.com/sravioli/chord.wz) translates Vim-style key
  notation, registers key tables, applies mapping overrides, renders paginated
  hint bars, and provides the command picker and key help overlay.
- [Lantern](https://github.com/sravioli/lantern.wz) owns selector state,
  built-in wicks/flames, persisted selection restore, and custom user wicks.
- [Ribbon](https://github.com/sravioli/ribbon.wz) builds `wezterm.format()`
  item arrays for tabs, status cells, and hints.
- [Sigil](https://github.com/sravioli/sigil.wz) provides icons, process labels,
  and identity colors.
- [Warp](https://github.com/sravioli/warp.wz),
  [Memo](https://github.com/sravioli/memo.wz), and
  [Log](https://github.com/sravioli/log.wz) provide utility helpers,
  persistence, and logging.

### Lazy loading and cached discovery

Several subsystems defer work until it is needed:

- `utils/color.lua` lazily resolves colorscheme tables through
  [Lantern](https://github.com/sravioli/lantern.wz).
- [Lantern](https://github.com/sravioli/lantern.wz) wicks initialize their
  flames the first time the wick opens.
- Folder-backed flames are discovered through cached directory scans.
- [Memo](https://github.com/sravioli/memo.wz)-backed caches avoid repeated
  path, status bar, and selector work during a single WezTerm process.

### Budget-aware rendering

The status bar and tab bar share a fixed-width screen. `utils/bar-budget.lua`
tracks rendered tab widths, left-status columns, new-tab button reservation,
and total screen width. `utils/renderer.lua` uses that budget to select the
best representation for each status module:

```text
full -> trim -> text -> icon -> hidden
```

Modules with `can_hide = true` can be dropped entirely when the terminal is too
narrow.

Grouped modules (nested tables in the layout) are fitted together according to
`opts.statusbar.fit`. The default `"exhaustive"` strategy tries every combination
and keeps the one preserving the most information (visible modules, then
modules showing text, then the least complete text grown first, so cells widen
together). `"balanced"` shrinks every module to its icon before hiding any,
then hands leftover columns back by `priority`; `"greedy"` fills left to
right. Modules can offer shorter forms through `text.variants` and opt out of
ellipsis truncation with `text.trim = false`.

### Declarative keymapping

Keybindings are written in Vim-style notation and processed by
[Chord](https://github.com/sravioli/chord.wz):

```lua
-- Vim syntax             --> WezTerm native
"<C-S-a>"                 --> { key = "a", mods = "CTRL|SHIFT" }
"<leader>w"               --> { key = "w", mods = "LEADER" }
"<M-CR>"                  --> { key = "Enter", mods = "ALT" }
```

It also powers the hint system. It collects entries with descriptions, packs
them into width-constrained pages, and returns
[Ribbon](https://github.com/sravioli/ribbon.wz)-formatted segments for the
status bar.

### Condition combinators

The `utils/conditions.lua` module provides composable predicates used in the
renderer:

```lua
local C = require "utils.conditions"

C.all(C.mode_active, C.not_(C.leader_active))
C.any(C.has_workspace, C.leader_active)
```

Available combinators: `always`, `never`, `all(...)`, `any(...)`, `not_(...)`,
`mode_active`, `mode_inactive`, `has_workspace`, `is_default_workspace`,
`leader_active`, `leader_inactive`, `predicate(fn)`.

### Structured logging

The [log.wz](https://github.com/sravioli/log.wz) plugin provides structured
logging with four levels (`DEBUG`, `INFO`, `WARN`, `ERROR`). The main config
passes defaults through `opts/utils/config.lua`:

```lua
log = {
  enabled = true,
  threshold = "INFO",
  sinks = { default_enabled = true },
}
```

Individual modules create tagged logger instances:

```lua
local log = require("plugs.log").new("Config", Opts.log.enabled)
```

## GPU configuration

The project uses WezTerm's WebGpu frontend with automatic adapter selection:

- `config/gpu.lua` sets `front_end = "WebGpu"`.
- `webgpu_power_preference` is `"LowPower"` when battery is below 35%, otherwise
  `"HighPerformance"`.
- `require("plugs.lantern").gpu().best()` selects the preferred adapter.
- [Lantern](https://github.com/sravioli/lantern.wz) also exposes a manual GPU
  selector through `lantern.light.gpu()`.

See [Platform Setup](Platform-Setup) for OS-specific GPU recommendations.

## Status bar modules

The status bar is configured in `opts/statusbar.lua`. The default layout is:

```text
Left:   [ leader ] [ workspace ] [ mode ]
Right:  [ keys | cwd | hostname | clock | battery ]
```

| Module      | Description                                      | Palette position |
| ----------- | ------------------------------------------------ | ---------------- |
| `leader`    | Lightning bolt icon when leader key is pressed   | -                |
| `workspace` | Workspace icon + name                            | -                |
| `mode`      | Active key table icon + label with dynamic color | -                |
| `keys`      | Paginated [Chord](https://github.com/sravioli/chord.wz) hint bar from active key table | - |
| `cwd`       | Git root or current directory with folder icon   | 1 (darkest)      |
| `hostname`  | Hostname with monitor icon                       | 2                |
| `clock`     | Time with day/night icon variants                | 3                |
| `battery`   | Percentage with charge-state icon                | 4 (lightest)     |

Right-status modules use a four-stop palette derived from `theme.ansi[5]`.
Powerline arrow separators connect cells using the previous cell's background.

## Event handlers

| Event                     | File                                 | Description                                                             |
| ------------------------- | ------------------------------------ | ----------------------------------------------------------------------- |
| `format-tab-title`        | `events/format-tab-title.lua`        | Smart title: shell detection, [Sigil](https://github.com/sravioli/sigil.wz) icons, budget-aware truncation |
| `update-status`           | `events/update-status.lua`           | Renders left + right status bars through the renderer pipeline          |
| `format-window-title`     | `events/format-window-title.lua`     | `[Z] [tab/total] title` format with nvim special-casing                 |
| `augment-command-palette` | `events/augment-command-palette.lua` | Adds [Lantern](https://github.com/sravioli/lantern.wz) actions, [Chord](https://github.com/sravioli/chord.wz) entries, and cache invalidation |
| `new-tab-button-click`    | `events/new-tab-button-click.lua`    | Right-click shows launcher with domains                                 |

All event handlers except `format-tab-title` are conditionally loaded based on
flags in `opts/events.lua`. See [Customization](Customization) to toggle or
override them.
