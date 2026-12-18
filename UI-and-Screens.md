# UI, Screens & Networking

## Screens (`ScreenHandler` & `ScreenSettings`)

Build live-synced screens using `ScreenHandler` and `UiWidget` implementations:
- `LabelWidget` (`of(id, x, y, text)`, `colored(id, x, y, text, colorRgb)`)
- `ProgressBarWidget` (`verticalBar(...)`, `horizontalBar(...)`)
- `ButtonWidget` (`of(id, x, y, width, height, label, actionId)`)
- `PanelWidget`
- `ItemIconWidget`

```java
ResourceId screenId = ResourceId.of("mymod", "status_screen");

RegistryService.INSTANCE.registerScreen(screenId, new ScreenHandler() {
    @Override
    public void writeSyncData(WorldAccess world, BlockPos pos, DataTag out) {
        out.putInt("nodes", world.findConnectedBlocks(pos, id -> id.namespace().equals("mymod"), 256).size());
        out.putBoolean("day", world.isDay());
    }

    @Override
    public ScreenSettings buildScreen(WorldAccess world, BlockPos pos, DataTag data) {
        int nodes = data.getInt("nodes");
        return ScreenSettings.builder("screen.mymod.status")
                .size(176, 120)
                .syncIntervalTicks(5)
                .addWidget(ProgressBarWidget.verticalBar("bar", 12, 24, 16, 72, Math.min(1f, nodes / 64f), 0x33CC66, nodes + " nodes"))
                .addWidget(LabelWidget.of("count", 40, 30, "Connected: " + nodes))
                .addWidget(ButtonWidget.of("refresh", 40, 52, 60, 20, "Refresh", "refresh"))
                .build();
    }

    @Override
    public void onButtonClick(WorldAccess world, BlockPos pos, String actionId) {
        if ("refresh".equals(actionId)) {
            world.syncBlockEntity(pos);
        }
    }
});
```

## Custom Networking (`NetworkService`)

For custom client/server packets outside of screens, use `NetworkService.INSTANCE`:

```java
ResourceId packetId = ResourceId.of("mymod", "sync_action");
NetworkService.INSTANCE.registerPacket(packetId, (payload, isClientSide) -> {
    // Handle DataTag payload
});
```
