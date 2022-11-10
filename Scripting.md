> ℹ️ Please talk to `valk#9904` through the [Discord](https://discord.gg/5frafxrwwd) whenever you want to work on something

> ℹ️ This project has been tested on Windows 10 and Linux. Mac users may have difficulties setting this up

<!--[![GitHub issues by-label](https://img.shields.io/github/issues/Valks-Games/sankari/coding?color=black)](https://github.com/Valks-Games/sankari/issues?q=is%3Aissue+is%3Aopen+label%3Acoding)-->

[Setup VS2022 to work with Godot C#](https://github.com/Valks-Games/sankari/wiki/VS2022-Setup)  

[General Tips](https://github.com/Valks-Games/sankari/wiki/General-Tips)  

[Taking a look at the multiplayer code](https://github.com/Valks-Games/sankari/wiki/Multiplayer-Scripting)  

> ℹ️ Please always use `Logger.Log()` over `GD.Print()` as the logger uses a thread safe approach removing the possibility of random game crashes. I noticed that `Logger.Log()` is not great for logging things every frame as it lags behind. So use `GD.Print()` for those scenarios but please remove the call(s) to these in your final PR changes.

> ℹ️ Please follow the [Projects Code Style](https://github.com/Valks-Games/sankari/wiki/Code-Style)