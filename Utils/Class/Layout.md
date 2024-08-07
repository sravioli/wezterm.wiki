# Utils.Class.Layout

## Overview

The `Utils.Class.Layout` module is a Lua class designed to simplify the creation
and management of formatted text layouts in Wezterm.  It abstracts the complexity
of handling Wezterm's
[`FormatItem`](https://wezfurlong.org/wezterm/config/lua/wezterm/format.html)
objects by providing a clear and concise API.

## Usage

~~~lua
local Layout = require "utils.class.layout"
local layout = Layout:new "ExampleLayout"

layout:push("Black", "White", "Hello, Wezterm!", { "Bold", "Italic" })
layout:push("Red", "Blue", "Another text", { "Underline", "Single" })

-- Format and print the layout
print(layout:format())

-- Clear the layout
layout:clear()

-- Debug the layout
layout:debug(true)
~~~

## Features

- **Simplified Layout Management**: Provides a straightforward way to build and
  manage text layouts with various attributes.
- **Attribute Support**: Supports all attributes defined by Wezterm's
  [`FormatItem`](https://wezfurlong.org/wezterm/config/lua/wezterm/format.html),
  including underline styles, text intensity, and color settings.
- **Color Handling**: Allows defining colors using ANSI colors, named colors, RGB
  values, or Wezterm's color objects.
- **Logging**: Includes logging capabilities to help debug layout creation and
  formatting processes.

## Class Structure

The `Utils.Class.Layout` class is designed to encapsulate the complexity of
Wezterm's formatting options, making it easier to manage and debug text layouts.

### Attributes

The class supports the following attributes for text styling:

- `"None"`: Reset attributes.
- `"NoUnderline"`: No underline.
- `"Single"`: Single underline.
- `"Double"`: Double underline.
- `"Curly"`: Curly underline.
- `"Dotted"`: Dotted underline.
- `"Dashed"`: Dashed underline.
- `"Normal"`: Normal intensity.
- `"Bold"`: Bold intensity.
- `"Half"`: Half intensity.
- `"Italic"`: Italic text.
- `"NoItalic"`: No italic text.

## Methods

### `:new(name?)`

Creates a new `Utils.Class.Layout` instance.

**Parameters:**

- `name` \[string\] (_optional_) - name of the layout for logging purposes.

**Returns:**

- `instance` \[`Utils.Class.Layout`\] - new class instance.

**Example:**

~~~lua
local layout = Layout:new("MyLayout")
~~~

### `:push(background, foreground, text, attributes?)`

Adds a text element to the layout with specified background and foreground colors
and optional attributes.

**Parameters:**

- `background` \[`string`\] - Background color of the element.
- `foreground` \[`string`\] - Foreground color of the element.
- `text` \[`string`\] - Text to be added.
- `attributes?` \[`table`\] (_optional_) - Table of attributes to style the text.

**Returns:**

- `self` \[`Utils.Class.Layout`\] - updated class instance.

**Example:**

~~~lua
layout:push("Black", "White", "Hello World", { "Bold", "Italic" })
~~~

### `:clear()`

Clears all elements from the layout.

**Returns:**

- `self` \[`Utils.Class.Layout`\] - cleared class instance.

**Example:**

~~~lua
layout:clear()
~~~

### `:format()`

Formats the layout using Wezterm's `wezterm.format()`.

**Returns:**

- `format` \[`string`\] - formatted layout.

**Example:**

~~~lua
local formatted = layout:format()
~~~

### `:debug()`

Logs the layout to Wezterm's debug console.

**Parameters:**

- `formatted` \[`Boolean`\] (_optional_) - whether to log layout formatted or not.

**Example:**

~~~lua
layout:debug(true)
~~~

---

This module is licensed under the GNU General Public License v3.0.  For more
information, refer to the [license](https://github.com/sravioli/wezterm/blob/main/.github/license).
