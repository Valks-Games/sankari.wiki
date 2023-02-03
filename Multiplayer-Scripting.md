**This page is a work in progress**

## [Sending a Packet from the Client to the Server](https://github.com/Valks-Games/sankari/wiki/Sending-a-Packet-from-the-Client-to-the-Server)

## [Sending a Packet from the Server to the Client](https://github.com/Valks-Games/sankari/wiki/Sending-a-Packet-from-the-Server-to-the-Client)

## `AutoHostJoin` Property
Set the linker settings to the following for debugging multiplayer.

![image](https://user-images.githubusercontent.com/6277739/200938790-5e1e331a-062e-476f-9bfb-59d48521a278.png)

![image](https://user-images.githubusercontent.com/6277739/200938839-036d4af2-eec2-4abc-8f35-94a156bc1ba2.png)

The `Auto Host Join` option makes it so if the game is launched through the editor a server will be setup on local port and host client will auto connect to this server. If the game is launched through an exported release, a client will auto attempt to join this local host server. The game window titles are updated to make this more clear. If you do not check `Auto Host Join`, you will have to go to the map screen and press `Esc` to open up the "UI Map Menu" which gives you all the buttons needed to host or join a server.

## Thread Safety

This game makes use of 3 threads (Godot, Server, Client). Do not directly access public variables or methods from these threads to other threads. If you want to communicate between threads please make use of the appropriate `ConcurrentQueue<T>` channels. Violating thread safety can lead to frequent random game crashes with usually no errors in console making these types of issues extremely hard to track down when they start acting up.

*This issue will stay up until either the wiki is updated with this information or the multiplayer code becomes insanely easy to use it does not even need a guide*

## Ignoring Opcode Log Messages
Specific opcode messages can be ignored if you don't want to be spammed when debugging a specific part of the netcode.

In the future a checkbox option will be added to completely turn opcode logging off.

![image](https://user-images.githubusercontent.com/6277739/200947488-cebc2ecd-abe6-4117-96e5-44fb66ed1871.png)