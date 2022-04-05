- Looking for all the command-line options? [Follow me](https://github.com/Macchina-CLI/macchina/blob/main/doc/macchina.1.scd)

The configuration file allows you to modify the behavior of _macchina_. See [macchina.toml](https://github.com/Macchina-CLI/macchina/blob/main/macchina.toml) as an example. If you'd like to customize _macchina's_ looks, then the [customization wiki page](https://github.com/Macchina-CLI/macchina/wiki/Customization) is where you want to be.

In order for _macchina_ to be able to read the configuration file, you need to
place `macchina.toml` in:

- `~/.config/macchina/` on Linux and the BSDs. (or `$XDG_CONFIG_HOME/macchina/` if set)
- `$HOME/.config/macchina/` on macOS.
- `%AppData%/macchina/` on Windows.

If _macchina_ is not utilizing your configuration file, despite you placing it
in the correct location, you should tell _macchina_ where to find it by passing
the file's path to `--config`.