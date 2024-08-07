# Utils.Class.Icons

## Overview

The `Utils.Class.Icons` module is a Lua class designed to provide a comprehensive
set of icons for various elements within Wezterm.  This class includes icons for
separators, battery states, numbers, and program-specific icons.  It leverages
Nerd Fonts to ensure a consistent and visually appealing set of icons across the
terminal.

## Usage

~~~lua
local Icons = require("utils.class.icon")

-- Accessing separators
local left_sep = Icons.Sep.tb.left

-- Accessing battery icons
local full_battery = Icons.Bat.Full["100"]
local charging_battery = Icons.Bat.Charging["50"]
local discharging_battery = Icons.Bat.Discharging["30"]

-- Accessing numeric icons
local num_three = Icons.Nums[3]

-- Accessing program icons
local bash_icon = Icons.Progs["bash"]

-- Accessing notification icon
local notification_icon = Icons.Notification
~~~

## Features

- **Tab Bar Separators**: Icons for leftmost, left, and right separators.
- **Status Bar Separators**: Icons for left, right, and modal separators.
- **Battery Icons**: Icons for full, charging, and discharging battery states.
- **Numeric Icons**: A set of numeric icons from 1 to 10.
- **Program Icons**: Icons associated with specific programs and commands.
- **Notification Icon**: An icon for notifications.

## Class Structure

The `Utils.Class.Icons` class is structured into several sub-classes, each
providing a specific set of icons.

### Icons.Sep

This class provides icons for separators used in the tab bar and status bar.

- **Tab Bar Separators (`tb`)**
  - `leftmost`: `▐`
  - `left`: ``
  - `right`: ``
- **Status Bar Separators (`sb`)**
  - `left`: ``
  - `right`: ``
  - `modal`: ``
- **Block Separator**
  - `block`: `█`

### Icons.Bat

This class provides icons for different battery states, including full, charging,
and discharging.

- **Full Battery (`Full`)**
  - `100`: `󰁹`
- **Charging Battery (`Charging`)**
  - `00`: `󰂃`
  - `10`: `󰢜`
  - `20`: `󰂆`
  - `30`: `󰂇`
  - `40`: `󰂈`
  - `50`: `󰢝`
  - `60`: `󰂉`
  - `70`: `󰢞`
  - `80`: `󰂊`
  - `90`: `󰂋`
  - `100`: `󰂅`
- **Discharging Battery (`Discharging`)**
  - `00`: `󰂎`
  - `10`: `󰁺`
  - `20`: `󰁻`
  - `30`: `󰁼`
  - `40`: `󰁽`
  - `50`: `󰁾`
  - `60`: `󰁿`
  - `70`: `󰂀`
  - `80`: `󰂁`
  - `90`: `󰂂`
  - `100`: `󰁹`

### Icons.Nums

This class provides a set of numeric icons.

- `1`: `󰬺`
- `2`: `󰬻`
- `3`: `󰬼`
- `4`: `󰬽`
- `5`: `󰬾`
- `6`: `󰬿`
- `7`: `󰭀`
- `8`: `󰭁`
- `9`: `󰭂`
- `10`: `󰿩`

### Icons.Progs

This class provides icons associated with specific programs and commands.

- `cmd.exe`: `󰲍`
- `Topgrade`: `󰎤`
- `bash`: `󰲬`
- `btm`: `󰢀`
- `cargo`: `󰛢`
- `curl`: `󰘧`
- `docker`: `󰡁`
- `docker-compose`: `󰡁`
- `fish`: `󰲫`
- `gh`: `󰓿`
- `git`: `󰓼`
- `go`: `󰛶`
- `htop`: `󰲵`
- `btop`: `󰢁`
- `kubectl`: `󰡁`
- `kuberlr`: `󰡁`
- `lazydocker`: `󰡁`
- `lua`: `󰛴`
- `python`: `󰛿`
- `perl`: `󰚁`
- `make`: `󰛷`
- `node`: `󰓾`
- `nvim`: `󰓲`
- `pacman`: `󰓻`
- `paru`: `󰓻`
- `psql`: `󰛟`
- `pwsh.exe`: `󰲍`
- `ruby`: `󰲴`
- `sudo`: `󰙴`
- `vim`: `󰓽`
- `wget`: `󰛹`
- `zsh`: `󰘡`
- `lazygit`: `󰓿`

### Notification Icon

- `Notification`: ``

---

This module is licensed under the GNU General Public License v3.0.  For more
information, refer to the [license](https://github.com/sravioli/wezterm/blob/main/.github/license).
