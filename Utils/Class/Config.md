# Utils.Class.Config

## Overview

This class allows you to create a new Wezterm configuration object and extend it
with additional modules.

## Usage

~~~lua
-- this repo wezterm.lua
local Config = require("utils.class.config"):new()

require "events.update-status"
require "events.format-tab-title"
require "events.new-tab-button-click"
require "events.augment-command-palette"

return Config:add("config"):add "mappings"
~~~

## Class Methods

### `:new()`

Initializes a new `Config` object. This method creates a new Wezterm
configuration object and sets it to strict mode if `wezterm.config_builder()`
is available.

#### Returns

- `Utils.Class.Config`: A new instance of the Wezterm configuration.

#### Example

~~~lua
local Config = require("utils.class.config")
local config = Config:new()
~~~

### `:add(spec)`

Adds a module to the Wezterm configuration. This function allows you to extend
the Wezterm configuration by adding new options from a specified module. You can
provide either a string (Lua `require()` path) or a table.

#### Parameters

- `spec` (string|table): Lua `require()` path to a config table or a config table.

#### Returns

- `Utils.Class.Config`: The modified Config object with the new options.

#### Example

~~~lua
local Config = require("utils.class.config")
local config = Config:new()
config:add("module.name") -- Adds configuration from a module
config:add({
  font_size = 14,
  color_scheme = "Dracula"
}) -- Adds configuration directly from a table
~~~

## Example Usage

Here is an example of how to use the `Utils.Class.Config` class to create and
extend a Wezterm configuration:

~~~lua
local Config = require("utils.class.config")
local config = Config:new()

-- Adding configuration from a module
config:add("my.config.module")

-- Adding configuration directly from a table
config:add({
  font_size = 14,
  color_scheme = "Dracula"
})

return config
~~~

## Known Issues

- Calling `:add(spec)` with spec as a `Utils.Class.Config` object does not work.

---

This module is licensed under the GNU General Public License v3.0. For more
information, refer to the
[license](https://github.com/sravioli/wezterm/blob/main/.github/license) file
