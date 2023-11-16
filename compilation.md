

# Compilation

## `Static binary for docker`
### Install prerequisites
```
rustup update
sudo apt-get install pkg-config musl-tools libssl-dev
rustup target add x86_64-unknown-linux-musl
```
### Build statically linked binary
```
cargo build --target x86_64-unknown-linux-musl --release
```


## `Cross compile for windows on linux`
If you want to compile this project on linux for windows, you need to do the following steps.

#### Install mingw packages for your distribution
For ubuntu type:
```shell
sudo apt-get install gcc-mingw-w64
```
#### Install mingw support for rust
```shell
rustup target add x86_64-pc-windows-gnu
rustup toolchain install stable-x86_64-pc-windows-gnu
```

Compile it with:
```sh
cargo build --release --target x86_64-pc-windows-gnu
```


## `Cross compile for Raspberry Pi 2/3/4 on linux`

### `cross`compile

Ease way to compile is a docker toolchain `cross`

```sh
rust install cross
env  RUSTFLAGS="--remap-path-prefix $HOME=~" cross build --release --target armv7-unknown-linux-musleabihf
```


### Manual compile

Instructions from [chacin.dev/blog](https://chacin.dev/blog/cross-compiling-rust-for-the-raspberry-pi/)  

Install target  
```shell
rustup target add armv7-unknown-linux-gnueabihf
```
Download [toolchain](https://developer.arm.com/downloads/-/gnu-a) `gcc-arm-xx.x-xx.xx-x86_64-arm-none-linux-gnueabihf.tar.xz`
unpack the archive and let's assume the path is `<PATH_TO_TOOLCHAIN>`  

Crosscompile with
```shell
env RUSTFLAGS="--remap-path-prefix $HOME=~" cargo build --release --target armv7-unknown-linux-gnueabihf --config target.armv7-unknown-linux-gnueabihf.linker=\"<PATH_TO_TOOLCHAIN>/bin/arm-none-linux-gnueabihf-gcc\"
```

> <PATH_TO_TOOLCHAIN>  should be replaced with the real path



