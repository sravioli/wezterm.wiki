# Troubleshooting

This page lists common symptoms and their fixes. If your problem isn't listed
here, please
[open an issue](https://github.com/sravioli/wezterm/issues).

Most problems leave a message in the debug overlay: press `<C-S-l>`, or read
the newest `wezterm-gui-log-*.txt` in WezTerm's runtime folder
(`$XDG_RUNTIME_DIR/wezterm` on Linux).

---

## Installation issues

### Config not loading after cloning

Symptom: WezTerm opens with the stock appearance.

1. Wrong clone path. WezTerm looks for `~/.config/wezterm/wezterm.lua`
   (`%USERPROFILE%/.config/wezterm/wezterm.lua` on Windows). The file must be
   directly inside that folder, not in a subfolder.

   ```sh
   ls ~/.config/wezterm/wezterm.lua                          # Linux/macOS
   ```

   ```powershell
   Test-Path $env:USERPROFILE/.config/wezterm/wezterm.lua   # Windows
   ```

2. Stable WezTerm instead of nightly. The config and its plugins use APIs that
   only nightly has. Install it from
   [wezfurlong.org/wezterm/installation](https://wezfurlong.org/wezterm/installation.html).

3. Missing fonts. WezTerm still opens, but glyphs and icons look wrong.
   Install:
   - [Fira Code NerdFont](https://www.nerdfonts.com)
   - [Monaspace Radon](https://github.com/githubnext/monaspace/releases/latest)
   - [Monaspace Argon](https://github.com/githubnext/monaspace/releases/latest)
   - [Monaspace Krypton](https://github.com/githubnext/monaspace/releases/latest)

### First launch fails to install the plugins

Symptom: an error that `jetpack.api` or another plugin cannot be found, or a
bare config without status bar.

The first launch clones every plugin with `git`, into
`$XDG_DATA_HOME/wezterm/jetpack` (default `~/.local/share/wezterm/jetpack`).

1. `git` must be on `PATH` for WezTerm, not only in your shell. On Windows,
   install Git for Windows with the option that adds it to `PATH`.
2. The network must reach `github.com`.
3. Reload with `<C-S-r>`: jetpack retries what is missing.

If a clone is broken, delete its folder under `.../wezterm/jetpack` and
reload: jetpack clones it again at the commit in `jetpack-lock.json`.

### A plugin is "not at its locked version"

The clone is at another commit than `jetpack-lock.json` says, usually after a
`git pull` that changed the lockfile. Open the jetpack picker (`<leader>j`) and
run **sync**: it moves every clone to its locked commit.

### Git clone fails on Windows

Use the path syntax of your shell:

```powershell
# PowerShell
git clone https://github.com/sravioli/wezterm.git "$env:USERPROFILE/.config/wezterm"
```

```cmd
:: CMD
git clone https://github.com/sravioli/wezterm.git "%USERPROFILE%/.config/wezterm"
```

### `git pull` conflicts after upgrading from v6

v7 rewrote most tracked files, so local edits to them conflict. See
[Upgrading from v6](https://github.com/sravioli/wezterm#upgrading-from-v6) in
the readme: the migration script saves your edits and moves the checkout to
v7. Then port the edits to `overrides/*.lua`.

---

## Override issues

### An override does nothing

1. Check the debug overlay (`<C-S-l>`) for `[overrides]` messages. A file
   that fails to load, a field of the wrong type and an unknown field are all
   reported there.
2. The file must be directly in `overrides/`, end in `.lua`, and have no other
   dot in its name: `my.keys.lua` is skipped.
3. Lists replace instead of merging. `layout.right = { "clock" }` drops
   everything else on the right side.
4. Files load in byte order of name and later files win. Two files setting the
   same key: the last name in byte order takes effect (`fonts.lua` after
   `90-work.lua`, since digits sort first).

### `module 'lantern.api' not found` from an override

Override files load before jetpack pins the plugins. Require plugins inside
the `config` function, never at the top of the file.

---

## Status bar issues

### Status bar not showing

1. Check `opts.events.update_status.enabled` in your overrides: `false` turns
   mosaic off.
2. Check `plugins.mosaic.enabled`: `false` clears the bar.
3. Look for a `mosaic` warning in the debug overlay. mosaic replaces an
   invalid option with its default and logs it.

### Status bar elements are short or missing

This is expected. When the bar does not fit, each module drops detail before
the bar drops a whole module. The steps are: full text, shorter variants, text
only, icon only, truncated text, then hidden. While a mode is active, modules
make room for the key hints. Widen the window, or drop modules you do not need:

```lua
-- overrides/bar.lua
---@type Override
return {
  plugins = {
    mosaic = {
      layout = {
        left = { "leader", "workspace", "mode" },
        right = { "hints", { "cwd", "clock" } },
      },
    },
  },
}
```

### Battery not showing on a desktop

On machines without a battery, `wezterm.battery_info()` returns an empty
table, and the battery module hides itself. This is expected.

---

## Mode and hint issues

### Hints are cut off

The hints paginate to fit the free width: the mode shows `[1/5]` when there is
more. Page with `<C-S-A-Left>` and `<C-S-A-Right>`, or widen the window.

### `<leader>?` does nothing

`?` is a shifted key, which WezTerm may report with Shift, so the config
binds both `<leader>?` and `<leader><S-?>`. If neither works, set
`debug_key_events = true` in an override's `config`, press the keys, and read
what WezTerm received in the debug overlay. A `[Chord] duplicate binding`
warning there means an override binds the same key.

### Mode colours look off

Each mode takes its colour from the active colorscheme:

| Mode    | Colour source |
| ------- | ------------- |
| Help    | `ansi[5]`     |
| Window  | `ansi[6]`     |
| Font    | `ansi[7]`     |
| Copy    | `brights[3]`  |
| Search  | `brights[4]`  |
| Lantern | `ansi[2]`     |

A custom scheme with unusual values in those slots gives unusual mode colours.

---

## Font issues

### Custom font flame not in the picker

1. The module must return a table with `glow()` and `ignite()`. See
   [Customization - Custom Lantern pickers](Customization#custom-lantern-pickers).
2. The file must end in `.lua`.
3. The font must be installed on the system.
4. Lantern caches folder scans: reload with `<C-S-r>`, or run "Invalidate cache"
   from the command palette (`<C-S-p>`).

### Bold or italic looks wrong after switching font

`config/font.lua` sets `font_rules` for Monaspace italics and bolds. Lantern's
font flames replace them. A font set from an override should clear them with
`config.font_rules = {}`. The picker's "reset" entry restores the defaults.

---

## Performance issues

### Terminal feels slow

1. Logging at `DEBUG` adds overhead. Delete `log = { threshold = "DEBUG" }`
   from your overrides, or turn logging off with `log = { enabled = false }`.
2. Try another GPU front end:

   ```lua
   -- overrides/gpu.lua
   ---@type Override
   return {
     config = function(config)
       config.front_end = "OpenGL"
     end,
   }
   ```

3. Stale caches: run "Invalidate cache" from the command palette (`<C-S-p>`).

### Slow config reload

`WEZTERM_STRICT=1` turns on WezTerm's validating config builder, which costs
about 160 ms per load. Unset it outside of checks.

---

## WSL / SSH issues

### WSL domain not connecting

1. WSL must be installed and running: `wsl --list --verbose`.
2. The domains in `config/general.lua` set no user, so WSL picks the
   distribution's default user. To set one, or other distributions:

   ```lua
   -- overrides/wsl.lua
   ---@type Override
   return {
     config = function(config)
       config.wsl_domains = {
         { name = "WSL:Ubuntu", distribution = "Ubuntu", username = "your-user" },
       }
     end,
   }
   ```

3. The distribution name must match exactly: run `wsl --list`.

See [Platform Setup - Windows](Platform-Setup#windows) for more details.
