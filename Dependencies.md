# Dependencies
These dependencies are not required for _Macchina_ to run successfully, but they are required to print __certain__ elements. \
By choosing not to install them, the elements that require these packages, will not be printed to the terminal.
## Linux
- `wmctrl`
- __Gentoo Only:__ `portage-utils`

## NetBSD
- `wmctrl`
- `ripgrep`

---

# Why?
- `wmctrl` is required to print your window manager on __Linux__
- `ripgrep` is required to print battery information on __NetBSD__
- `portage-utils` is required to print package count on __Gentoo__