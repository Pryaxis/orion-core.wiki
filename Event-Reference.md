This is a reference for all of the events defined in Orion.

### Items

* [`ItemDefaultsEvent`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Items/ItemDefaultsEvent.cs): this event occurs when an item's defaults are set.
* [`ItemTickEvent`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Items/ItemTickEvent.cs): this event occurs when an item is updated each tick.

### Packets

* [`PacketReceiveEvent<TPacket>`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Packets/PacketReceiveEvent.cs): this event occurs when a packet is being received.
* [`PacketSendEvent<TPacket>`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Packets/PacketSendEvent.cs): this event occurs when a packet is being sent.

### Players

* [`PlayerJoinEvent`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Players/PlayerJoinEvent.cs): this event occurs when a player joins.
* [`PlayerUuidEvent`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Players/PlayerUuidEvent.cs): this event occurs when a player sends their UUID.
* [`PlayerChatEvent`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Players/PlayerChatEvent.cs): this event occurs when a player chats.
* [`PlayerPvpEvent`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Players/PlayerPvpEvent.cs): this event occurs when a player switches their PvP status.
* [`PlayerTeamEvent`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Players/PlayerTeamEvent.cs): this event occurs when a player switches their team.
* [`PlayerQuitEvent`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Players/PlayerQuitEvent.cs): this event occurs when a player quits.

### Server

* [`ServerArgsEvent`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Server/ServerArgsEvent.cs): this event occurs when a server's arguments are processed.
* [`ServerInitializeEvent`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Server/ServerInitializeEvent.cs): this event occurs when the server is initializing.
* [`ServerStartEvent`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Server/ServerStartEvent.cs): this event occurs when a server is started.
* [`ServerTickEvent`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Server/ServerTickEvent.cs): this event occurs when the server is updated each tick.
* [`ServerCommandEvent`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Events/Server/ServerCommandEvent.cs): this event occurs when the server executes a command (via the CLI).