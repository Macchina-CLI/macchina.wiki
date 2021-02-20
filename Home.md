## You made it to the wiki page
Let's get down to the nitty gritty of Macchina's capabilities!

### The basics
Macchina can be launched without any arguments by running `macchina` in your command-line.
The output of this command is very basic, and doesn't include all of what Macchina allows you to do.
_So let's see what we can do, shall we!_

Macchina has several arguments for you to use to extend its capabalities and aesthetics, 
modify its output or hide its elements.

- `--palette / -p`: display the palette.
- `--no-color / -n`: disable colors.
- `--color / -c <color>`: color the keys using the specified color, e.g. `macchina --color blue` will display the keys in blue.
- `--separator-color / -C <color>`: color the separator using the specified color.

  _Supported colors_: red, green, blue, magenta, yellow, cyan, black, white

- `--random-color / -r`: let Macchina take control of the key coloring, it'll pick a different color for you everytime you run the program.
- `--bar / -b` turns values into bars, sort of like a progress bar, this is only available for memory usage and battery percentage.
- `--theme / -t <theme>` change the default theme to the specified one [def, alt, long]
- `--padding / -P <amount>` change the default padding to the specified amount (accepts unsigned integers)
- `--spacing / -S <amount>` change the default spacing to the specified amount (accepts unsigned integers)
- `--hide / -H <element>`: hide the specified elements, this will improve performance depending on which element you chose to hide.

  _Hideable elements_: host, distro, kern, pkgs, sh, term, cpu, mem, up, bat

- `--short-shell / -s` tells Macchina to display the name of the active shell, rather than its path.
- `--help / -h`: in case you ever forget an argument or want to know more about the inner workings of Macchina.
- `--version / -v`: prints out the version number.

You're probably wondering what else can Macchina do, and to that I say: I don't know yet but the next update most definitely will bring something new to the table.