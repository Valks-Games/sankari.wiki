## Welcome
Welcome to the scripting section of the wiki, if you have any questions or you are going to work on something please talk to `valk#9904` through the [Sankari Discord](https://discord.gg/5frafxrwwd). All I ask is that you follow the [Projects Code Style](https://github.com/Valks-Games/sankari/wiki/Code-Style).

If you are new to Git, I highly recommend you check out [GitHub Desktop App](https://desktop.github.com/), it makes everything so much easier.

## Some notes about the codebase
- `OtherPlayer.cs` will eventually be used for displaying the other clients on the screen
- `Entity.cs` is the "static" / "non-moving" version of `MovingEntity.cs` (currently `Entity.cs` is not being used anywhere)
- Each `MovingEntity` can have `Animation` and `Command` scripts, this is to help increase readability

## Some issues about the codebase
- Some of the things in `LevelUIManager.cs` feel like they should go in `Player.cs` but doing this will create a problem, the `Player` (and `Level`) are destroyed on reloading the level so nothing in these scripts will be persistent but `LevelUIManager` is persistent. Same idea with `PlayerManager.cs` and that is the reason this script was created as well.
- Some properties are stuffed in `GameManager.cs` to act as sort of a super static class so one can do `GameManager.Audio.PlaySFX("jump")` as an example. Although sometimes it is annoying to always type `GameManager` every time so some classes were moved to be their own static classes located in `Scripts/Static`. I have no idea what the best coding convention is here.
- `PlayerCommandWallJump.cs` script is super messy and needs to be cleaned up
- The `Entity.DieTween.Callback(nameof(Entity.OnDieTweenCompleted));` in `PlayerCommandDeath` needs to be changed to use `Callback.From(...)` so `OnDieTweenCompleted()` is defined in the same script / file

## [An Introduction to the Multiplayer scripts](https://github.com/Valks-Games/sankari/wiki/Multiplayer-Scripting)

Other Links of interest
- [Setup VS2022 to work with Godot C#](https://github.com/Valks-Games/sankari/wiki/VS2022-Setup)
- [Setup VSCode to work with Godot C#](https://github.com/Valks-Games/sankari/wiki/VSCode-Setup)