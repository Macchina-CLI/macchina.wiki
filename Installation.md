### Platform Support
- Linux
- NetBSD
- macOS

***

### Macchina can be installed from:

- [AUR](https://aur.archlinux.org/packages/macchina/)
  ```
  git clone https://aur.archlinux.org/macchina.git
  cd macchina
  makepkg -si
  ```

- [NetBSD](https://pkgsrc.se/sysutils/macchina)
  ```
  pkgin install macchina
  ```

- [crates.io](https://crates.io/crates/macchina)
  ```
  cargo install macchina
  ```

***

### Building from source:
Clone and build:
```
git clone https://github.com/grtcdr/macchina
cd macchina
```

To produce an optimized binary, run:
```
cargo build --release
```

To produce an unoptimized binary, run:
```
cargo build
```

Run the newly built (optimized) binary: 
```
cargo run
```