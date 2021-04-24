### Prebuilt binaries
Macchina offers [prebuilt binaries](https://github.com/grtcdr/macchina/releases) for __GNU/Linux__, __macOS__ and __Windows__.
### Macchina can be installed from:

- AUR
  ```
  git clone https://aur.archlinux.org/macchina.git
  cd macchina
  makepkg -si
  ```

- NetBSD
  ```
  pkgin install macchina
  ```

- 📦 crates.io
  ```
  cargo install macchina
  ```

- 🍻 Homebrew
  ```bash
  brew install Macchina-CLI/homebrew-tap/macchina
  ```
- OpenWrt

  For openwrt you need to build from source.
  You need to install [cross](https://github.com/rust-embedded/cross) and docker first.  
  Use the corresponding toolchain for your openwrt hardware.
  ```bash
  git clone https://github.com/macchina-cli/macchina
  cd macchina
  cross build --target mipsel-unknown-linux-musl --features=openwrt --release
  scp target/mipsel-unknown-linux-musl/release/macchina root@192.168.1.1:~/
  ```
- Android

  For android you need to build from source.
  You need to install [cross](https://github.com/rust-embedded/cross) and docker first.  
  Use the corresponding toolchain for your android hardware.
  ```bash
  git clone https://github.com/macchina-cli/macchina
  cd macchina
  cross build --target aarch64-linux-android --release
  ```
  Then you can either push using adb or run it in [termux](https://termux.com/).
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