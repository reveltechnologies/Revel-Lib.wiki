# Block Entities & Dynamic Rendering

Use `BlockEntityInstance`, `BlockEntityTypeSettings`, and `BlockEntityRenderer` to add ticking logic, persistent `DataTag` storage, client sync, sided capabilities, and animated moving model parts.

```java
public class TrackerBlockEntity implements BlockEntityInstance {
    private float angle;

    @Override
    public void tickClient(WorldAccess world, BlockPos pos) {
        angle = (world.getSunAngle() - 90f) * 0.5f;
    }

    public float angle() {
        return angle;
    }

    @Override
    public void save(DataTag tag) {
        tag.putFloat("angle", angle);
    }

    @Override
    public void load(DataTag tag) {
        angle = tag.getFloat("angle");
    }
}
```

Registering a slab-sized block with a dynamic moving part:

```java
ResourceId blockId = ResourceId.of("mymod", "tracker_block");
ResourceId beId = ResourceId.of("mymod", "tracker_entity");

RegistryService.INSTANCE.registerBlock(blockId, BlockSettings.builder()
        .shape(BlockShape.slabBottom())
        .blockEntity(beId)
        .build());

RegistryService.INSTANCE.registerBlockEntity(beId, BlockEntityTypeSettings.builder(TrackerBlockEntity::new)
        .addBlock(blockId)
        .tickServer(true)
        .tickClient(true)
        .renderer((entity, world, pos, partialTick, out) -> {
            float pitch = ((TrackerBlockEntity) entity).angle();
            PartTransform transform = PartTransform.builder()
                    .translate(0, 0.5, 0)
                    .pivot(0.5, 0.5, 0.5)
                    .rotate(pitch, 0, 0)
                    .build();
            out.add(RenderCommand.model(ResourceId.of("mymod", "block/tracker_head"), transform));
        })
        .build());
```
