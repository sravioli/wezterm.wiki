# Architecture

This page describes the project structure, configuration load order, design
patterns, and extension points. It is intended for contributors and power users
who want to understand how the config works internally.

## Project structure

```
wezterm.lua                  -- Entry point
config/                      -- Core configuration modules
  init.lua                   -- Chains all config modules
  appearance.lua             -- Colors, cursor, bell, window frame, exit behavior
  font.lua                   -- Font families, sizes, rules, harfbuzz features
  general.lua                -- Default program, WSL domains, launch menu, cwd
  gpu.lua                    -- WebGpu backend, adapter selection, power preference
  tab-bar.lua                -- Tab bar visibility, position, max width
mappings/                    -- Keybinding definitions
  default.lua                -- 50+ default bindings with leader key
  modes.lua                  -- 6 modal key tables (copy, search, font, window, pick, help)
events/                      -- WezTerm event handlers
  init.lua                   -- Conditional event registration based on opts
  format-tab-title.lua       -- Smart tab title: shell/nvim detection, budget-aware truncation
  update-status.lua          -- Status bar rendering pipeline (left + right)
  format-window-title.lua    -- Window title: zoom indicator, tab index, process name
  augment-command-palette.lua -- Adds picker commands and cache invalidation
  new-tab-button-click.lua   -- Right-click new tab button shows launcher
opts/                        -- Configuration options and feature flags
  init.lua                   -- Aggregates all option modules + applies overrides
  config.lua                 -- Color opacity, default dark/light schemes
  events.lua                 -- Feature flags for each event handler
  statusbar.lua              -- Status bar layout, modules, palette system
  utils/                     -- Utility-level options
    init.lua                 -- Aggregates utility options
    config.lua               -- Logger settings, config builder flags
    layout.lua               -- Attribute aliases, color names, text processing opts
    logger.lua               -- Logger threshold, sink defaults
    picker.lua               -- Picker defaults (sort, fuzzy, alphabet, format)
plugs/                       -- Centralized plugin requires
  warp.lua                   -- String, filesystem, path, table, maths
  memo.lua                   -- Memoization and state persistence
  kanagawa.lua               -- Colorscheme provider
  log.lua                    -- Logging framework
utils/                       -- Shared utilities and helpers
  config.lua                 -- Configuration class (fluent builder pattern)
  keymapper.lua              -- Vim-to-WezTerm key syntax translator + hint system
  picker.lua                 -- Picker class (wraps InputSelector)
  icons.lua                  -- Nerd Font icon constants (battery, programs, separators)
  renderer.lua               -- Status bar rendering engine (flexible cell system)
  bar-budget.lua             -- Width budget oracle for tab bar + status bar
  layout.lua                 -- Layout class (FormatItem builder with styling)
  conditions.lua             -- Condition combinators (always, any, all, not_, predicate)
  assert/core.lua            -- Custom assertion helpers
  fn/                        -- Functional utilities (lazy-loaded)
    init.lua                 -- Proxy: loads sub-modules on first access via __index
    color.lua                -- Colorscheme loader, dark/light detection, tab button styling
picker/                      -- Interactive picker definitions
  colorscheme.lua            -- 29 themes with inline palette preview
  font.lua                   -- 18 font families
  font-size.lua              -- Preset font sizes
  font-leading.lua           -- Line spacing presets
  gpu.lua                    -- GPU adapter picker
  assets/                    -- Picker choice definitions
    colorschemes/            -- One .lua per colorscheme (kanagawa, catppuccin, etc.)
    fonts/                   -- One .lua per font family + reset.lua
    font-sizes/              -- font-sizes.lua
    font-leadings/           -- font-leadings.lua
    gpus/                    -- gpus.lua (auto-detects available adapters)
overrides/                   -- User customization (git-ignored)
  config/                    -- Config value overrides (merged at init)
  events/                    -- Event handler overrides
  mappings/                  -- Keymap overrides (keys + key_tables)
  opts/                      -- Option overrides (deep-merged with "force")
```

## External plugins

The `plugs/` directory wraps `wezterm.plugin.require()` calls for each external
plugin. Consumer files import via `require "plugs.<name>"` instead of calling
the plugin API directly.

