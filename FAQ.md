## How does macchina fetch system information?
_macchina_ relies on [libmacchina](https://github.com/Macchina-CLI/libmacchina) to fetch system information.

## Where do I file issues?
Before I can tell you this, I must mention the two components that make up _macchina_. The first being _macchina_ itself, the program that bundles the different features provided by libmacchina, and displays them on your screen using all sorts of sorcery. The second component, is _libmacchina_, the library that looks around your system and fetches the information you want.

If the issue you're experiencing is related to fetching, e.g. incorrect system information, or maybe an element failed when it shouldn't have, then [libmacchina](https://github.com/Macchina-CLI/libmacchina) is where you should file the issue.

If you're experiencing visual bugs, or you'd like to request new visual changes/features, then file an issue in this repository.

## Where can I track the progress of macchina?
By now, you know that there's two components to _macchina_: the program itself, and the library. Each have their own projects page where we keep track of issues, manage our todos and chuck in future ideas:

- [macchina's projects page](https://github.com/Macchina-CLI/macchina/projects/1)
- [libmacchina's projects page](https://github.com/Macchina-CLI/libmacchina/projects/1)

## Why is X feature missing?
Although _macchina_ is stable for day to day use on all the platforms that we support, it is still a work in progress.
Some features cannot be implemented without hurting the program's performance, and we try and stay away from those.

Other features still haven't made it into the program, but they eventually will, see [#39](https://github.com/Macchina-CLI/macchina/issues/39) for example.

## Configuration
Macchina looks for a configuration file in `XDG_CONFIG_HOME/macchina` and the file should be named `macchina.toml`, an example configuration file can be found within the source code ([macchina.toml](https://github.com/Macchina-CLI/macchina/blob/main/macchina.toml))

## Why is my platform not supported?
_macchina_ and _libmacchina_ are still in their infancy, which is why we haven't implemented support for certain operating systems.
If you'd like us to add support for your platform, consider [filing an issue](https://github.com/Macchina-CLI/macchina/issues/new/choose) and we'll do our best to get the program running on your machine in no time!