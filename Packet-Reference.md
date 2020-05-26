This is a reference for all of the packets defined in Orion.

* [`1: ClientConnectPacket`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Packets/Client/ClientConnectPacket.cs): a packet sent from the client to the server to connect.
* [`2: ClientDisconnectPacket`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Packets/Client/ClientDisconnectPacket.cs): a packet sent from the server to the client to disconnect the client.
* [`6: PlayerJoinPacket`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Packets/Players/PlayerJoinPacket.cs): a packet sent from the client to the server to join.
* [`30: PlayerPvpPacket`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Packets/Players/PlayerPvpPacket.cs): a packet sent to set a player's PvP status.
* [`45: PlayerTeamPacket`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Packets/Players/PlayerTeamPacket.cs): a packet sent to set a player's team.
* [`68: ClientUuidPacket`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Packets/Client/ClientUuidPacket.cs): a packet sent from the client to the server to inform it of its UUID.
* [`82: ModulePacket<TModule>`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Packets/Modules/ModulePacket.cs): a packet sent in the form of a module.
* [`107: ServerChatPacket`](https://github.com/Pryaxis/Orion/blob/v1.4/src/Orion/Packets/Server/ServerChatPacket.cs): a packet sent from the server to the client to show chat.