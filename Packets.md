**Packets** in Orion are the main form of communication between the server and its clients. They are a representation of the packets described in the [multiplayer packet structure](https://tshock.readme.io/docs/multiplayer-packet-structure) document, and most packets are fairly cheap to read and write.

## Packet Overview

All packets are structs which implement the `IPacket` interface:
```csharp
public interface IPacket {
    PacketId Id { get; }

    void Read(ReadOnlySpan<byte> span, PacketContext context);
    void Write(ref Span<byte> span, PacketContext context);
}
```

Because packets are structs and the interface involves spans of bytes, reading and writing packets is extremely efficient, much more than a corresponding `BinaryReader` or `BinaryWriter` implementation. This is because the `Unsafe` methods are used to directly interpret portions of memory as packets.

## Defining and Implementing a Packet

A packet can be defined and implemented as follows:
```csharp
public struct TestPacket : IPacket {
    PacketId IPacket.Id => ...;

    public void Read(ReadOnlySpan<byte> span, PacketContext context) {
        // ...
    }

    public void Write(ref Span<byte> span, PacketContext context) {
        // ...
        span = ...;
    }
}
```

The `Id` property is usually implemented explicitly, as the type of the packet already provides enough information about the packet ID. Of note is that the `Write` method must advance the span by the number of bytes written.

Once a packet structure has been defined (along with a corresponding `PacketId`), the mappings in `PacketIdExtensions` must be modified in a suitable manner.

### Packet Events

If a custom event should be triggered based on a packet, then `OrionPlayerService` should be modified so that the correct event is raised.