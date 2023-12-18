## Unix

### Release
```
git clone git@github.com:jackdelahunt/Liam.git
cd Liam/liamc
mkdir build-release && cd build-release
-DCMAKE_BUILD_TYPE=Release
make
```
You will then have a final `liamc` binary in the `build-release` directory.

### Debug
```
git clone git@github.com:jackdelahunt/Liam.git
cd Liam/liamc
mkdir build-debug && cd build-debug
cmake .. -DCMAKE_BUILD_TYPE=Debug
make
```
You will then have a final `liamc` binary in the `build-debug` directory.