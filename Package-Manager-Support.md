_Macchina_ can display how many packages you have installed on your system, and it does this through one of the two following methods:
- The _more efficient_ method is to gather installed packages from your package manager's installation directory, or database files.

 The above method depends on whether the package manager utilizes such directories or database files.

- The _less efficient_ method is by directly querying the package manager, we always try to avoid this because it requires calling specific commands, that usually take longer than they should.

|  Package Manager | Example Platform  | Support |
| :-:              | :-:               | :-:  |
| Homebrew         | macOS             | ✓ |
| Pacman           | Arch Linux        | ✓ |
| Portage <sup>[more](https://github.com/grtcdr/macchina/wiki/Dependencies)</sup> | Gentoo  | ✓ |
| Dpkg             |  Ubuntu, Termux   | ✓ |
| Xbps             |  Void Linux       | ✓ |
| Pkgsrc           |   NetBSD          | ✓ |
| Apk              |   Alpine Linux    | ✓ |
| Eopkg            |   Solus           | ✓ |
| Rpm              |   Fedora          | ✓ |
| Flatpak           |   Any             | ✓ |
| Snap             |   Any             | ✓ |
| Opkg             |   OpenWrt         | ✓ |
| PM               |   Android         | ✓ |