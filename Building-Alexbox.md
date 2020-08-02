## Dependencies

#### Required:
- Rust - Language / compiler tools.
- cargo-strip - Makes binaries smaller.

#### Optional (Cross-compiling tools for Pi):
- cross - For compiling to different architectures.
- docker - Used by cross.

### Getting the Dependencies

1. [Download Rust](https://www.rust-lang.org/tools/install)

2. Then run
```
cargo install cargo-strip
```
3. If you want the cross-compiling tools then download Docker and run
```
cargo install cross
```

## Building
First, download the repo:
```
git clone https://github.com/Booglejr/alexbox
```

### Build for your PC:
1. If you installed all the dependencies skip to 5.
2. Open up Makefile.
3. Navigate to the `package` target.
4.  Replace any instance of `cross` with `cargo`.
5. Now run the following command:
```
make package
```
All the stuff you need to deploy will be in `build/`.

### Build for the Raspberry Pi:
**Note**: You need all the dependencies for this.
1. Run the following command:
```
make package-pi
```
All the stuff you need to deploy will be in `build-pi/`.

## Reducing Binary Size
Many steps have already been taken to reduce binary size. However if you know what you're doing you can undo some of the provisions such as the bundled libsqlite3 library to reduce the binary size further.

### Removing `libsqlite3`
Alexbox depends on `libsqlite3` and it usually bundles it with the binary because frequently it is not present on target systems where one may or may not have admin privileges. If you can install the libsqlite3 library on build system and on the target host you may remove the `libsqlite3` dependency from the `Cargo.toml` and rebuild.

### Stripping the Binary
If your target host is a Mac or Linux system you can run `strip` on the binary to remove unnecessary debugging symbols. This can be done on the Raspberry Pi `alexbox` executable to remove about 1 Mb of size.