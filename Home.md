# sravioli/wezterm

A modular [WezTerm](https://wezfurlong.org/wezterm/) configuration built from
small plugins: a Vim-style key layer, a responsive status bar,
[Lantern](https://github.com/sravioli/lantern.wz) pickers, and an override
system for local changes. [jetpack.wz](https://github.com/sravioli/jetpack.wz)
installs the plugins and pins each one to a release.

> **Requires [WezTerm nightly](https://wezfurlong.org/wezterm/installation.html)**

## Features

| Feature                    | Description                                                               |
| -------------------------- | ------------------------------------------------------------------------- |
| **Responsive status bar**  | [mosaic.wz](https://github.com/sravioli/mosaic.wz): battery, clock, hostname, cwd, mode, and key hints adapt to the width |
| **6 modal modes**          | Copy, Search, Font, Window, Lantern, and Help modes with tab bar hints     |
| **11 [Lantern](https://github.com/sravioli/lantern.wz) pickers** | Colorschemes, fonts, GPU, opacity, padding, cursor, ligatures, tab style |
| **Vim-style keybindings**  | `<C-Space>` leader key with [Chord](https://github.com/sravioli/chord.wz) translating Vim notation |
| **Workspaces and sessions** | [Harbor](https://github.com/sravioli/harbor.wz) switches projects and restores saved sessions |
| **Pinned plugins**         | [jetpack.wz](https://github.com/sravioli/jetpack.wz) installs every plugin at the commit in `jetpack-lock.json`; update or undo from its picker |
| **Override system**        | Local changes live in `overrides/*.lua`, so `git pull` never conflicts     |
| **Cross-platform defaults**| Windows, Linux, macOS, WSL, GPU, and font-aware defaults                   |
| **Smart tab titles**       | Shell, Neovim and Copilot titles with icons, cut to fit the tab            |

## Quick start

After [installing](https://github.com/sravioli/wezterm#installation) the
configuration, press `Ctrl+Space` then `h` to enter Help mode and see the
available keybindings.

Common leader combos:

| Keys          | Mode                                         |
| ------------- | -------------------------------------------- |
| `<C-Space> h` | Help - hints for the global bindings         |
| `<C-Space> Space` | Commands - searchable picker from [Chord](https://github.com/sravioli/chord.wz) |
| `<C-Space> ?` | Key help - every binding, grouped by mode |
| `<C-Space> o` | [Harbor](https://github.com/sravioli/harbor.wz) - workspaces and sessions |
| `<C-Space> j` | [jetpack](https://github.com/sravioli/jetpack.wz) - sync, update, undo plugins |
| `<C-Space> w` | Window - pane management                     |
| `<C-Space> p` | [Lantern](https://github.com/sravioli/lantern.wz) - colorscheme, font, GPU, appearance |
| `<C-Space> f` | Font - adjust font size                      |
| `<C-Space> c` | Copy - Vim-style text selection              |
| `<C-Space> s` | Search - pattern matching                    |

## Navigate the wiki

<table>
<tr>
<td width="50%">

### Using the config

- **[Keybindings](Keybindings)** - All keymaps, modal tables, defaults
- **[Customization](Customization)** - Overrides, status bar, keys, themes, pickers
- **[Recipes](Recipes)** - Practical examples and tips

</td>
<td width="50%">

### Reference and help

- **[Architecture](Architecture)** - Project structure, plugins, load order
- **[Platform Setup](Platform-Setup)** - Windows, Linux, macOS specifics
- **[Troubleshooting](Troubleshooting)** - FAQ and common issues
- **[Contributing](Contributing)** - How to contribute

</td>
</tr>
</table>
