## Differences

|                 |            Unity                                            |   Godot       |
| ----------------|------------------------------------------------------------ | ------------- |
| License         | Proprietary, closed, free license with revenue caps and usage restrictions  | MIT license, free and fully open source without any restriction  |
| Scripting        | <ul><li>`[SerializeField]`</li><li>`GetComponent<T>`</li><li>`Start()` `Update()` `FixedUpdate()`</li></ul> | <ul><li>`[Export]`</li><li>`GetNode<T>`</li><li>`_Ready()` `_Process()` `_PhysicsProcess()`</li></ul> |
| Prefabs          | Convert to a prefab. | Everything in Godot is a Node. Players, prefabs, scripts and scenes are nodes. |
| C#               | Stuck on C# 9.0 - VS2019 | Support for latest C# 11.0 - VS2022 |
| Notable Features | Shader graph looks and feels really nice | <ul><li>Extremely lightweight</li><li>Creation of UI is far superior than Unity's UI</li></ul> |
| Missing Features | <ul><li>Unity reloads itself whenever a script is saved, this is undesired</li> <li>The editor game preview has consistent annoying FPS drops for some reason although once the game is exported it feels butter smooth</li></ul> | <ul><li>Inverse Kinematics are broken</li><li>PathFollow2D has no support for `sync_physics`</li><li>The documentation for compute shaders is something to be desired</li><li>Countless project halting issues when it comes to making 3D FPS games</li></ul> |
