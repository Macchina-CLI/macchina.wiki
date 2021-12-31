- Looking for all the command-line options? [Follow me](https://github.com/Macchina-CLI/macchina/blob/main/doc/adoc/macchina.1.adoc)

The configuration file defines the behavior of _macchina_, it does not allow for
much customization. See [macchina.toml](https://github.com/Macchina-CLI/macchina/blob/main/doc/macchina.toml) as an example.

In order for _macchina_ to be able to read the configuration file, you need to
place `macchina.toml` in:

- `$XDG_CONFIG_HOME/macchina` on Linux and the BSDs.
- `$HOME/.config/macchina` on macOS.
- `%AppData%/macchina` on Windows.

If _macchina_ is not utilizing your configuration file, despite you placing it
in the correct location, you should tell _macchina_ where to find it by passing
the file's path to `--config`.