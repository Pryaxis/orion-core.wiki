Below are some example usages of Orion's API in plugins.

## Attaching state to players

Some plugins, such as TShock, need to keep track of state for players, such as the account that they are logged in to or the group that they are part of. The best method for doing this is using the `IAnnotatable` interface, which allows annotations to be stored and retrieved.

Suppose that there is an `IAccount` instance and an `IGroup` instance which needs to be attached to a player. The following is one way for this to be done:
```csharp
public static class PlayerExtensions {
    private const string AccountKey = "tshock.account";
    private const string GroupKey = "tshock.group";

    public static ref IAccount? Account(this IPlayer player) {
        return ref player.GetAnnotation<IAccount?>(AccountKey);
    }

    public static ref IGroup? Account(this IPlayer player) {
        return ref player.GetAnnotation<IGroup?>(GroupKey);
    }
}
```

Then, a plugin may use the following:
```csharp
var account = player.Account();
if (account is null) {
    // ...
}

// ...

var group = player.Group();
if (group is null) {
    // ...
}

// ...
```

## Preventing health hacks

Whenever a player sends their health information to the server, a `PlayerHealthEvent` is triggered. So to prevent players from hacking their health to invalid values, the following could be done in a plugin:

```csharp
Kernel.RegisterHandler(OnPlayerHealth, Log);

[EventHandler(EventPriority.Lowest, Name = "nocheat")]
private void OnPlayerHealth(PlayerHealthEvent evt) {
    if (evt.Hp > evt.MaxHp || evt.MaxHp > 500) {
        evt.Player.Disconnect("Health hacking");
    }
}
```

## Tile bans

When a player places a tile, a `BlockPlaceEvent` is triggered. So to prevent certain tiles from being placed (tile bans), the following could be done in a plugin:

```csharp
Kernel.RegisterHandler(OnPlayerHealth, Log);

[EventHandler(EventPriority.Highest, Name = "tileban")]
private void OnPlayerHealth(BlockPlaceEvent evt) {
    // If evt.Id is banned, cancel the event.
    if (...) {
        evt.Cancel();
    }
}
```