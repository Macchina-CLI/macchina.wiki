## You made it to the wiki page
Let's get down to the nitty gritty of Macchina's capabilities!

### The basics
Macchina can be invoked without any arguments by running `macchina` in your command-line.
The output of this command is very basic, and doesn't include all of what Macchina allows you to do.
_So let's see what we can do shall we!_

Macchina has several arguments for you to use to extend its capabalities, 
modify its output or hide its elements.

- `--palette` or `-p` argument tells Macchina to display a palette, using your theme's colorscheme
- `--no-color` or `-n` argument tells Macchina not to use colors
- `--color` or `-c` argument followed by a color, tells Macchina to display a color of your choice, e.g. `macchina --color blue` will display the keys in blue

  _Supported colors_: red, green, blue, magenta, yellow, cyan, black, white

- `--random-color` or `-r` argument lets Macchina take control of the coloring, it'll pick a different color for you everytime you run the program
- `--bar` turns values into bars, sort of like a progress bar, this is only available for memory usage and battery percentage.
- `--theme <theme_name>` changes the default theme to the specified one (alt, giraffe)
- `--padding <amount>` changes the default padding to the specified one (accepts unsigned integers)
- `--hide` or `-H` argument followed by an element tells macchina to hide an element or more or all of them if you're into that

  _Hideable elements_: host, os, kern, pkgs, sh, term, cpu, mem, up, bat

- `--short-sh` or `-s` tells Macchina to display the name of the active shell, rather than its path
- `--help` or `-h` in case you ever forget an argument or want to know more about the inner workings of Macchina
- `--version` or `-v` prints out the version number

You're probably wondering what else can Macchina do, and to that I say: I don't know yet but the next update most definitely will bring something new to the table.