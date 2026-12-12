# Keybindings

All keybindings use Vim-style notation through
[Chord](https://github.com/sravioli/chord.wz). The **leader key** is
`<C-Space>` (`Ctrl+Space`) with a 1500 ms timeout. Modifier keys:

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
| `<leader>h` | Help    | One-shot - hints for the global bindings, for one key         |
| `<leader>w` | Window  | Sticky - stays active until `<ESC>` for pane management       |
| `<leader>f` | Font    | Sticky - stays active until `<ESC>` for font size adjustments |
| `<leader>c` | Copy    | Built-in - Vim-style text selection and navigation            |
| `<leader>s` | Search  | Built-in - pattern matching and navigation                    |
| `<leader>p` | [Lantern](https://github.com/sravioli/lantern.wz) | One-shot - quick access to Lantern selectors                  |

Each mode shows its keys as hints in the status bar. If the window is narrow,
the hints paginate. Hidden keys `<C-S-A-Left>` / `<C-S-A-Right>` move between
hint pages.

## Command picker and key help

[Chord](https://github.com/sravioli/chord.wz) also injects two global leader
bindings:

| Keys              | Action                                                    |
| ----------------- | --------------------------------------------------------- |
| `<leader><Space>` | Searches every command and key binding                    |
| `<leader>?`       | Opens the key help overlay, grouped by mode               |

The command picker includes the config's commands, configured keys, key-table
entries, and WezTerm's defaults. The key help overlay lists the top-level keys
and each mode's keys.

## Other leader bindings

| Keys        | Action                                                                                      |
| ----------- | ------------------------------------------------------------------------------------------- |
| `<leader>o` | [Harbor](https://github.com/sravioli/harbor.wz) workspace and session picker                |
| `<leader>b` | Previous workspace                                                                          |
| `<leader>j` | [jetpack](https://github.com/sravioli/jetpack.wz) picker: sync, update, undo, clean plugins |

While the leader is held, the status bar lists the leader bindings.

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

Interactive font size adjustment. This mode is sticky - it stays active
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

Pane management: splitting, navigation, resizing, and more. This mode is sticky
and stays active until you press `<ESC>`.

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

[Lantern](https://github.com/sravioli/lantern.wz) mode opens selectors for
config choices. This mode is one-shot and exits after a single selection.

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

Hints for the global bindings in the status bar. This mode is one-shot: press
any shown key to run it, or `<ESC>` to dismiss. For a searchable list of every
binding, use `<leader>?`.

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
| `<leader><Space>`      | Activate command picker                  |
| `<leader>?`            | Activate key help overlay                |
| `<C-S-r>`              | Reload configuration                     |
| `<C-S-t>`              | Spawn tab in current pane domain         |
| `<C-S-u>`              | Character select (copy to clipboard)     |
| `<C-S-w>`              | Close current tab (with confirmation)    |
| `<C-S-z>`              | Toggle pane zoom state                   |
| `<S-PageUp>`           | Scroll up by page                        |
| `<S-PageDown>`         | Scroll down by page                      |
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
| `<C-S-q>`              | Save Harbor workspaces and quit          |
| `<S-F1>` ... `<S-F24>` | Activate tab 1-24                        |

## Adding custom keybindings

Keybindings are defined in `mappings/default.lua` and `mappings/modes.lua`
using Vim-style notation that is translated to WezTerm's native format. To
change them, use the `mappings` field of an override file instead of editing
those files: see [Customization - Key bindings](Customization#key-bindings).
