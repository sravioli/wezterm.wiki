# sravioli/wezterm

A feature-rich, highly customizable [WezTerm](https://wezfurlong.org/wezterm/)
configuration written in Lua. It turns stock WezTerm into a modern,
Vim-flavored terminal experience with responsive UI, modal keybindings,
Lantern selectors, and a plugin-oriented extension layer.

> **Requires [WezTerm nightly](https://wezfurlong.org/wezterm/installation.html)**

## Features at a glance

| Feature                    | Description                                                               |
| -------------------------- | ------------------------------------------------------------------------- |
| **Responsive status bar**  | Battery, clock, hostname, cwd, mode, and key hints adapt to available width |
| **6 modal modes**          | Copy, Search, Font, Window, Lantern, Help, each with guided prompts        |
| **11 Lantern selectors**   | Colorschemes, fonts, GPU, opacity, padding, cursor, ligatures, tab style   |
| **Vim-style keybindings**  | `<C-Space>` leader key with Chord translating Vim notation to WezTerm keys |
| **Plugin-backed UI**       | Ribbon formats segments, Sigil provides icons, Warp/Memo/Log handle helpers |
| **Override system**        | Customize without editing core files via the `overrides/` directory        |
| **Cross-platform defaults**| Windows, Linux, macOS, WSL, GPU, and font-aware defaults                   |
| **Smart tab bar**          | Process/directory detection, Neovim integration, shell-aware formatting    |

## Quick start

After [installing](https://github.com/sravioli/wezterm#installation) the
configuration, press `Ctrl+Space` then `h` to enter **Help Mode** and see the
available keybindings.

**Essential leader combos:**

| Keys          | Mode                                         |
| ------------- | -------------------------------------------- |
| `<C-Space> h` | Help - shows default keybindings             |
| `<C-Space> w` | Window - pane management                     |
| `<C-Space> p` | Lantern - colorscheme, font, GPU, appearance |
| `<C-Space> f` | Font - adjust font size                      |
| `<C-Space> c` | Copy - Vim-style text selection              |
| `<C-Space> s` | Search - pattern matching                    |

## Navigate the wiki

<table>
<tr>
<td width="50%">

### Using the config

- **[Keybindings](Keybindings)** - All keymaps, modal tables, defaults
- **[Customization](Customization)** - Overrides, custom wicks, themes, status bar
- **[Recipes](Recipes)** - Practical examples and tips

</td>
<td width="50%">

### Reference & help

- **[Architecture](Architecture)** - Project structure, load order, patterns
- **[Platform Setup](Platform-Setup)** - Windows, Linux, macOS specifics
- **[Troubleshooting](Troubleshooting)** - FAQ and common issues
- **[Contributing](Contributing)** - How to contribute

</td>
</tr>
</table>
