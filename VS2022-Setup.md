## Setup VS2022 to work with Godot C#
1. Make sure you have the latest installation of [VS2022 Community Edition](https://visualstudio.microsoft.com/vs/)
2. Set `Godot > Editor > Editor Settings > Mono > Editor > External Editor` to `Visual Studio`
3. To get debugging working with Godot, create a new folder next to `project.godot` called `Properties` and within that folder create a file called `launchSettings.json` with the following contents (use double back slashes for exe path, for example `"C:\\Users\\VALK-DESKTOP\\Downloads\\Godot_v4.0-beta2_mono_win64\\Godot_v4.0-beta2_mono_win64.exe"`)

```json
{
  "profiles": {
    "Profile 1": {
      "commandName": "Executable",
      "executablePath": "<REPLACE_WITH_PATH_TO_YOUR_GODOT_EXECUTABLE>",
      "commandLineArgs": "--path .",
      "workingDirectory": ".",
      "nativeDebugging": true
    }
  }
}
```

4. Place a debug point and press F5 in VS to start debugging

> ℹ️ VSCode can alterinatively be used but it [requires more setup](https://github.com/Valks-Games/sankari/wiki/VSCode-Setup) and debugging is very tedious