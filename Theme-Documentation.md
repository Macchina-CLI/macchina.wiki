- `spacing` defines the amount of cells/space to show between the separator and its neighbors.
   - takes: __integer__

- `padding` defines the amount of padding to show.
   - takes: __integer__
   
- `hide_ascii` to hide ASCII art.
   - takes: __boolean__

- `hide_bar_delimiters` to hide bar delimiters i.e. the characters that enclose the bar glyphs.
   - takes: __boolean__

- `prefer_small_ascii` to prefer smaller ASCII variants.
   - takes: __boolean__

- `separator` defines the separator character, i.e. the character between the keys and the readouts.
   - takes: __string__

- `key_color` defines the color of the keys.
   - takes: __color__ _(case-insensitive)_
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

- `separator_color` defines the color of the separator.
   - takes: __string__ _(case-insensitive)_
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

- `palette` display the color palette used by the terminal emulator.
   - takes: __string__ _(case-sensitive)_
   - note: if this option is not specified, macchina will not show your palette.
   - possible values:
      - Dark
      - Light
      - Full

## [bar]

- `glyph` defines the glyph used to indicate the progress of bars.
   - takes: __string__

- `symbol_open` defines the symbol displayed at the start of bars.
   - takes: __char__

- `symbol_close` defines the symbol displayed at the end of bars.
   - takes: __char__

- `visible` defines the visibility of bars.
   - takes: __boolean__

## [box]

- `title` defines the title of the box.
   - takes: __string__

- `visible` defines the visibility of the box.
   - takes: __boolean__

## [box.inner_margin]

- `x` defines the amount of horizontal space between the box and the content within it.
   - takes: __string__

- `y` defines the amount of vertical space between the box and the content within it.
   - takes: __boolean__

## [custom_ascii]

- `color` defines the color of custom ASCII art.
   - takes: __string__ _(case-insensitive)_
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

- `path` defines the path to a file containing custom ASCII art.
   - takes: __string__ _(case-sensitive)_
   - note: if this option is not specified, _macchina_ will default to built-in ASCII art.

## [randomize]

- `key_color` defines whether to randomize the key colors. 
   - takes: __boolean__

- `separator_color` defines whether to randomize the separator color. 
   - takes: __string__ _(case-sensitive)_

## [keys]

- `host` defines the text of the Host key.
   - takes: __string__

- `kernel` defines the text of the Kernel key.
   - takes: __string__

- `os` defines the text of the OperatingSystem key.
   - takes: __string__

- `machine` defines the text of the Machine key.
   - takes: __string__

- `de` defines the text of the DesktopEnvironment key.
   - takes: __string__

- `wm` defines the text of the WindowManager key.
   - takes: __string__
   
- `distro` defines the text of the Distribution key.
   - takes: __string__
   
- `terminal` defines the text of the Terminal key.
   - takes: __string__
   
- `shell` defines the text of the Shell key.
   - takes: __string__
   
- `local_ip` defines the text of the LocalIP key.
   - takes: __string__
   
- `uptime` defines the text of the Uptime key.
   - takes: __string__
   
- `memory` defines the text of the Memory key.
   - takes: __string__
   
- `battery` defines the text of the Battery key.
   - takes: __string__
   
- `backlight` defines the text of the Backlight key.
   - takes: __string__
   
- `resolution` defines the text of the Resolution key.
   - takes: __string__
   
- `cpu_load` defines the text of the ProcessorLoad key.
   - takes: __string__
   
- `cpu` defines the text of the Processor key.
   - takes: __string__