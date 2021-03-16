### Prebuilt binaries
Macchina offers prebuilt binaries for __GNU/Linux__, __macOS__ and __Windows__.
Download them from the [releases page](https://github.com/grtcdr/macchina/releases).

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
1. Clone:
```
git clone https://github.com/grtcdr/macchina
cd macchina
```

2. Build:

- To produce an optimized binary, run:
```
cargo build --release
```

- To produce an unoptimized binary, run:
```
cargo build
```

3. Run it!
```
cargo run
```