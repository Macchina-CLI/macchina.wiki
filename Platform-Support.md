# Platform Support <a name="platform-support"></a>
This table contains all the operating systems/platforms that _Macchina_ works on:

|  Platform     |      Support       |
| :-:           |        :-:         |
| GNU/Linux     |        ✅           |
| NetBSD        |        ✅          |
| macOS         |        ✅          |
| Windows       |        80%         |
| OpenWrt       |    ✅              |

# Package Manager Support <a name="pkgman-support"></a>
_Macchina_ can display how many packages you have installed on your system, and it does this through one of the two following methods:
- The _more efficient_ method is to gather installed packages from your package manager's installation directory.

 The above method depends on whether the package manager utilizes such directories.

- The _less efficient_ method is by directly querying the package manager, and this is less efficient because it requires calling specific commands.

|  Package Manager     | Example Platform |      Support       |
| :-:           | :-:  |      :-:         |
| homebrew      | macOS   |    ✅          |
| pacman        | Arch Linux   |    ✅          |
| portage <sup>[[!]](https://github.com/grtcdr/macchina/wiki/Dependencies)</sup> | Gentoo  |     ✅          |
| dpkg          |  Ubuntu  |     ✅          |
| xbps          |  Void Linux  |    ✅          |
| pkgsrc        |   NetBSD  |   ✅          |
| apk           |   Alpine Linux |     ✅          |
| eopkg         |   Solus |     ✅          |
| rpm           |   Fedora |     ✅      |
| flatpak        |   Distro-agnostic | ✅ |
| snap          |   Distro-agnostic | ✅ |