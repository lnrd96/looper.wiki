# Debugging from within VSCode with lldb debugger
0. VSCode Extension *CodeLLDB* by Vadim Chugunov
1. Configure `settings.json` with `CMAKE_BUILD_TYPE=Debug`
2. Symlink the built `.vst3` into `/Library/Audio/Plug-Ins/VST3` so Studio One loads the latest debug build.  
`sudo ln -sfn /path/to/your/build/Looper.vst3 /Library/Audio/Plug-Ins/VST3/Looper.vst3`
3. Create a VSCode launch configuration that starts Studio One and attach the LLDB debugger so breakpoints hit when the plugin is loaded.
settings.json:  
```
    "cmake.configureArgs": [
        "-DCMAKE_BUILD_TYPE=Debug"
    ],
```
launch.json
```
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Studio One Debug",
      "type": "lldb",
      "request": "launch",
      "program": "/Applications/Studio One 7.app/Contents/MacOS/Studio One",
      "args": [],
      "cwd": "${workspaceFolder}",
      "stopOnEntry": false,
      "sourceLanguages": ["cpp"],
      "env": {
        "JUCE_ENABLE_PLUGIN_DEBUGGING": "1"
      }
    }
  ]
}
```

