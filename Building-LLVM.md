# Windows
## Requirements
- Python 3.0+
- Visual Studio 2019+
- Cmake

Run a “Developer Command Prompt for VS 2019” as administrator. To run the next commands (once done can close).
```
regsvr32 "%VSINSTALLDIR%\DIA SDK\bin\msdia140.dll"
regsvr32 "%VSINSTALLDIR%\DIA SDK\bin\amd64\msdia140.dll"
```

Clone the llvm-project to wherever you want and go into the llvm direcotry.
```bash
git clone https://github.com/llvm/llvm-project.git
cd llvm-project/llvm
```

Generate VS project files to build with
```bash
cmake -S . -B build -DLLVM_ENABLE_PROJECTS="clang;lld" -DLLVM_TARGETS_TO_BUILD=X86 -Thost=x64
```
Open the VS solution in the build directory created in the llvm directory, right click and build the check-all project in the solution explorer.


