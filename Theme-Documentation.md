## General Settings

- `spacing`:
   - takes: __integer__
   - description: defines the amount of cells/space to show between the separator and its neighbors.

- `padding`: 
   - takes: __integer__
   - description: defines the amount of padding to show.

- `hide_ascii`:
   - takes: __boolean__
   - description: do not display ASCII art.

- `hide_bar_delimiters`:
   - takes: __boolean__
   - description: do not display bar delimiters i.e. the characters that enclose the bar glyphs.

- `prefer_small_ascii`:
   - takes: __boolean__
   - description: prefer smaller ASCII variants.

- `separator`: 
   - takes: __string__
   - description: defines the separator character, i.e. the character between the keys and the readouts.

- `key_color`:
   - takes: __color__ _(case-insensitive)_
   - description: defines the color of the keys.
   - possible values:
      - Black
      - White
      - Red 
      - Green
      - Blue
      - Yellow
      - Magenta
      - Green
      - Cyan
      - LightRed 
      - LightGreen
      - LightBlue
      - LightYellow
      - LightMagenta
      - LightGreen
      - LighCyan

- `separator_color`:
   - takes: __string__ _(case-insensitive)_
   - description: defines the color of the separator.
   - possible values:
      - Black
      - White
      - Red 
      - Green
      - Blue
      - Yellow
      - Magenta
      - Green
      - Cyan
      - LightRed 
      - LightGreen
      - LightBlue
      - LightYellow
      - LightMagenta
      - LightGreen
      - LighCyan

- `palette`:
   - takes: __string__ _(case-sensitive)_
   - description: display the color palette used by the terminal emulator.
   - note: palette is only shown if it is explicitly specified in your theme.
   - possible values:
      - Dark
      - Light
      - Full

---

## [bar]

- `glyph`:
   - takes: __string__
   - description: defines the glyph used to indicate the progress of bars.

- `symbol_open`:
   - takes: __char__
   - description: defines the symbol displayed at the start of bars.

- `symbol_close`:
   - takes: __char__
   - description: defines the symbol displayed at the end of bars.

- `visible`:
   - takes: __boolean__
   - description: defines the visibility of bars.

---

## [box]

- `title`:
   - takes: __string__
   - description: defines the title of the box.

- `visible`:
   - takes: __boolean__
   - description: defines the visibility of the box.

---

## [box.inner_margin]

- `x`:
   - takes: __string__
   - description: defines the amount of horizontal space between the box and the content within it.

- `y`:
   - takes: __boolean__
   - description: defines the amount of vertical space between the box and the content within it.

---

## [custom_ascii]
- `color`:
   - takes: __string__ _(case-insensitive)_
   - description: defines the color of custom ASCII art.
   - possible values:
      - Black
      - White
      - Red 
      - Green
      - Blue
      - Yellow
      - Magenta
      - Green
      - Cyan
      - LightRed 
      - LightGreen
      - LightBlue
      - LightYellow
      - LightMagenta
      - LightGreen
      - LighCyan

- `path`:
   - takes: __string__ _(case-sensitive)_
   - description: defines the path to a file containing custom ASCII art.
   - note: if this option is not specified, _macchina_ will default to built-in ASCII art.

---

## [randomize]
- `key_color`:
   - takes: __boolean__
   - description: defines whether to randomize the key colors. 

- `separator_color`:
   - takes: __string__ _(case-sensitive)_
   - description: defines whether to randomize the separator color. 

---

## [keys]

- `host`:
   - takes: __string__
   - description: defines the text of the Host key.

- `kernel`:
   - takes: __string__
   - description: defines the text of the Kernel key.

- `os`:
   - takes: __string__
   - description: defines the text of the OperatingSystem key.

- `machine`:
   - takes: __string__
   - description: defines the text of the Machine key.

- `de`:
   - takes: __string__
   - description: defines the text of the DesktopEnvironment key.

- `wm`:
   - takes: __string__
   - description: defines the text of the WindowManager key.

- `distro`:
   - takes: __string__
   - description: defines the text of the Distribution key.

- `terminal`:
   - takes: __string__
   - description: defines the text of the Terminal key.

- `shell`:
   - takes: __string__
   - description: defines the text of the Shell key.

- `local_ip`:
   - takes: __string__
   - description: defines the text of the LocalIP key.

- `uptime`:
   - takes: __string__
   - description: defines the text of the Uptime key.

- `memory`:
   - takes: __string__
   - description: defines the text of the Memory key.

- `battery`:
   - takes: __string__
   - description: defines the text of the Battery key.

- `backlight`:
   - takes: __string__
   - description: defines the text of the Backlight key.

- `resolution`:
   - takes: __string__
   - description: defines the text of the Resolution key.

- `cpu_load`:
   - takes: __string__
   - description: defines the text of the ProcessorLoad key.

- `cpu`:
   - takes: __string__
   - description: defines the text of the Processor key.
