# Pin rustc version/targets for the cargo project

**Problem**

The rust projects requires nightly toolchain, or specific rustc version.

**Solution**

You can pin rustc version, components and targets by using rust-toolchain.toml file

```toml
[toolchain]
channel = "nightly-2020-07-10"
components = [ "rustfmt", "rustc-dev" ]
targets = [ "wasm32-unknown-unknown", "thumbv2-none-eabi" ]
profile = "minimal"
```

https://rust-lang.github.io/rustup/overrides.html#the-toolchain-file

Another way to do it is to use `rustup override set nightly-2020-07-10`

https://rust-lang.github.io/rustup/overrides.html#directory-overrides

# Compile tikv-jemalloc-sys on Windows

**Problem**

The rust project uses crate requiring `tikv-jemalloc-sys` which is not compiling on windows well.

**Solution**

You need build jemalloc via [VcPkg](https://github.com/microsoft/vcpkg)

I use P:/vcpg as a vcpkg home
```console
cd P:/vcpkg
./vcpkg install jemalloc
$env:JEMALLOC_OVERRIDE=P:\vcpkg\installed\x64-windows\bin\jemalloc.dll
```

then you can build your rust project,
