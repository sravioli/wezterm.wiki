# Architecture

This page maps the project structure, the load order, and where each feature
lives. It is for contributors and for users who want to change internals.

Since v7 most features come from plugins. This repository holds the plugin
list, the WezTerm options, the key bindings, and the glue between them.

## Project structure

```text
wezterm.lua                  -- Entry point: bootstraps jetpack, builds the config
plugins.lua                  -- jetpack spec: every plugin, its version range and setup
jetpack-lock.json            -- Exact commit of every plugin
config/                      -- WezTerm options
  init.lua                   -- Chains the modules below
  appearance.lua             -- Colorscheme, background, cursor, palette, window frame
  font.lua                   -- Font families, size, rules, harfbuzz features
  general.lua                -- Default program, launch menu, WSL/SSH/unix domains
  gpu.lua                    -- WebGpu front end and battery-aware power preference
  tab-bar.lua                -- Tab bar switches; position follows the status bar
mappings/                    -- Key bindings, in Vim notation
  default.lua                -- Global bindings and the leader key
  modes.lua                  -- Copy, search, font, window, help and Lantern tables
events/                      -- WezTerm event handlers
  init.lua                   -- Registers each handler its `opts.events` flag enables
  augment-command-palette.lua -- Config commands and key bindings in the palette
  format-window-title.lua    -- Window title: zoom, tab index, process
  new-tab-button-click.lua   -- Right click on the new tab button opens the launcher
opts/                        -- This config's switches
  init.lua                   -- Aggregates the tables below, merges `opts` overrides
  config.lua                 -- Background opacity
  events.lua                 -- One `enabled` flag per event handler
  statusbar.lua              -- mosaic.wz options: preset, layout, tabs, hints
  utils/config.lua           -- Switches for the config builder and strict mode
utils/                       -- Glue code
  chord.lua                  -- chord.wz plus the config's commands and leader hints
  config.lua                 -- Configuration builder (fluent API)
  overrides.lua              -- Loads `overrides/*.lua` and merges their fields
  tab-title.lua              -- Tab title rules (shells, Neovim, Copilot)
overrides/                   -- Your local changes (git-ignored, except README.md)
```

jetpack clones the plugins into `$XDG_DATA_HOME/wezterm/jetpack`
(default `~/.local/share/wezterm/jetpack`), one folder per plugin.

## Plugins

`plugins.lua` is the [jetpack.wz](https://github.com/sravioli/jetpack.wz) spec.
Each entry names a repository, the release range it may update within, and its
setup. `opts` go to the plugin's `setup`, and `config` runs on the finished
config. `jetpack-lock.json` pins the exact commit, so every machine loads the
same code. The jetpack picker (`<leader>j`) syncs, updates, cleans, and undoes
the last update.

| Plugin                                                      | Role                                                         |
| ----------------------------------------------------------- | ------------------------------------------------------------ |
| [jetpack.wz](https://github.com/sravioli/jetpack.wz)        | Installs, pins and updates the plugins below                 |
| [warp.wz](https://github.com/sravioli/warp.wz)              | Shared utilities: logging, status-bar text, paths, processes |
| [warden.wz](https://github.com/sravioli/warden.wz)          | Validates plugin options                                     |
| [chord.wz](https://github.com/sravioli/chord.wz)            | Vim-notation keybindings and modal tables                    |
| [lantern.wz](https://github.com/sravioli/lantern.wz)        | Appearance pickers, persisted across restarts                |
| [harbor.wz](https://github.com/sravioli/harbor.wz)          | Workspaces and saved sessions                                |
| [mosaic.wz](https://github.com/sravioli/mosaic.wz)          | Status and tab bars                                          |
| [memo.wz](https://github.com/sravioli/memo.wz)              | Cache and persisted state                                    |
| [sigil.wz](https://github.com/sravioli/sigil.wz)            | Process and file icons                                       |
| [stargaze.wz](https://github.com/sravioli/stargaze.wz)      | Stars the plugins' GitHub repos (opt-in)                     |
| [kanagawa](https://github.com/kanagawa-community/wezterm)   | Default colorscheme                                          |

Code in this repository requires a plugin by its API module, for example
`require "chord.api"` or `require "lantern.api"`. jetpack puts every pinned
clone on `package.path`, and redirects `wezterm.plugin.require` to the same
clones.

## Load order

```text
wezterm.lua
  |--> clone jetpack.wz at its pinned tag, if missing
  |--> utils/overrides.lua: load()            -- read every overrides/*.lua
  |--> jetpack.setup(spec)                     -- clone and pin each plugin, then run
  |                                            -- its `init` or `setup(opts)` in spec order
  |--> require "events"                        -- handlers enabled in opts.events
  |--> require("config")
  |       :add(mappings.default)
  |       :add(mappings.modes)
  |       :init()                              -- appearance, font, tab-bar, general, gpu
  |--> chord.use_harbor_status_hints()         -- Harbor's picker hints in the status bar
  |--> jetpack.apply_to_config(config)         -- each spec's `config`, in order:
  |       lantern.rekindle -> harbor.apply_to_config -> mosaic.apply_to_config
  |--> chord.apply_overrides(...)              -- `mappings` of each override file
  |--> chord.apply(config)                     -- command picker, key help, conflicts
  '--> configure(config)                       -- `config` function of each override file
```

When you write an override, remember two results of this order:

- Override files load before any plugin. At the top of a file, require only
  `wezterm`. Require plugins inside the `config` function.
- The `config` function runs last. It wins over everything above, including a
  theme or font restored by Lantern.

## Override system

Local changes go in `overrides/*.lua`. Every file returns a table with any of
these fields, and files load in byte order of name, later files winning:

| Field      | Applied in                                  | Merge                                          |
| ---------- | ------------------------------------------- | ---------------------------------------------- |
| `log`      | warp's logger setup, for every plugin       | Deep merge                                     |
| `opts`     | `opts/init.lua`                             | Deep merge over this config's switches         |
| `plugins`  | Each plugin's `opts` in `plugins.lua`       | Deep merge per plugin. A list replaces the old list |
| `spec`     | `jetpack.setup`                             | An entry for a listed plugin is merged into it |
| `mappings` | `chord.apply_overrides`, after the plugins  | chord's `disable` / `override` / `add` format  |
| `config`   | Last line of `wezterm.lua`                  | A function that edits the finished config      |

`utils/overrides.lua` validates each field's type and logs a warning for unknown
fields, so a typo does not break the config. See
[Customization](Customization) for examples of each field, and
[`overrides/README.md`](https://github.com/sravioli/wezterm/blob/main/overrides/README.md)
for the reference.

## Design patterns

### Fluent config builder

The `Configuration` class (`utils/config.lua`) queues modules and merges them:

```lua
return Config:reset()
  :add("config.appearance")
  :add("config.font")
  :add(require "mappings.default")
  :init()
```

`:add()` accepts a module name, a table, or a function returning a table.
`:init()` shallow-merges the queue in order, so each module owns its keys.

WezTerm's `config_builder()` validates every key, but each assignment rebuilds
the whole config (about 160 ms per load). It is therefore off by default. To
validate the config on demand, run:

```sh
WEZTERM_STRICT=1 wezterm ls-fonts --text a
```

### Key bindings

You write bindings in Vim notation, and
[chord.wz](https://github.com/sravioli/chord.wz) translates them:

```lua
-- Vim syntax             --> WezTerm native
"<C-S-a>"                 --> { key = "a", mods = "CTRL|SHIFT" }
"<leader>w"               --> { key = "w", mods = "LEADER" }
"<M-CR>"                  --> { key = "Enter", mods = "ALT" }
```

`mappings/modes.lua` defines each mode with `key.mode(name, fn)`: the function
receives the theme and returns the mode's label, colour and keys. chord
registers the key tables, the hints, the command picker (`<leader><Space>`)
and the key help overlay (`<leader>?`). `utils/chord.lua` adds this config's
commands, the leader hint line, and Harbor's picker hints.

### Status and tab bars

[mosaic.wz](https://github.com/sravioli/mosaic.wz) draws both bars. Its options
live in `opts/statusbar.lua`:

```lua
{
  position = "bottom",
  preset = "powerline",
  fit = "exhaustive",
  layout = {
    left = { "leader", "zoomed", "workspace", "harbor.session", "mode" },
    center = { "notice" },
    right = { "hints", { "cwd", "hostname", "clock", "battery" } },
  },
  modules = { mode = "chord.mode", hints = "chord.hints" },
}
```

- Dotted names are integrations from other plugins: `chord.mode` and
  `chord.hints` show the active mode and its keys, `harbor.session` the
  current session.
- A nested table is a group that shares the free width. Each module tries its
  full form, then its shorter `text.variants`, its text alone, its icon alone,
  a truncated text, and finally hidden (only with `can_hide`). With
  `fit = "exhaustive"` mosaic keeps the combination that shows the most.
- While you hold the leader, `chord.hints` shows the leader bindings through
  `chord.leader_hint_layout` in `utils/chord.lua`.
- Tabs use the preset's look. `utils/tab-title.lua` supplies the title text
  through `tabs.title`.

The `update_status` flag in `opts/events.lua` turns the whole bar off: mosaic
is then never applied.

### Pickers

[lantern.wz](https://github.com/sravioli/lantern.wz) builds pickers on
WezTerm's `InputSelector`. A *wick* is a picker. Its *flames* list the choices
(`glow`) and apply the chosen one (`ignite`). Choices persist across restarts:
`lantern.rekindle(config)` restores them during `jetpack.apply_to_config`.

### Logging

warp's logger has four levels (`DEBUG`, `INFO`, `WARN`, `ERROR`) and one
global setup in `plugins.lua`, which reaches the plugins' loggers too. To log
from your own code, create a tagged logger:

```lua
local log = require("warp.api").log.new "Config"
log:error("Could not load module: %s", name)
```

Set the level from an override file with `log = { threshold = "DEBUG" }`.

## GPU configuration

- `config/gpu.lua` sets `front_end = "WebGpu"`.
- `webgpu_power_preference` is `"LowPower"` when the battery is below 35%,
  otherwise `"HighPerformance"`. It is evaluated once per config load.
- WezTerm picks the adapter. Lantern's GPU picker (`<leader>p`, then `g`)
  enumerates adapters only when it opens, and persists the one you choose.

See [Platform Setup](Platform-Setup) for OS-specific GPU notes.

## Event handlers

| Event                     | File                                 | Description                                                    |
| ------------------------- | ------------------------------------ | -------------------------------------------------------------- |
| `augment-command-palette` | `events/augment-command-palette.lua` | Adds the config's commands and chord's key bindings to `<C-S-p>` |
| `format-window-title`     | `events/format-window-title.lua`     | `[Z] [tab/total] title`, with Neovim special-cased             |
| `new-tab-button-click`    | `events/new-tab-button-click.lua`    | Right click opens the launcher with domains                    |

Each one loads only when its flag in `opts/events.lua` is enabled.
`format-tab-title` and `update-status` belong to mosaic.wz. Harbor registers
its own handlers for sessions.
