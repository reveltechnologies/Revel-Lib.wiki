# Custom Blocks

Use `BlockSettings.builder()` and `RegistryService.INSTANCE.registerBlock(id, settings)` to register blocks with custom hitboxes, models, render layers, sounds, particles, mining rules, state properties, and lifecycle hooks.

## Hitboxes (`BlockShape` & `VoxelBox`)

`BlockShape.box(minX, minY, minZ, maxX, maxY, maxZ)` uses Minecraft's `0..16` pixel coordinates:

```java
BlockShape customShape = BlockShape.union(
        BlockShape.box(0, 0, 0, 16, 4, 16),   // Base
        BlockShape.box(4, 4, 4, 12, 14, 12)   // Pillar
);
```

Built-in presets: `BlockShape.fullCube()`, `BlockShape.slabBottom()`, `BlockShape.slabTop()`, `BlockShape.empty()`.
You can set `shape(outline)` and optionally override `collisionShape(...)` and `interactionShape(...)`, or use `shapeProvider(state -> ...)` for dynamic state-dependent hitboxes.

## Models & Render Layers

`BlockModelSpec`:
- `BlockModelSpec.cubeAll(texture)`
- `BlockModelSpec.cubeColumn(side, end)`
- `BlockModelSpec.cubeBottomTop(side, bottom, top)`
- `BlockModelSpec.cross(texture)`
- `BlockModelSpec.surfaceWire()` (auto-generates redstone-style multipart blockstate with zero JSONs)
- `BlockModelSpec.blockbench(BlockbenchModelSpec)` (single-folder Blockbench `.json` + `.png` with group splitting, auto blockstate, and auto item model)
- `BlockModelSpec.custom(modelId)` or `BlockModelSpec.custom(modelId, texturesMap)`

`BlockRenderLayer`: `SOLID`, `CUTOUT`, `CUTOUT_MIPPED`, `TRANSLUCENT`.

## Sound Groups (`BlockSoundGroup`)

Built-in presets: `STONE`, `WOOD`, `METAL`, `GLASS`, `GRASS`, `GRAVEL`, `SAND`, `WOOL`, `SNOW`, `SLIME`, `HONEY`, `COPPER`, `DEEPSLATE`, `AMETHYST`, `BAMBOO`, `NETHERRACK`, `SOUL_SAND`, `ANVIL`, `LADDER`, `SCAFFOLDING`.

Or define a custom sound group:

```java
BlockSoundGroup customSounds = BlockSoundGroup.custom(
        1.0f, 1.0f,
        ResourceId.of("mymod", "block.custom.break"),
        ResourceId.of("mymod", "block.custom.step"),
        ResourceId.of("mymod", "block.custom.place"),
        ResourceId.of("mymod", "block.custom.hit"),
        ResourceId.of("mymod", "block.custom.fall")
);
```

## Full `BlockSettings.Builder` Options

- **Strength & Mining**: `strength(destroyTime, explosionResistance)`, `instabreak()`, `indestructible()`, `requiresCorrectToolForDrops()`, `miningTool(MiningTool)`, `miningTier(MiningTier)`.
- **Physics & World**: `lightLevel(0..15)`, `lightLevelProvider(ToIntFunction<BlockStateSnapshot>)`, `friction(float)`, `speedFactor(float)`, `jumpFactor(float)`, `noOcclusion()`, `noCollision()`, `replaceable()`, `ignitedByLava()`, `randomTicks()`, `dynamicShape()`, `mapColorRgb(int)`, `pushReaction(PushReaction)`.
- **Visuals & Audio**: `shape(BlockShape)`, `collisionShape(...)`, `interactionShape(...)`, `shapeProvider(BlockShapeProvider)`, `model(BlockModelSpec)`, `renderLayer(BlockRenderLayer)`, `tintProvider(ToIntFunction<BlockStateSnapshot> | BlockTintProvider)`, `soundGroup(BlockSoundGroup)`, `breakParticleTexture(ResourceId)`, `addAmbientParticle(ParticleSpawnSpec)`.
- **State, Entities, UI & Items**: `addStateProperty(BlockStateProperty<?>)`, `blockEntity(ResourceId)`, `screen(ResourceId)`, `connection(BlockConnectionSpec)`, `redstoneConnectSides(BiPredicate<BlockStateSnapshot, Direction>)`, `loot(BlockLootSpec)` / `dropsSelf()` / `dropsItem(ResourceId)` / `dropsNothing()`, `registerBlockItem(boolean)`, `placedByItem(ResourceId)`, `blockItemSettings(ItemSettings)`, `creativeTab(ResourceId)`, `behavior(BlockBehavior)`.
