# UI & Screens

Use `ScreenHandler`, `ScreenSettings`, and `UiWidget` (`LabelWidget`, `ProgressBarWidget`, `ButtonWidget`, `PanelWidget`, `ItemIconWidget`) to build live synced screens without loader-specific GUI code.

```java
ResourceId monitorScreenId = ResourceId.of("mymod", "network_monitor_screen");

RegistryService.INSTANCE.registerScreen(monitorScreenId, new ScreenHandler() {
    @Override
    public void writeSyncData(WorldAccess world, BlockPos pos, DataTag out) {
        int nodes = world.findConnectedBlocks(pos, id -> id.namespace().equals("mymod"), 256).size();
        out.putInt("nodes", nodes);
    }

    @Override
    public ScreenSettings buildScreen(WorldAccess world, BlockPos pos, DataTag data) {
        int nodes = data.getInt("nodes");
        float ratio = Math.min(1f, nodes / 64f);

        return ScreenSettings.builder("screen.mymod.monitor")
                .size(176, 120)
                .addWidget(ProgressBarWidget.verticalBar("bar", 12, 24, 16, 72, ratio, 0x33CC66, nodes + " nodes"))
                .addWidget(LabelWidget.of("count", 40, 30, "Connected nodes: " + nodes))
                .build();
    }
});

RegistryService.INSTANCE.registerBlock(ResourceId.of("mymod", "monitor_block"), BlockSettings.builder()
        .soundGroup(BlockSoundGroup.METAL)
        .screen(monitorScreenId)
        .build());
```
