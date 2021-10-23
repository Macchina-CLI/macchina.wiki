```
USAGE:
    macchina [FLAGS] [OPTIONS]

FLAGS:
    -b, --bar                 Displays bars instead of numerical values
    -W, --current-shell       Toggles between the current shell or the default one
    -d, --doctor              Checks the system for failures
        --export-config       Prints the config file to stdout
    -h, --help                Prints help information
        --list-themes         Lists all available themes: built-in and custom
    -k, --long-kernel         Lengthens kernel output
    -S, --long-shell          Lengthens shell output
        --no-ascii            Removes the ascii art
    -D, --no-bar-delimiter    Hides the bar's delimiters
        --no-box              Removes the box surrounding system information
    -n, --no-color            Disables color
    -K, --no-separator        Hides the separator
        --no-title            Hides the box title
    -r, --random-color        Picks a random key color for you
    -R, --random-sep-color    Picks a random separator color for you
    -U, --short-uptime        Shortens uptime output
        --small-ascii         Prefer smaller ASCII variants
    -V, --version             Prints version information

OPTIONS:
    -L, --box-inner-margin-x <box-inner-margin-x>    Specify the horizontal inner margin value of the box [default: 1]
    -J, --box-inner-margin-y <box-inner-margin-y>    Specify the vertical inner margin value of the box [default: 0]
        --box-title <box-title>                      Overrides the title of the box
    -c, --color <color>
            Specify the key color [possible values: Red, Green, Blue, Yellow, Cyan, Magenta, Black, White]

        --config <config>                            Specify the config file
        --custom-ascii <custom-ascii>
            Specify your own ASCII art from a text file (supports ANSI escape codes)

    -A, --custom-ascii-color <custom-ascii-color>    Overrides all colors in the ASCII art with a specified one
    -H, --hide <hide>...
            Hides the specified elements [possible values: Host, Machine, Kernel, Distribution, OperatingSystem,
            DesktopEnvironment, WindowManager, Packages, Shell, Terminal, LocalIP, Backlight, Resolution, Uptime,
            Processor, ProcessorLoad, Memory, Battery]
    -i, --interface <interface>                      Specify the network interface
    -P, --padding <padding>                          Specify the amount of left padding to use (when the box is hidden)
    -p, --palette <palette>                          Displays color palette [possible values: Light, Dark, Full]
    -C, --separator-color <separator-color>
            Specify the separator color [possible values: Red, Green, Blue, Yellow, Cyan, Magenta, Black, White]

    -X, --show-only <show-only>...
            Displays only the specified elements [possible values: Host, Machine, Kernel, Distribution, OperatingSystem,
            DesktopEnvironment, WindowManager, Packages, Shell, Terminal, LocalIP, Backlight, Resolution, Uptime,
            Processor, ProcessorLoad, Memory, Battery]
    -s, --spacing <spacing>                          Specify the amount of spacing between to use
    -t, --theme <theme>                              Specify the theme
```