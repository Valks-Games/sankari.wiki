> ℹ️ Please talk to `valk#9904` through the [Discord](https://discord.gg/5frafxrwwd) whenever you want to work on something

> ℹ️ This project has been tested on Windows 10 and Linux. Mac users may have difficulties setting this up

<!--[![GitHub issues by-label](https://img.shields.io/github/issues/Valks-Games/sankari/coding?color=black)](https://github.com/Valks-Games/sankari/issues?q=is%3Aissue+is%3Aopen+label%3Acoding)-->

[Setup VS2022 to work with Godot C#](https://github.com/Valks-Games/sankari/wiki/VS2022-Setup)  

[General Tips](https://github.com/Valks-Games/sankari/wiki/General-Tips)  

> ⚠️ This game makes use of 3 threads (Godot, Server, Client). Do not directly access public variables or methods from these threads to other threads. If you want to communicate between threads please make use of the appropriate `ConcurrentQueue<T>` channels. Violating thread safety can lead to frequent random game crashes with usually no errors in console making these types of issues extremely hard to track down when they start acting up.

> ℹ️ Please always use `Logger.Log()` over `GD.Print()` as the logger uses a thread safe approach removing the possibility of random game crashes. I noticed that `Logger.Log()` is not great for logging things every frame as it lags behind. So use `GD.Print()` for those scenarios but please remove the call(s) to these in your final PR changes.

> ℹ️ Please follow the [Projects Code Style](https://github.com/Valks-Games/sankari/wiki/Code-Style)