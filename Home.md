# sravioli/wezterm

A feature-rich, highly customizable [WezTerm](https://wezfurlong.org/wezterm/)
configuration written in Lua. Transforms stock WezTerm into a modern,
Vim-flavored terminal experience with responsive UI, modal keybindings,
interactive pickers, and a powerful extensibility system.

> **Requires [WezTerm nightly](https://wezfurlong.org/wezterm/installation.html)**

## Features at a glance

| Feature                   | Description                                                             |
| ------------------------- | ----------------------------------------------------------------------- |
| **Responsive status bar** | Battery, clock, hostname, cwd — gracefully adapts to terminal width     |
| **6 modal modes**         | Copy, Search, Font, Window, Pick, Help — each with guided prompts       |
| **4 built-in pickers**    | Colorscheme (29 themes), Font (18 families), Font size, Font leading    |
| **Vim-style keybindings** | 50+ mappings with `<C-Space>` leader key, Vim syntax auto-translated    |
| **Override system**       | Customize without editing core files via `overrides/` directory         |
| **Cross-platform**        | Windows (PowerShell, WSL), Linux, macOS with platform-aware defaults    |
| **Smart tab bar**         | Process/directory detection, Neovim integration, shell-aware formatting |
| **GPU auto-selection**    | Automatic best-adapter picking with battery-aware power preference      |

## Quick start

After [installing](https://github.com/sravioli/wezterm#installation) the
configuration, press `Ctrl+Space` then `h` to enter **Help Mode** and see all
available keybindings at a glance.

**Essential leader combos:**

| Keys          | Mode                                    |
| ------------- | --------------------------------------- |
| `<C-Space> h` | Help — shows all keybindings            |
| `<C-Space> w` | Window — pane management                |
| `<C-Space> p` | Pick — colorscheme, font, size, leading |
| `<C-Space> f` | Font — adjust font size                 |
| `<C-Space> c` | Copy — Vim-style text selection         |
| `<C-Space> s` | Search — pattern matching               |

## Navigate the wiki

<table>
<tr>
<td width="50%">

### Using the config

- **[Keybindings](Keybindings)** — All keymaps, modal tables, defaults
- **[Customization](Customization)** — Override config, add pickers, themes
- **[Recipes](Recipes)** — Practical examples and tips

</td>
<td width="50%">

### Reference & help

- **[Architecture](Architecture)** — Project structure, load order, patterns
- **[Platform Setup](Platform-Setup)** — Windows, Linux, macOS specifics
- **[Troubleshooting](Troubleshooting)** — FAQ and common issues
- **[Contributing](Contributing)** — How to contribute

</td>
</tr>
</table>
