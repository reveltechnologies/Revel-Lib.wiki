# Custom Blocks

Use `BlockSettings.builder()` to configure hitboxes, models/textures, render layers, sounds, particles, mining requirements, and behavior hooks.

```java
BlockShape pedestalShape = BlockShape.union(
        BlockShape.box(2, 0, 2, 14, 4, 14),
        BlockShape.box(5, 4, 5, 11, 12, 11)
);

BlockSettings settings = BlockSettings.builder()
        .strength(2.5f, 6.0f)
        .requiresCorrectToolForDrops()
        .miningTool(MiningTool.PICKAXE)
        .miningTier(MiningTier.IRON)
        .lightLevel(7)
        .soundGroup(BlockSoundGroup.STONE)
        .renderLayer(BlockRenderLayer.CUTOUT)
        .shape(pedestalShape)
        .model(BlockModelSpec.custom(ResourceId.of("mymod", "block/pedestal")))
        .addAmbientParticle(ParticleSpawnSpec.ambient(ResourceId.minecraft("flame"), 0.25f, 0.5, 0.9, 0.5))
        .behavior(new BlockBehavior() {
            @Override
            public InteractionResult onUse(BlockUseContext ctx) {
                return InteractionResult.SUCCESS;
            }
        })
        .build();

RegistryService.INSTANCE.registerBlock(ResourceId.of("mymod", "pedestal"), settings);
```
