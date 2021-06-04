_Macchina_ offers built-in themes that you can switch between at any time using `--theme <Theme>`

|     Theme     | Keys   | Separator | Bars |
|      ---      |  ---   |    ---    |  --- |
| Hydrogen      | Classic | Dashed | Rounded |
| Helium        | 3 characters long | Double arrow | Squared |
| Lithium       | Long | Squiggly | Angled |
| Beryllium     | 3 characters long | Single arrow | Rounded |
| Boron         | Long | Dot | Rounded |

You may also build your own theme without the need of modifying source code: 
- Macchina looks for custom themes in `XDG_DATA_HOME/macchina/themes` e.g. `~/.local/share/macchina/themes`
- Custom themes are JSON files
- Custom themes provide you with more control over Macchina's appearance than the configuration file itself
- Custom themes cannot have the same name as built-in themes, e.g. "Hydrogen"
- Certain keys override some options in Macchina's configuration file, e.g. `color`