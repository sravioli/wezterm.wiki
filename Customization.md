# Customization

Change the config without editing tracked files: put your changes in
`overrides/*.lua`. Everything in that folder except its README is git-ignored,
so `git pull` never conflicts with them.

## Override files

Create as many files as you like: `fonts.lua`, `work.lua`, `keys.lua`. They
load in byte order, and later files win: digits sort before capitals, and
capitals before lowercase, so `90-work.lua` loads before `fonts.lua`. Number
every file to control the order (`10-fonts.lua`, `90-work.lua`). A name cannot
contain a dot.

Each file returns a table with any of these fields:

| Field      | What it changes                                                   |
| ---------- | ----------------------------------------------------------------- |
| `log`      | warp's log options, for this config and every plugin              |
| `opts`     | This config's switches (`opts/`), deep-merged                     |
| `plugins`  | A plugin's setup options, deep-merged over `plugins.lua`          |
| `spec`     | jetpack's plugin list: replace an entry or add a plugin           |
| `mappings` | Key bindings, in [Chord](https://github.com/sravioli/chord.wz)'s override format |
| `config`   | A function that edits the finished WezTerm config                 |

```lua
-- overrides/local.lua
local wezterm = require "wezterm"

---@type Override
return {
  log = { threshold = "DEBUG" },
  opts = { events = { format_window_title = { enabled = false } } },
  plugins = {
    mosaic = { position = "top" },
    kanagawa = { scheme = "dragon" },
  },
  mappings = {
    keys = { disable = { "<C-S-l>" } },
  },
  config = function(config)
    config.font_size = 13
  end,
}
```

Rules for override files:

- Require only `wezterm` at the top of a file. Override files load before
  jetpack pins the plugins, so a top-level `require "lantern.api"` fails.
  Require plugins inside `config`.
- Tables merge key by key, but lists, such as a layout side or Harbor's
  `roots`, are replaced whole.
- `config` runs last, after every plugin. Anything WezTerm accepts goes there,
  `wezterm.on` handlers included.
- The loader skips a field with the wrong type, or an unknown field, and shows
  a warning in the debug overlay (`<C-S-l>`). The rest of the config still
  loads.

The `---@type Override` annotation gives completion in editors that use
LuaLS. See [`overrides/README.md`](https://github.com/sravioli/wezterm/blob/main/overrides/README.md)
for the reference.

## WezTerm options

Set plain WezTerm options in `config`:

```lua
-- overrides/window.lua
---@type Override
return {
  config = function(config)
    config.window_padding = { left = 10, right = 10, top = 10, bottom = 5 }
    config.scrollback_lines = 10000
  end,
}
```

## Switches

`opts` mirrors the tables in `opts/`:

| Switch                                  | Default | Effect                                  |
| --------------------------------------- | ------- | --------------------------------------- |
| `config.color.opacity`                  | `1`     | Window background opacity               |
| `events.augment_command_palette.enabled` | `true` | Config commands in the command palette  |
| `events.format_window_title.enabled`    | `true`  | Custom window title                     |
| `events.new_tab_button_click.enabled`   | `true`  | Launcher on right click of the new tab button |
| `events.update_status.enabled`          | `true`  | The mosaic status and tab bars          |
| `utils.config.builder.enabled`          | `false` | WezTerm's validating config builder (`WEZTERM_STRICT=1` turns it on) |

```lua
-- overrides/switches.lua
---@type Override
return {
  opts = {
    config = { color = { opacity = 0.9 } },
    events = { augment_command_palette = { enabled = false } },
  },
}
```

## Plugin options

`plugins.<name>` is deep-merged over that plugin's defaults in `plugins.lua`
and passed to its `setup`. The names are `chord`, `lantern`, `harbor`,
`mosaic`, `sigil`, `stargaze`, `kanagawa`, `ribbon` and `jetpack`. Each
plugin's readme lists its options.

```lua
-- overrides/plugins.lua
---@type Override
return {
  plugins = {
    harbor = { sources = { projects = { roots = { "~/work", "~/oss" } } } },
    kanagawa = { scheme = "dragon" },
  },
}
```

To pin a plugin elsewhere, or add one, use `spec`. An entry for a plugin that
is already listed is merged into it, so it keeps that plugin's setup:

```lua
-- overrides/spec.lua
---@type Override
return {
  spec = {
    { "sravioli/chord.wz", tag = "1.3.0" },
    "someone/extra.wz",
  },
}
```

[stargaze.wz](https://github.com/sravioli/stargaze.wz) is off by default: it
stars the plugins' GitHub repos from your own account, with `gh`. To turn it
on:

```lua
-- overrides/stargaze.lua
---@type Override
return {
  spec = { { "sravioli/stargaze.wz", enabled = true } },
  plugins = { stargaze = { unstar_on_uninstall = false } },
}
```

## Key bindings

Bindings use [Chord](https://github.com/sravioli/chord.wz)'s Vim notation:

```text
<C-a>       -> Ctrl+a
<S-Tab>     -> Shift+Tab
<M-CR>      -> Alt+Enter
<C-S-a>     -> Ctrl+Shift+a
<leader>w   -> Leader then w  (leader = Ctrl+Space)
<W-q>       -> Super/Windows+q
```

`mappings` changes the top-level `keys` and each mode's `key_tables`, with
three operations: `disable` removes bindings, `override` replaces a binding's
action and description, and `add` appends new ones.

```lua
-- overrides/keys.lua
local act = require("wezterm").action

---@type Override
return {
  mappings = {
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
  },
}
```

Turn off a whole mode with `key_tables = { window_mode = { enabled = false } }`,
or every default binding with `enabled = { keys = false }`.

A binding whose action comes from a plugin, such as a Lantern picker, cannot
go in `mappings`: that table is read before the plugins load. Apply it from
`config` instead:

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

## Status bar

The status and tab bars are [mosaic.wz](https://github.com/sravioli/mosaic.wz).
Its defaults are in `opts/statusbar.lua`. Change them with `plugins.mosaic`:

```lua
-- overrides/bar.lua
---@type Override
return {
  plugins = {
    mosaic = {
      position = "top",
      preset = "bubbles",
      layout = {
        left = { "leader", "workspace", "mode" },
        right = { "hints", { "git", "cwd", "clock" } },
      },
      options = {
        clock = { format = "%H:%M" },
        cwd = { home = "~" },
      },
    },
  },
}
```

- `layout` replaces the default layout entirely, so restate every side you
  keep. Keep `hints` and `mode` if you use the modes: they show the active
  mode and its keys.
- A nested table is a group: its modules share the free width and give up
  detail before any of them disappears. `fit` picks how: `"exhaustive"` (the
  default here) keeps the combination that shows the most, `"balanced"`
  shrinks every module before hiding any, `"greedy"` fills left to right.
- `options[name]` changes one module: its `cond`, `icon`, `text`, `can_hide`,
  `priority`, or the module's own keys, such as the clock's `format`.
- Presets: `powerline` (this config's), `airline`, `blocks`, `brackets`,
  `bubbles`, `classic`, `minimal`, `pure`, `rainbow`, `slanted`,
  `slanted-inverted`, `split` and `tmux`.

mosaic also has `git`, `cpu`, `ram`, `network`, `disk`, `kube`, `media`,
`process`, `ssh` and more modules. See mosaic's
[configuration](https://github.com/sravioli/mosaic.wz/blob/main/docs/configuration.md)
and [modules](https://github.com/sravioli/mosaic.wz/blob/main/docs/modules.md)
pages.

To turn the bar off: `opts = { events = { update_status = { enabled = false } } }`.

## Tab titles

mosaic draws the tabs in the preset's style. The title text comes from
`utils/tab-title.lua`: a shell shows its icon and cwd, Neovim its icon and
project folder, and GitHub Copilot its session. Titles that do not fit are cut
on the right.

To use your own rule, set mosaic's `tabs.title`. It receives the tab and the
columns available, and returns the text:

```lua
-- overrides/tabs.lua
---@type Override
return {
  plugins = {
    mosaic = {
      tabs = {
        title = function(tab, max_cells)
          local title = tab.tab_title ~= "" and tab.tab_title or tab.active_pane.title
          return require("wezterm").truncate_right(title, max_cells)
        end,
      },
    },
  },
}
```

## Colorschemes

Pick a theme with `<leader>p` then `c`. Lantern remembers it across restarts.

To change the default without the picker:

- Another Kanagawa variant: `plugins = { kanagawa = { scheme = "dragon" } }`
  (`wave`, `dragon` or `lotus`).
- Any of Lantern's 29 themes:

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

  This runs after Lantern restores your last pick, so it wins on every start.

See [Recipes](Recipes#changing-the-default-colorscheme) for the theme names.

## Custom Lantern pickers

[Lantern](https://github.com/sravioli/lantern.wz) wraps WezTerm's
[InputSelector](https://wezfurlong.org/wezterm/config/lua/keyassignment/InputSelector.html).
A *wick* is a picker. A *flame* lists choices with `glow()` and applies the
chosen one with `ignite(config, ctx)`.

Register a wick and bind it from `config`:

```lua
-- overrides/scrollback.lua
---@type Override
return {
  config = function(config)
    local lantern = require "lantern.api"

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
          ignite = function(cfg, ctx)
            cfg.scrollback_lines = tonumber(ctx.choice.id)
          end,
        },
      },
    })

    require("chord.api").apply_overrides(config, {
      key_tables = {
        lantern_mode = {
          add = { { "m", lantern.light "scrollback-size", "scrollback" } },
        },
      },
    })
  end,
}
```

`<leader>p` then `m` opens it.

Lantern does not restore an inline flame's choice after a restart. It restores
choices before your `config` function registers the wick, and drops the saved
choice with a warning. Add `persist = false` to such a wick, or use
folder-backed flames.

### Folder-backed flames

Point `flame_dirs` at a folder of flame modules. The wick scans it when it
opens and caches what it finds. Lantern records each choice's module, so the
choice comes back after a restart. Keep the folder inside `overrides/`, where
git ignores it:

```lua
lantern.add_wick("profiles", {
  title = "Lantern: profile",
  flame_dirs = { require("wezterm").config_dir .. "/overrides/lantern/profiles" },
})
```

Each module returns a flame:

```lua
-- overrides/lantern/profiles/work.lua
local M = {}

function M.glow()
  return { id = "work", label = "Work" }
end

function M.ignite(config, ctx)
  config.default_prog = { "pwsh.exe", "-NoLogo" }
end

return M
```

Only `.lua` files directly in `overrides/` load as override files, so
subfolders are safe for flames.

### Wick options

| Option              | Description                                         |
| ------------------- | --------------------------------------------------- |
| `title`             | Picker title                                        |
| `flames`            | Inline flame tables or module names                 |
| `flame_dirs`        | Folders scanned for `.lua` flame modules            |
| `sort_by`           | Choice field used for sorting                       |
| `fuzzy`             | Start in fuzzy mode                                 |
| `alphabet`          | Quick-select keys                                   |
| `description`       | Prompt text in exact mode                           |
| `fuzzy_description` | Prompt text in fuzzy mode                           |
| `persist`           | Save the choice (default `true`)                    |
| `comp`              | Custom comparator                                   |
| `format_choices`    | Custom choice formatter                             |

## Events

Turn a built-in handler off with its switch (see [Switches](#switches)). Add
your own from `config`:

```lua
-- overrides/events.lua
local wezterm = require "wezterm"

---@type Override
return {
  config = function(_)
    wezterm.on("window-config-reloaded", function(window)
      window:toast_notification("wezterm", "config reloaded", nil, 2000)
    end)
  end,
}
```
