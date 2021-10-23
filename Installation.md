#### OpenWrt

- Prerequisites
  - [Cross](https://github.com/rust-embedded/cross)
  - [Docker](https://docs.docker.com/get-docker/)

You'll need to build from source, make sure to replace the `--target` value with the corresponding toolchain for your OpenWrt device.

```bash
git clone https://github.com/macchina-cli/macchina
cd macchina
cross build --target mipsel-unknown-linux-musl --features=openwrt --release
scp target/mipsel-unknown-linux-musl/release/macchina root@192.168.1.1:~/
```

#### Android

> **Option 1**

- Prerequisites
  - [Cross](https://github.com/rust-embedded/cross)
  - [Docker](https://docs.docker.com/get-docker/)

You'll need to build from source, make sure to replace the `--target` value with the corresponding toolchain for your Android device.

```bash
git clone https://github.com/macchina-cli/macchina
cd macchina
cross build --target aarch64-linux-android --release
```
You can either push using [adb](https://developer.android.com/studio/command-line/adb) (Android Debug Bridge).

> **Option 2**

If you have [Termux](https://termux.com/) installed on your Android device, you can install Macchina using the `apt` (or `pkg`) package manager:

```bash
apt install macchina
```

***

### Building from source:
1. Clone:
```
git clone https://github.com/grtcdr/macchina
cd macchina
```

2. Build:

For normal usage, we recommend building an optimized binary. If you plan to work on macchina, then go with unoptimized. The performance difference between the two is very noticeable, and so is the compilation time.

- To produce an optimized binary, run:
```bash
# macchina's binary will be placed in /target/release/
cargo build --release
# the produced binary is quite huge, consider stripping it to reduce its size
strip /target/release/macchina
# place the binary in your PATH, or run it through cargo.
cargo run --release
```

- To produce an unoptimized binary, run:
```bash
# macchina's binary will be placed in /target/debug/
cargo build
# place the binary in your PATH, or run it through cargo.
cargo run
```