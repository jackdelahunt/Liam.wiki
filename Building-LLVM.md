## Posix

[Adapted from.](https://github.com/ziglang/zig/wiki/How-to-build-LLVM,-libclang,-and-liblld-from-source#posix)

This guide will get you both a Debug build of LLVM, and/or a Release build of LLVM.
It intentionally does not require privileged access, using a prefix inside your home
directory instead of a global installation.

### Release

This is the generally recommended approach.

```
cd ~/Downloads
git clone --depth 1 --branch release/14.x https://github.com/llvm/llvm-project llvm-project-14
cd llvm-project-14
git checkout release/14.x

cd llvm
mkdir build-release
cd build-release
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/local/llvm14-release -DCMAKE_PREFIX_PATH=$HOME/local/llvm14-release -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_LIBXML2=OFF -DLLVM_ENABLE_TERMINFO=OFF -G Ninja -DLLVM_PARALLEL_LINK_JOBS=1
ninja install
cd ../..
```

### Debug

This is occasionally needed when debugging Zig's LLVM backend.

```
# Skip this step if you already did it for Release above.
cd ~/Downloads
git clone --depth 1 --branch release/14.x https://github.com/llvm/llvm-project llvm-project-14
cd llvm-project-14
git checkout release/14.x

cd llvm
mkdir build-debug
cd build-debug
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/local/llvm14-debug -DCMAKE_PREFIX_PATH=$HOME/local/llvm14-debug -DCMAKE_BUILD_TYPE=Debug -DLLVM_ENABLE_LIBXML2=OFF -DLLVM_ENABLE_TERMINFO=OFF -G Ninja -DLLVM_PARALLEL_LINK_JOBS=1
ninja install
cd ../..
```