| Plugin                                                 | Description                                          |
| ------------------------------------------------------ | ---------------------------------------------------- |
| [warp.wz](https://github.com/sravioli/warp.wz)         | String, filesystem, path, table, and maths utilities |
| [memo.wz](https://github.com/sravioli/memo.wz)         | Memoization and state persistence                    |
| [kanagawa.wz](https://github.com/sravioli/kanagawa.wz) | Colorscheme provider                                 |
| [log.wz](https://github.com/sravioli/log.wz)           | Structured logging framework                         |

## Configuration load order

The entry point is `wezterm.lua`. The load order is:

```
wezterm.lua
    |
    |--> require "events"                        -- registers event handlers
    |       '--> events/init.lua
    |             |--> Checks opts.events flags
    |             |--> Conditionally loads each event module
    |             |--> pcall(require, "overrides.events")
    |             '--> require "events.format-tab-title"  (always)
    |
    '--> require("config")
          :add(Picker.restore())                 -- persisted picker state
          :add(require "mappings.default")       -- default keybindings
          :add(require "mappings.modes")         -- modal key tables
          :init()
            |
            |--> config/init.lua chains:
            |     appearance → font → tab-bar → general → gpu
            |
            |--> Shallow-merges all queued modules
            |--> pcall(require, "overrides.config")
            '--> Wraps in wezterm.config_builder()

      wezterm.lua (post-init)
        |
        '--> pcall(require, "overrides.mappings")
              '--> keymapper.apply_overrides(config, overrides)
```

## Override system

The `overrides/` directory is **git-ignored** and lets you customize behavior
without editing core files. There are four override targets, each with its own
entry point and merge strategy:

| Override                      | Entry point                    | Merge point                       | Strategy                                             |
| ----------------------------- | ------------------------------ | --------------------------------- | ---------------------------------------------------- |
| `overrides/config/init.lua`   | `require "overrides.config"`   | `Configuration:init()`            | `tbl.merge("force", final_config, overrides)`        |
| `overrides/opts/init.lua`     | `require "overrides.opts"`     | `opts/init.lua`                   | `tbl.merge("force", opts, overrides)`                |
| `overrides/events/init.lua`   | `require "overrides.events"`   | `events/init.lua`                 | `pcall` - silently skipped if absent                 |
| `overrides/mappings/init.lua` | `require "overrides.mappings"` | `wezterm.lua` (after config init) | `utils.keymapper.apply_overrides(config, overrides)` |

### overrides/config

The entry point is `overrides/config/init.lua`. It must return a flat table of
WezTerm config keys. This table is merged (via `tbl.merge("force", ...)`) onto
the final configuration at the end of `Configuration:init()`.

`overrides/config` cannot define `keys` or `key_tables`; keymaps are handled by
`overrides/mappings`.

```lua
-- overrides/config/init.lua
return {
  window_padding = { left = 10, right = 10, top = 10, bottom = 5 },
  font_size = 12,
}
```

### overrides/opts

The entry point is `overrides/opts/init.lua`. It must return a table that
**mirrors the structure of `opts/`** - the returned table is deep-merged with
`"force"` behavior onto the main `opts` table, so your values always win.

You can write everything in a single `init.lua`:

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

Or split into multiple files that mirror the `opts/` structure (an `init.lua`
that requires the sub-files is still needed):

```
overrides/opts/
  init.lua        -- aggregates sub-files, returns the merged table
  config.lua      -- mirrors opts/config.lua
  statusbar.lua   -- mirrors opts/statusbar.lua
  events.lua      -- mirrors opts/events.lua
  utils/          -- mirrors opts/utils/
    init.lua
    logger.lua
```

### overrides/events

The entry point is `overrides/events/init.lua`. It is loaded via `pcall` at the
end of `events/init.lua` (after all default events are registered). Its structure
should mirror the event registration pattern - requiring additional event
modules or overriding behavior:

```lua
-- overrides/events/init.lua
require "overrides.events.my-custom-event"
```

### overrides/mappings

The entry point is `overrides/mappings/init.lua`. It controls keybindings in a
single place, for both top-level `keys` and modal `key_tables`.

```lua
-- overrides/mappings/init.lua
return {
  enabled = {
    keys = true,
    key_tables = true,
  },
  keys = {
    disable = { "<C-S-l>" },
    add = {
      { "<leader>g", require("picker.gpu"):pick(), "gpu picker" },
    },
  },
  key_tables = {
    window_mode = { enabled = false },
  },
}
```

See the [Customization](Customization) page for more examples.

## Design patterns

### Fluent config builder

The `Configuration` class (`utils/config.lua`) uses a fluent/chaining API:

```lua
return Config:add("config.appearance")
  :add("config.font")
  :add(require "mappings.default")
  :init()
```

Each `:add()` call accepts a module path (string), a table, or a function. All
modules are queued and shallow-merged in order at `:init()` time. Strict mode is
enabled via `wezterm.config_builder()` to catch typos.

### Lazy loading

Several subsystems use Lua metatables to defer work:

- **`utils/fn/init.lua`** - The `color` sub-module is loaded on first access via
  an `__index` metamethod. String, filesystem, table, and maths utilities are
  provided by the **[warp.wz](https://github.com/sravioli/warp.wz)** plugin (`plugs/warp.lua`).
- **Colorschemes** - `fn.color.get_schemes()` returns a lazy metatable. Each
  scheme's `.lua` file is only `require`d the first time it is accessed.
- **Picker choices** - `Picker:_initialize()` is called lazily on the first
  `:pick()` invocation, not at module load time.

### Memoization

The **[memo.wz](https://github.com/sravioli/memo.wz)** plugin (`plugs/memo.lua`) provides memoization and state
persistence. Internal caching also uses `wezterm.GLOBAL` for fast in-process
lookups (e.g., the palette cache in `opts/statusbar.lua`).

Used extensively in platform detection, home directory resolution, path
operations, and the hint pagination system.

### Budget-aware rendering

The status bar and tab bar share a fixed-width screen. The `BarBudget` class
(`utils/bar-budget.lua`) tracks:

- Per-tab rendered widths (running sum, O(1) updates)
- Left-status used columns
- New-tab button reservation (0 or 8 columns)
- Total screen width

The renderer (`utils/renderer.lua`) uses this budget to make responsive
decisions. Each status bar cell has up to 4 fallback modes:

```
full  -->  trim  -->  text  -->  icon
```

If a cell doesn't fit at `full` width, it tries `trim` (shorter text), then
`text` (no icon), then `icon` (icon only). Modules with `can_hide = true` can be
dropped entirely, leaving only a separator.

### Declarative keymapping

Keybindings use Vim-style notation (`<C-S-a>`, `<leader>w`, `<M-CR>`) that is
automatically translated to WezTerm's native format by the keymapper
(`utils/keymapper.lua`):

```lua
-- Vim syntax             --> WezTerm native
"<C-S-a>"                 --> { key = "a", mods = "CTRL|SHIFT" }
"<leader>w"               --> { key = "w", mods = "LEADER" }
"<M-CR>"                  --> { key = "Enter", mods = "ALT" }
```

The keymapper also powers the **hint system**: it collects all entries with a
non-empty description, packs them into width-constrained pages, and renders them
as styled `Layout` cells in the tab bar.

### Condition combinators

The `utils/conditions.lua` module provides composable predicates used in the
renderer to control when status bar elements are shown:

```lua
local C = require "utils.conditions"

-- Show only when a mode is active AND leader is not pressed:
C.all(C.mode_active, C.not_(C.leader_active))

-- Show when there's a workspace OR leader is active:
C.any(C.has_workspace, C.leader_active)
```

Available combinators: `always`, `never`, `all(...)`, `any(...)`, `not_(...)`,
`mode_active`, `mode_inactive`, `has_workspace`, `is_default_workspace`,
`leader_active`, `leader_inactive`, `predicate(fn)`.

### Structured logging

The **[log.wz](https://github.com/sravioli/log.wz)** plugin (`plugs/log.lua`) provides structured logging with four
levels (`DEBUG`, `INFO`, `WARN`, `ERROR`) and configurable thresholds. The
plugin is initialized with defaults from `opts/utils/logger.lua`.

Individual logger instances are created per module:

```lua
local log = require("plugs.log").new("Config", Opts.log.enabled)
```

Configure defaults in `opts/utils/config.lua` (module-level `log.enabled`) and
`opts/utils/logger.lua` (global threshold and sink settings).

## GPU configuration

The project uses WezTerm's WebGpu frontend with automatic adapter selection:

- **Power preference** is battery-aware: `"LowPower"` when battery is below 35%,
  `"HighPerformance"` otherwise.
- **Adapter selection** (`picker/assets/gpus/gpus.lua`) enumerates available GPU
  adapters and picks the best one automatically.
- The GPU picker (`picker/gpu.lua`) also provides a manual selection UI.

See [Platform Setup](Platform-Setup) for OS-specific GPU recommendations.

## Status bar modules

The status bar is configured in `opts/statusbar.lua`. The default layout is:

```
Left:   [ leader ] [ workspace ] [ mode ]
Right:  [ keys | cwd | hostname | clock | battery ]
```

Each module is a self-contained rendering unit:

| Module      | Description                                      | Palette position |
| ----------- | ------------------------------------------------ | ---------------- |
| `leader`    | Lightning bolt icon when leader key is pressed   | -                |
| `workspace` | Workspace icon + name                            | -                |
| `mode`      | Active key table icon + label with dynamic color | -                |
| `keys`      | Paginated hint bar from active key table         | -                |
| `cwd`       | Git root or current directory with folder icon   | 1 (darkest)      |
| `hostname`  | Hostname with monitor icon                       | 2                |
| `clock`     | Time with day/night icon variants                | 3                |
| `battery`   | Percentage with charge-state icon                | 4 (lightest)     |

Right-status modules use a **4-stop color palette** derived from
`theme.ansi[5]`: darken(0.15) → base → lighten(0.15) → lighten(0.25). Powerline
arrow separators connect cells using the previous cell's background color.

## Event handlers

| Event                     | File                                 | Description                                                             |
| ------------------------- | ------------------------------------ | ----------------------------------------------------------------------- |
| `format-tab-title`        | `events/format-tab-title.lua`        | Smart title: shell detection, nvim integration, budget-aware truncation |
| `update-status`           | `events/update-status.lua`           | Renders left + right status bars via the renderer pipeline              |
| `format-window-title`     | `events/format-window-title.lua`     | `[Z] [tab/total] title` format with nvim special-casing                 |
| `augment-command-palette` | `events/augment-command-palette.lua` | Adds rename-tab, picker commands, cache invalidation                    |
| `new-tab-button-click`    | `events/new-tab-button-click.lua`    | Right-click shows launcher with domains                                 |

All event handlers (except `format-tab-title`) are conditionally loaded based on
flags in `opts/events.lua`. See the [Customization](Customization) page to learn
how to toggle or override them.
