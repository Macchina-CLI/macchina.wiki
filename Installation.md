Looking to build from source? [Follow me](https://github.com/Macchina-CLI/macchina/wiki/Installation#building-from-source).

### Runtime dependencies

You may choose to install the following **optional** dependencies:

**Linux**:

- wmctrl

**NetBSD**:

- wmctrl

---

### Pkgsrc

```
pkgin install macchina
```

### openSUSE Tumbleweed

```
zypper in macchina
```

### Homebrew

```
brew install macchina
```

### Termux

```
pkg install macchina
```

### Windows

```
scoop install macchina
```

### Nix

```bash
nix-env -iA <channel>.macchina
```

> `<channel>` can either be `nixpkgs` or `nixos`

### Guix

```bash
guix install macchina
```

### Arch Linux

```bash
pacman -S macchina
```

### Cargo

> This method is **discontinued until further notice**, see [this comment][comment] for more information, please use the other listed installation methods.

```
cargo install macchina
```

[comment]: https://github.com/Macchina-CLI/macchina/issues/332#issuecomment-2444334299

---

### Building from source

#### Build dependencies

The following are required dependencies if you're building from source or
installing through `cargo`:

- [libgit2](https://pkgs.org/download/libgit2)

Quicklinks:
- [Build for Android](https://github.com/Macchina-CLI/macchina/wiki/Installation#build-for-android)
- [Build for OpenWrt](https://github.com/Macchina-CLI/macchina/wiki/Installation#build-for-openwrt)
- [Build for everything else](https://github.com/Macchina-CLI/macchina/wiki/Installation#build-for-everything-else)

---

#### Build for Android

- Prerequisites
  - [Cross](https://github.com/rust-embedded/cross)
  - [Docker](https://docs.docker.com/get-docker/)

Make sure to replace the `--target` value with the corresponding toolchain for your Android device.

```bash
git clone --recurse-submodules https://github.com/macchina-cli/macchina
cd macchina
cross build --target aarch64-linux-android --release
```

You can push the executable to your Android device using [adb](https://developer.android.com/studio/command-line/adb) (Android Debug Bridge).

---

#### Build for OpenWrt

- Prerequisites
  - [Cross](https://github.com/rust-embedded/cross)
  - [Docker](https://docs.docker.com/get-docker/)

Make sure to replace the `--target` value with the corresponding toolchain for your OpenWrt device.

```bash
git clone --recurse-submodules https://github.com/macchina-cli/macchina
cd macchina
cross build --target mipsel-unknown-linux-musl --features=openwrt --release
scp target/mipsel-unknown-linux-musl/release/macchina root@192.168.1.1:~/
```

---

#### Build for everything else

1. Clone:
```
git clone --recurse-submodules https://github.com/grtcdr/macchina
cd macchina
```

2. Build:

For normal usage, we recommend building an optimized binary. If you plan to work on macchina, then go with unoptimized. The performance difference between the two is very noticeable, but so is the compilation time.

- To produce an optimized binary, run:
```bash
# macchina's binary will be placed in target/release/
cargo build --release
# the produced binary is quite huge, consider stripping it to reduce its size
strip target/release/macchina
# place the binary in your PATH, or run it through cargo.
cargo run --release
```

- To produce an unoptimized binary, run:
```bash
# macchina's binary will be placed in target/debug/
cargo build
# place the binary in your PATH, or run it through cargo.
cargo run
```