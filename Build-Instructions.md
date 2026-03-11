## Normal Build
Usual build using cmake, working directory should be root of this repo.
```bash
mkdir build
cd build
cmake .. 
cmake --build .
```
### Dependencies
#### Linux
Needed for dynamically updating the JUCE 
`sudo apt install pkg-config`
Executables will be at `build/Plugin/Looper/Looper_artefacts/`.

## Debugging
To use debugging the following command needs to be used instead.
```bash
cmake -DCMAKE_BUILD_TYPE=Debug .. 
```

### VSCode
Then, using [this](https://github.com/lnrd96/looper/commit/cd47b8ddef292d09e4f9e50cb7b23786a9bf7469) debug configuration for VSCode works for me. The Standalone App will be launched.

### Example Steps to Debug
0. `cd build`
1.`cmake -DCMAKE_BUILD_TYPE=Debug ..` and `cmake --build .`
2. Let the CMake extension configure the project. Simply by clicking the configure button.
3. Use the mentioned `launch.json` file.
4. Thats it

Note that the CMake's extension's default generator is Ninja while the default generator when launching cmake from the commandline may be different. This will lead to errors when using both options to build. That's why either one must be set to the other one. For example when building with commandline add the following flag to ensure compatibility with the Cmake VSCode extension:
```bash
cmake -DCMAKE_BUILD_TYPE=Debug -G "Ninja" ..
```
The other way would be to tell the VSCode extension to use the generator the commandline uses, for example by editing the `vscode/settings.json` file:
```json
{
    "cmake.generator": "Unix Makefiles"
}
```

