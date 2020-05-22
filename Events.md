**Events** in Orion act as the form of communication between Orion and its plugins. They provide essentially the same functionality that hooks provided in [TerrariaAPI-Server](https://github.com/Pryaxis/TerrariaAPI-Server). They allow, for example, plugins to register a handler which is run every time a player joins or leaves the server, and are crucial for plugins to do "useful" logic.

## Event Overview

Events can have multiple _event handlers_ attached to them, each with different priorities. When an event is raised in `OrionKernel`, all of the event handlers will be called in the following order:
1. `Lowest` (internal priority 0)
2. `Low` (internal priority 1)
3. `Normal` (internal priority 2)
4. `High` (internal priority 3)
5. `Highest` (internal priority 4)
6. `Monitor` (internal priority 1000000)

Event handlers with the `Monitor` priority should not modify the event, as this allows these event handlers to read authoritative data on what the event is.

Other priorities may also be used by casting integers to `EventPriority`, but this should be avoided if necessary.

### Canceling events

Some events implement the [`ICancelable`](https://github.com/Pryaxis/Orion/blob/v2/src/Orion/Events/ICancelable.cs) interface. These events can be canceled using the `Cancel` extension method. A cancellation reason should be given if possible, as this allows consumers to determine why the event was canceled.

## Defining an Event

An event can be defined as follows:
```csharp
[Event("test", LoggingLevel = LogEventLevel.Error)]
public class TestEvent : Event {
    // ...
}
```

The `Event` attribute specifies the event's name and logging level, which are used for logging purposes. It is not strictly required, but is useful for debugging.

## Defining Event Handlers

An event handler is defined as follows:
```csharp
[EventHandler(EventPriority.Monitor, Name = "test")]
private void TestEventHandler(TestEvent evt) {
    // ...
}
```

The `EventHandler` attribute specifies the event handler's priority and name, which is used for logging purposes. It is not strictly required, but is useful for specifying when the event handler should be run and for debugging.

The handler must be registered on an `OrionKernel` object as follows:
```csharp
Kernel.RegisterHandler(TestEventHandler, Log);
```

It must then be deregistered when the registering object (such as a service or plugin) is disposed, as follows:
```csharp
Kernel.UnregisterHandler(TestEventHandler, Log);
```

This process can be expedited for objects with a lot of event handlers using the `RegisterHandlers` and `UnregisterHandlers` methods.

## Raising an Event

An event can be raised like follows:
```csharp
Kernel.Raise(new TestEvent());
```
