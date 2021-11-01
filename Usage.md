```bash
macchina 5.0.0
Aziz Ben Ali <ba.tahaaziz@gmail.com>:Marvin Haschker <marvin@haschker.me>:Uttarayan Mondal <email@uttarayan.me>
A system information fetcher, with an (unhealthy) emphasis on performance.

USAGE:
    macchina [FLAGS] [OPTIONS]

FLAGS:
        --ascii-artists    Lists the original artists of the ASCII art used by macchina
    -s, --current-shell    Toggles between the current shell or the default one
    -d, --doctor           Checks the system for failures
    -e, --export-config    Prints the config file to stdout
    -h, --help             Prints help information
    -l, --list-themes      Lists all available themes: built-in and custom
    -K, --long-kernel      Lengthens kernel output
    -S, --long-shell       Lengthens shell output
    -U, --short-uptime     Lengthens uptime output
    -v, --version          Prints version information

OPTIONS:
    -c, --config <config>          Specify the config file
    -i, --interface <interface>    Specify the network interface for the LocalIP readout
    -o, --show <show>...           Displays only the specified readouts [possible values: Host, Machine, Kernel,
                                   Distribution, OperatingSystem, DesktopEnvironment, WindowManager, Packages, Shell,
                                   Terminal, LocalIP, Backlight, Resolution, Uptime, Processor, ProcessorLoad, Memory,
                                   Battery]
    -t, --theme <theme>            Specify the theme
```