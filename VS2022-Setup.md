## Setup VS2022 to work with Godot C#
1. Make sure you have the latest installation of [VS2022 Community Edition](https://visualstudio.microsoft.com/vs/)
2. Set `Godot > Editor > Editor Settings > Mono > Editor > External Editor` to `Visual Studio`
3. To get debugging working with Godot, go to `VS2022 > Debug > Sankari Debug Options > Create a new profile > Executable` then set the `Executable` path to Godot executable and set the `Working Directory` path to the projects root directory
4. Place a debug point and press F5 in VS to start debugging

> ℹ️ VSCode can alterinatively be used but it [requires more setup](https://github.com/Valks-Games/sankari/wiki/VSCode-Setup) and debugging is very tedious