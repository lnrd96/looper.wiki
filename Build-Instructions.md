## Normal Build
Usual build using cmake, working directory should be root of this repo.
```cmake
mkdir build
cd build
cmake .. 
cmake --build .
```
Executables will be at `build/Plugin/Looper/Looper_artefacts/`.

## Debugging
To use debugging the following command needs to be used instead.
```cmake
cmake -DCMAKE_BUILD_TYPE=Debug .. 
```
Then, using [this](https://github.com/lnrd96/looper/commit/cd47b8ddef292d09e4f9e50cb7b23786a9bf7469) debug configuration for VSCode works for me. The Standalone App will be launched.
