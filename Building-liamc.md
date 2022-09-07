## Unix

### Release
```
git clone git@github.com:jackdelahunt/Liam.git
cd Liam/liamc
mkdir build-release && cd build-release
cmake .. -DPATH_TO_LLVM=`llvm-config --prefix` -DLLVM_LIBS="`llvm-config --libs`" -DCMAKE_BUILD_TYPE=Release
make
```
You will then have a final `liamc` binary in the `build-release` directory.

### Debug
```
git clone git@github.com:jackdelahunt/Liam.git
cd Liam/liamc
mkdir build-debug && cd build-debug
cmake .. -DPATH_TO_LLVM=`llvm-config --prefix` -DLLVM_LIBS="`llvm-config --libs`" -DCMAKE_BUILD_TYPE=Debug
make
```
You will then have a final `liamc` binary in the `build-debug` directory.