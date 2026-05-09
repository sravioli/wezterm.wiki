# Keybindings

All keybindings use Vim-style notation. The **leader key** is `<C-Space>`
(`Ctrl+Space`) with a 1000ms timeout. Modifier keys:

| Notation   | Modifier        |
| ---------- | --------------- |
| `C`        | Ctrl            |
| `S`        | Shift           |
| `A` or `M` | Alt             |
| `W`        | Super / Windows |

## Mode switching

Modes are activated via leader key combos. Press `<ESC>` to exit any mode.

| Keys        | Mode    | Behavior                                                      |
| ----------- | ------- | ------------------------------------------------------------- |
| `<leader>h` | Help    | One-shot - shows all keybindings as a reference overlay       |
| `<leader>w` | Window  | Sticky - stays active until `<ESC>` for pane management       |
| `<leader>f` | Font    | Sticky - stays active until `<ESC>` for font size adjustments |
| `<leader>c` | Copy    | Built-in - Vim-style text selection and navigation            |
| `<leader>s` | Search  | Built-in - pattern matching and navigation                    |
| `<leader>p` | Lantern | One-shot - quick access to Lantern selectors                  |

Each mode shows **guided prompts** in the tab bar, styled with a distinct color.
Prompts adapt responsively to the terminal width - if space is tight, they
truncate or paginate automatically. Hidden keys `<C-S-A-Left>` / `<C-S-A-Right>`
navigate between hint pages.

---

## Modal keymaps

### Copy mode

Vim-style text selection and scrollback navigation.

<details>
<summary>Show all copy-mode keybindings</summary>

| Key       | Action                                   |
| --------- | ---------------------------------------- |
| `<ESC>`   | Exit copy mode                           |
| `<Tab>`   | Jump word forward                        |
| `<S-Tab>` | Jump word backward                       |
| `<CR>`    | Jump to start of next line               |
| `<Space>` | Set selection mode to cell               |
| `0`       | Jump to start of line                    |
| `$`       | Jump to end of line content              |
| `^`       | Jump to start of line content            |
| `,`       | Jump again backward                      |
| `;`       | Jump again                               |
| `F`       | Jump backward (prev char off)            |
| `f`       | Jump forward (prev char off)             |
| `T`       | Jump backward (prev char on)             |
| `t`       | Jump forward (prev char on)              |
| `G`       | Jump to scrollback bottom                |
| `g`       | Jump to scrollback top                   |
| `h`       | Move left                                |
| `j`       | Move down                                |
| `k`       | Move up                                  |
| `l`       | Move right                               |
| `H`       | Jump to viewport top                     |
| `L`       | Jump to viewport bottom                  |
| `M`       | Jump to viewport middle                  |
| `V`       | Set selection mode to line               |
| `v`       | Set selection mode to cell               |
| `<C-v>`   | Set selection mode to block              |
| `O`       | Jump to selection other end (horizontal) |
| `o`       | Jump to selection other end              |
| `b`       | Jump backward word                       |
| `e`       | Jump forward word end                    |
| `w`       | Jump forward word                        |
| `<C-d>`   | Move by page down                        |
| `<C-u>`   | Move by page up                          |
| `y`       | Copy selection and exit                  |

</details>

### Search mode

Pattern matching and search navigation.

<details>
<summary>Show all search-mode keybindings</summary>

| Key                | Action                   |
| ------------------ | ------------------------ |
| `<ESC>`            | Exit search mode         |
| `<C-n>` / `<Down>` | Jump to next match       |
| `<C-N>` / `<Up>`   | Jump to prior match      |
| `<C-r>`            | Cycle match type         |
| `<C-u>`            | Clear search pattern     |
| `<PageUp>`         | Jump to prior match page |
| `<PageDown>`       | Jump to next match page  |

</details>

### Font mode

Interactive font size adjustment. This mode is **sticky** - it stays active
until you press `<ESC>`.

<details>
<summary>Show all font-mode keybindings</summary>

| Key     | Action             |
| ------- | ------------------ |
| `<ESC>` | Exit font mode     |
| `+`     | Increase font size |
| `-`     | Decrease font size |
| `0`     | Reset font size    |

