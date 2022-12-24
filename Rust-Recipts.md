# tikv-jemalloc-sys on Windows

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
