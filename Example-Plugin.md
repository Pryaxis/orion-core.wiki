This is the code for a plugin which gives a starter kit to any player that sends the following text: `"/starterkit"`:

```csharp
[Service("example-plugin", Author = "kevzhao")]
public class ExamplePlugin : OrionPlugin {
    private readonly Lazy<IItemService> _itemService;

    public ExamplePlugin(
            OrionKernel kernel, Log log, Lazy<IItemService> itemService)
        : base(kernel, log) {
        _itemService = itemService;
    }

    public override void Initialize() {
        Kernel.RegisterHandlers(this, Log);
    }

    public override void Dispose() {
        Kernel.DeregisterHandlers(this, Log);
    }

    [EventHandler(Name = "example-plugin")]
    private void OnPlayerChat(PlayerChatEvent evt) {
        if (evt.Command != "Say" || evt.Text != "/starterkit") {
            return;
        }

        var player = evt.Player;
        var position = player.Position;
        _itemService.Value.SpawnItem(ItemId.SolarFlareHelmet, position);
        _itemService.Value.SpawnItem(ItemId.SolarFlareBreastplate, position);
        _itemService.Value.SpawnItem(ItemId.SolarFlareLeggings, position);
        _itemService.Value.SpawnItem(ItemId.Zenith, position);
        _itemService.Value.SpawnItem(ItemId.LifeCrystal, position, 15);
        _itemService.Value.SpawnItem(ItemId.LifeFruit, position, 20);
        player.SendMessage(
            "You have received your starter kit!", new Color3(255, 255, 0));

        evt.Cancel("handled by example-plugin");
    }
}
```

This plugin may have the following integration test, using mocks:
```csharp
public class ExamplePluginTests {
    public void OnPlayerChat() {
        using var kernel = new OrionKernel(Logger.None);
        var mockPlayer = new Mock<IPlayer>();
        mockPlayer.SetupGet(p => p.Position).Returns(new Vector2f(123f, 456f));
        var mockItemService = new Mock<IItemService>();

        using var plugin = new ExamplePlugin(
            kernel, Logger.None,
            new Lazy<IItemService>(() => mockItemService.Object));
        var packet = new ModulePacket<ChatModule>();
        packet.Module.ClientCommand = "Say";
        packet.Module.ClientText = "/starterkit";
        Kernel.Raise(
            new PlayerChatEvent(mockPlayer.Object, ref packet), Logger.None);

        mockItemService.Verify(
            s => s.SpawnItem(
                ItemId.SolarFlareHelmet, new Vector2f(123f, 456f), 1,
                ItemPrefix.None));
        mockItemService.Verify(
            s => s.SpawnItem(
                ItemId.SolarFlareBreastplate, new Vector2f(123f, 456f), 1,
                ItemPrefix.None));
        mockItemService.Verify(
            s => s.SpawnItem(
                ItemId.SolarFlareLeggings, new Vector2f(123f, 456f), 1,
                ItemPrefix.None));
        mockItemService.Verify(
            s => s.SpawnItem(
                ItemId.Zenith, new Vector2f(123f, 456f), 1, ItemPrefix.None));
        mockItemService.Verify(
            s => s.SpawnItem(
                ItemId.LifeCrystal, new Vector2f(123f, 456f), 15, ItemPrefix.None));
        mockItemService.Verify(
            s => s.SpawnItem(
                ItemId.LifeFruit, new Vector2f(123f, 456f), 20, ItemPrefix.None));
        mockPlayer.Verify(p => p.SendPacket(ref It.Ref<ServerChatPacket>.IsAny));
    }
}
```