</details>

### Window mode

Pane management: splitting, navigation, resizing, and more. This mode is
**sticky** - it stays active until you press `<ESC>`.

<details>
<summary>Show all window-mode keybindings</summary>

| Key                  | Action                        |
| -------------------- | ----------------------------- |
| `<ESC>`              | Exit window mode              |
| `p`                  | Pick pane                     |
| `x`                  | Swap with active pane         |
| `q`                  | Close current pane            |
| `o`                  | Toggle pane zoom state        |
| `v`                  | Split horizontal              |
| `s`                  | Split vertical                |
| `h` / `<LeftArrow>`  | Activate pane to the left     |
| `j` / `<DownArrow>`  | Activate pane below           |
| `k` / `<UpArrow>`    | Activate pane above           |
| `l` / `<RightArrow>` | Activate pane to the right    |
| `<`                  | Adjust pane size to the left  |
| `>`                  | Adjust pane size to the right |
| `+`                  | Adjust pane size upwards      |
| `-`                  | Adjust pane size downwards    |

</details>

### Lantern mode

Quick access to Lantern wicks. This mode is **one-shot** - it exits after a
single selection.

<details>
<summary>Show all Lantern-mode keybindings</summary>

| Key     | Action                    |
| ------- | ------------------------- |
| `<ESC>` | Exit Lantern mode         |
| `c`     | Colorscheme selector      |
| `f`     | Font selector             |
| `s`     | Font size selector        |
| `l`     | Line height selector      |
| `g`     | GPU selector              |
| `o`     | Window opacity selector   |
| `p`     | Window padding selector   |
| `u`     | Cursor style selector     |
| `i`     | Inactive pane opacity     |
| `a`     | Font ligatures selector   |
| `t`     | Tab bar style selector    |

</details>

### Help mode

Reference overlay showing default keybindings. This mode is **one-shot** - press
any shown key to execute it, or `<ESC>` to dismiss.

---

## Default keymaps

These keybindings are always available (outside of any modal key table).

| Key                    | Action                                   |
| ---------------------- | ---------------------------------------- |
| `<C-Tab>`              | Next tab                                 |
| `<C-S-Tab>`            | Previous tab                             |
| `<M-CR>`               | Toggle fullscreen                        |
| `<C-S-c>`              | Copy to clipboard                        |
| `<C-S-v>`              | Paste from clipboard                     |
| `<C-S-f>`              | Search current selection or empty string |
| `<C-S-k>`              | Clear scrollback buffer                  |
| `<C-S-l>`              | Show debug overlay                       |
| `<C-S-n>`              | Spawn new window                         |
| `<C-S-p>`              | Activate command palette                 |
| `<C-S-r>`              | Reload configuration                     |
| `<C-S-t>`              | Spawn tab in current pane domain         |
| `<C-S-u>`              | Character select (copy to clipboard)     |
| `<C-S-w>`              | Close current tab (with confirmation)    |
| `<C-S-z>`              | Toggle pane zoom state                   |
| `<PageUp>`             | Scroll up by page                        |
| `<PageDown>`           | Scroll down by page                      |
| `<C-S-Insert>`         | Paste from primary selection             |
| `<C-Insert>`           | Copy to primary selection                |
| `<C-S-Space>`          | Quick select                             |
| `<C-S-">`              | Split horizontal (current pane domain)   |
| `<C-S-%>`              | Split vertical (current pane domain)     |
| `<C-M-h>`              | Activate pane to the left                |
| `<C-M-j>`              | Activate pane below                      |
| `<C-M-k>`              | Activate pane above                      |
| `<C-M-l>`              | Activate pane to the right               |
| `<S-M-t>`              | Show launcher                            |
| `<S-F1>` ... `<S-F24>` | Activate tab 1-24                        |

## Adding custom keybindings

Keybindings are defined in `mappings/default.lua` using Vim-style notation that
is automatically translated to WezTerm's native format. See the
[Customization](Customization) wiki page for details and examples.
