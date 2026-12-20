[← Back to Wiki Home](Home)

# Custom Blocks

Define and register cross-platform blocks using `BlockSettings.builder()` and `RegistryService.INSTANCE.registerBlock(id, settings)`. Revel Lib covers shapes, models, render layers, sound groups, mining rules, state properties, redstone/comparator outputs, loot, tags, connections, and lifecycle behavior hooks without loader-specific boilerplate.

## On This Page

- [Quick Start](#quick-start)
- [BlockSettings Reference](#blocksettings-reference)
  - [Strength, Mining & World Physics](#strength-mining--world-physics)
  - [Visuals, Audio & Particles](#visuals-audio--particles)
  - [State, Redstone, Loot, Tags & Integration](#state-redstone-loot-tags--integration)
  - [Automatic Defaults in build()](#automatic-defaults-in-build)
- [Hitboxes: BlockShape, VoxelBox & BlockShapeProvider](#hitboxes-blockshape-voxelbox--blockshapeprovider)
- [Models & Render Layers](#models--render-layers)
  - [BlockModelSpec Templates & Factories](#blockmodelspec-templates--factories)
  - [State-Based Texture Overrides](#state-based-texture-overrides)
  - [BlockRenderLayer](#blockrenderlayer)
- [Sound Groups (BlockSoundGroup)](#sound-groups-blocksoundgroup)
- [Block State Properties & Snapshots](#block-state-properties--snapshots)
- [Dynamic Tinting (BlockTintProvider)](#dynamic-tinting-blocktintprovider)
- [Redstone & Comparator Outputs](#redstone--comparator-outputs)
- [Lifecycle & Interaction (BlockBehavior)](#lifecycle--interaction-blockbehavior)
  - [BlockUseContext & BlockEventContext](#blockusecontext--blockeventcontext)
- [Mining Enums & PushReaction](#mining-enums--pushreaction)
- [Connections (BlockConnectionSpec)](#connections-blockconnectionspec)
- [Practical Recipes](#practical-recipes)
- [Common Pitfalls & Tips](#common-pitfalls--tips)

## Quick Start

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.block.BlockRenderLayer;
import com.reveltechnologies.revel_lib.api.block.BlockSettings;
import com.reveltechnologies.revel_lib.api.block.BlockSoundGroup;
import com.reveltechnologies.revel_lib.api.block.MiningTier;
import com.reveltechnologies.revel_lib.api.block.MiningTool;

ResourceId crystalId = ResourceId.of("mymod", "crystal_block");

BlockSettings crystal = BlockSettings.builder()
        .strength(2.5f, 6.0f)
        .requiresCorrectToolForDrops()
        .miningTool(MiningTool.PICKAXE)
        .miningTier(MiningTier.IRON)
        .soundGroup(BlockSoundGroup.AMETHYST)
        .renderLayer(BlockRenderLayer.TRANSLUCENT)
        .lightLevel(7)
        .cubeAll(ResourceId.of("mymod", "block/crystal_block"))
        .dropsSelf()
        .creativeTab(ResourceId.of("mymod", "main_tab"))
        .build();

RegistryService.INSTANCE.registerBlock(crystalId, crystal);
```

## BlockSettings Reference

Start with `BlockSettings.builder()`, or use `BlockSettings.defaults()` for a plain stone-like cube with default values.

### Strength, Mining & World Physics

| Builder Method | Parameters | Default | Notes |
| --- | --- | --- | --- |
| `strength` | `(float destroyTime, float explosionResistance)` | `1.5f`, `6.0f` | Sets hardness and blast resistance. |
| `strength` | `(float strength)` | — | Shorthand setting both values to `strength`. |
| `instabreak` | `()` | — | Calls `strength(0.0f, 0.0f)`. |
| `indestructible` | `()` | — | Calls `strength(-1.0f, 3600000.0f)`. |
| `requiresCorrectToolForDrops` | `(boolean required)` / `()` | `false` | No-arg overload sets `true`. |
| `miningTool` | `(MiningTool tool)` | `MiningTool.NONE` | Non-null required. |
| `miningTier` | `(MiningTier tier)` | `MiningTier.NONE` | Non-null required. |
| `lightLevel` | `(int lightLevel)` | `0` | Must be in `[0, 15]`. |
| `lightLevelProvider` | `(ToIntFunction<BlockStateSnapshot>)` | `null` | Dynamic light emission from block state. |
| `friction` | `(float friction)` | `0.6f` | Surface slipperiness. |
| `speedFactor` | `(float speedFactor)` | `1.0f` | Movement speed multiplier on top. |
| `jumpFactor` | `(float jumpFactor)` | `1.0f` | Jump velocity multiplier. |
| `noOcclusion` | `(boolean noOcclusion)` / `()` | `false` | No-arg overload sets `true`. |
| `noCollision` | `(boolean noCollision)` / `()` | `false` | No-arg overload sets `true`. |
| `replaceable` | `(boolean replaceable)` | `false` | Allows placing another block over it (like tall grass). |
| `ignitedByLava` | `(boolean ignitedByLava)` | `false` | Whether lava can ignite this block. |
| `randomTicks` | `(boolean randomTicks)` | `false` | Enables `BlockBehavior#onRandomTick`. |
| `dynamicShape` | `(boolean dynamicShape)` | `false` | Marks shape as varying dynamically. |
| `waterloggable` | `(boolean waterloggable)` / `()` | `false` | No-arg overload sets `true`. |
| `connectableByNeighbors` | `(boolean connectableByNeighbors)` | `true` | Controls whether fences/walls/pipes can connect to it. |
| `flammability` | `(int flammability, int fireSpread)` | `0`, `0` | Both must be `>= 0`. |
| `compostChance` | `(float compostChance)` | `0.0f` | Must be in `[0, 1]`. |
| `mapColorRgb` | `(int rgb)` | `null` | Masked with `0xFFFFFF`. |
| `pushReaction` | `(PushReaction pushReaction)` | `PushReaction.NORMAL` | Piston interaction rule. |

### Visuals, Audio & Particles

| Builder Method | Parameters | Default | Notes |
| --- | --- | --- | --- |
| `shape` | `(BlockShape shape)` | `BlockShape.fullCube()` | Sets `outlineShape`; if `!shape.isFullCube()`, automatically sets `noOcclusion = true`. |
| `collisionShape` | `(BlockShape collisionShape)` | `null` (derived) | Defaults to `BlockShape.empty()` if `noCollision`, else `outlineShape`. |
| `interactionShape` | `(BlockShape interactionShape)` | `null` (derived) | Defaults to `outlineShape`. |
| `shapeProvider` | `(BlockShapeProvider)` | `null` | Non-null automatically sets `dynamicShape = true` and `noOcclusion = true`. |
| `model` | `(BlockModelSpec model)` | `null` | Assigns a model specification. |
| `cubeAll` | `(ResourceId texture)` | — | Shorthand for `model(BlockModelSpec.cubeAll(texture))`. |
| `orientable` | `(ResourceId front, ResourceId side, ResourceId top)` | — | Shorthand for `BlockModelSpec.orientable(...)`. |
| `slabModel` | `(ResourceId texture)` | — | Shorthand for `BlockModelSpec.slab(texture)`. |
| `stairsModel` | `(ResourceId texture)` | — | Shorthand for `BlockModelSpec.stairs(texture)`. |
| `wallModel` | `(ResourceId texture)` | — | Shorthand for `BlockModelSpec.wall(texture)`. |
| `fenceModel` | `(ResourceId texture)` | — | Shorthand for `BlockModelSpec.fence(texture)`. |
| `paneModel` | `(ResourceId texture)` / `(paneTexture, edgeTexture)` | — | Shorthand for `BlockModelSpec.pane(...)`. |
| `carpetModel` | `(ResourceId texture)` | — | Shorthand for `BlockModelSpec.carpet(texture)`. |
| `crossModel` | `(ResourceId texture)` | — | Shorthand for `BlockModelSpec.cross(texture)`. |
| `surfaceWireModel` | `()` | — | Shorthand for `BlockModelSpec.surfaceWire()`. |
| `blockbenchModel` | `(BlockbenchModelSpec spec)` | — | Shorthand for `BlockModelSpec.blockbench(spec)`. |
| `renderLayer` | `(BlockRenderLayer renderLayer)` | `BlockRenderLayer.SOLID` | Non-null required. |
| `tintProvider` | `(ToIntFunction<BlockStateSnapshot>)` | `null` | Applies tint to `tintIndex == 0`; other indices return `0xFFFFFF`. |
| `tintProvider` | `(BlockTintProvider)` | `null` | Full tint-index-aware provider. |
| `soundGroup` | `(BlockSoundGroup soundGroup)` | `BlockSoundGroup.STONE` | Non-null required. |
| `breakParticleTexture` | `(ResourceId texture)` | `null` | Custom texture for block break particles. |
| `addAmbientParticle` | `(ParticleSpawnSpec particle)` | empty list | Appends one ambient particle spec. |
| `ambientParticles` | `(List<ParticleSpawnSpec> particles)` | empty list | Replaces all ambient particle specs. |

### State, Redstone, Loot, Tags & Integration

| Builder Method | Parameters | Default | Notes |
| --- | --- | --- | --- |
| `addStateProperty` | `(BlockStateProperty<?> property)` | empty list | Registers a custom block state property. |
| `behavior` | `(BlockBehavior behavior)` | `BlockBehavior.NONE` | Interaction and lifecycle callbacks. |
| `redstoneConnectSides` | `(BiPredicate<BlockStateSnapshot, Direction>)` | `null` | Controls which sides redstone dust connects to. |
| `redstoneOutput` | `(RedstoneOutputProvider)` | `null` | Weak/strong redstone emission provider (`hasRedstoneOutput()` checks non-null). |
| `comparatorOutput` | `(ComparatorOutputProvider)` | `null` | Comparator signal provider (`hasComparatorOutput()` checks non-null). |
| `loot` | `(BlockLootSpec loot)` | `null` (derived) | Explicit loot table spec. See [Recipes, Tags, Advancements & Worldgen](Recipes-Tags-Advancements-and-Worldgen). |
| `dropsSelf` | `()` | — | Shorthand for `BlockLootSpec.dropSelf()`. |
| `dropsItem` | `(ResourceId itemId)` | — | Shorthand for `BlockLootSpec.dropItem(itemId)`. |
| `dropsNothing` | `()` | — | Shorthand for `BlockLootSpec.none()`. |
| `dropsOre` | `(ResourceId itemId)` / `(itemId, minCount, maxCount, fortune)` | — | Shorthand for `BlockLootSpec.dropOre(...)`. |
| `registerBlockItem` | `(boolean registerBlockItem)` | `true` | Auto-registers a matching block item. |
| `placedByItem` | `(ResourceId itemId)` | `null` | Associates an existing item with this block and sets `registerBlockItem = false`. |
| `blockItemSettings` | `(ItemSettings settings)` | `ItemSettings.defaults()` | Settings applied to the auto-registered block item. |
| `creativeTab` | `(ResourceId creativeTab)` | `null` | Places the block item in the given tab. |
| `blockEntity` | `(ResourceId blockEntityType)` | `null` | Links a block entity; see [Block Entities & Rendering](Block-Entities-and-Rendering). |
| `screen` | `(ResourceId screenId)` | `null` | Opens a screen on use; see [UI & Screens](UI-and-Screens). |
| `connection` | `(BlockConnectionSpec)` | `null` | Non-null automatically sets `dynamicShape = true` and `noOcclusion = true`. |
| `addPoiTag` / `poiTags` | `(ResourceId)` / `(List<ResourceId>)` | empty list | Point-of-interest tags (e.g. villager workstations). |
| `strippedBlock` | `(ResourceId strippedBlock)` | `null` | Target block when right-clicked with an axe. |
| `oxidizesTo` | `(ResourceId oxidizesTo)` | `null` | Next oxidation stage block. |
| `waxedBlock` | `(ResourceId waxedBlock)` | `null` | Waxed variant when waxed with honeycomb. |
| `addTag` / `addTags` / `blockTags` | `(ResourceId)` / `(ResourceId...)` / `(List<ResourceId>)` | empty list | Tags applied to this block. |

### Automatic Defaults in `build()`

When `BlockSettings.Builder#build()` runs:

1. If `collisionShape` was not explicitly set, it defaults to `BlockShape.empty()` when `noCollision` is `true`, otherwise `outlineShape`.
2. If `interactionShape` was not explicitly set, it defaults to `outlineShape`.
3. If `loot` was not explicitly set:
   - If `placedByItem != null` → `BlockLootSpec.dropItem(placedByItem)`.
   - Else if `registerBlockItem` is `true` → `BlockLootSpec.dropSelf()`.
   - Else → `BlockLootSpec.none()`.

## Hitboxes: `BlockShape`, `VoxelBox` & `BlockShapeProvider`

`VoxelBox` is a record representing a single axis-aligned bounding box in normalized block coordinates (`0.0..1.0`). Its compact constructor rejects any box where `min > max`.

- `new VoxelBox(minX, minY, minZ, maxX, maxY, maxZ)` — normalized `0..1` coordinates.
- `VoxelBox.pixels(minX, minY, minZ, maxX, maxY, maxZ)` — divides each coordinate by `16.0` (standard Minecraft pixel units).
- `VoxelBox.fullCube()` — returns `(0, 0, 0) → (1, 1, 1)`.

`BlockShape` wraps an immutable `List<VoxelBox>`:

| Method | Description |
| --- | --- |
| `BlockShape.empty()` | Shape with zero boxes. |
| `BlockShape.fullCube()` | Single `(0, 0, 0) → (1, 1, 1)` box. |
| `BlockShape.slabBottom()` | Pixel box `(0, 0, 0, 16, 8, 16)`. |
| `BlockShape.slabTop()` | Pixel box `(0, 8, 0, 16, 16, 16)`. |
| `BlockShape.box(minX, minY, minZ, maxX, maxY, maxZ)` | Single pixel-coordinate box. |
| `BlockShape.of(VoxelBox...)` / `of(List<VoxelBox>)` | Shape from existing `VoxelBox` instances. |
| `BlockShape.union(BlockShape...)` | Combines multiple shapes (skips `null` entries). |
| `and(VoxelBox)` | Returns a new `BlockShape` with one extra `VoxelBox`. |
| `andBox(minX, minY, minZ, maxX, maxY, maxZ)` | Returns a new `BlockShape` with one extra pixel box. |
| `boxes()` / `isEmpty()` / `isFullCube()` | Inspection helpers. |

For state-dependent hitboxes, supply a `BlockShapeProvider` functional interface:

```java
@FunctionalInterface
public interface BlockShapeProvider {
    BlockShape getShape(BlockStateSnapshot state);
}
```

## Models & Render Layers

### `BlockModelSpec` Templates & Factories

`BlockModelSpec.Template` defines: `CUBE_ALL`, `CUBE_COLUMN`, `CUBE_BOTTOM_TOP`, `ORIENTABLE`, `SLAB`, `STAIRS`, `WALL`, `FENCE`, `PANE`, `CARPET`, `CROSS`, `SURFACE_WIRE`, `BLOCKBENCH`, `CUSTOM`.

| Factory Method | Template | Texture Keys Set |
| --- | --- | --- |
| `cubeAll(texture)` | `CUBE_ALL` | `all` |
| `cubeColumn(side, end)` | `CUBE_COLUMN` | `side`, `end` |
| `cubeBottomTop(side, bottom, top)` | `CUBE_BOTTOM_TOP` | `side`, `bottom`, `top` |
| `orientable(front, side, top)` | `ORIENTABLE` | `front`, `side`, `top` |
| `orientable(front, side, top, bottom)` | `ORIENTABLE` | `front`, `side`, `top`, `bottom` |
| `slab(texture)` / `slab(side, bottom, top)` | `SLAB` | `side`, `bottom`, `top` |
| `stairs(texture)` / `stairs(side, bottom, top)` | `STAIRS` | `side`, `bottom`, `top` |
| `wall(texture)` | `WALL` | `wall` |
| `fence(texture)` | `FENCE` | `texture` |
| `pane(texture)` / `pane(paneTexture, edgeTexture)` | `PANE` | `pane`, `edge` |
| `carpet(texture)` | `CARPET` | `wool` |
| `cross(texture)` | `CROSS` | `cross` |
| `surfaceWire()` | `SURFACE_WIRE` | *(none — auto-generated multipart)* |
| `blockbench(BlockbenchModelSpec spec)` | `BLOCKBENCH` | *(none — driven by `spec`)* |
| `custom(modelId)` | `CUSTOM` | *(none)* |
| `custom(modelId, Map<String, ResourceId> textures)` | `CUSTOM` | caller-supplied map |

Accessors: `template()`, `customModel()`, `blockbench()`, `textures()`, `stateTextureProperty()`, `stateTextures()`.

### State-Based Texture Overrides

You can swap textures based on a **single** block state property using either:

- `withStateTexture(String propertyName, String propertyValue, ResourceId singleTexture)` — automatically picks the key based on template (`CROSS → "cross"`, `CARPET → "wool"`, `FENCE → "texture"`, `WALL → "wall"`, everything else `→ "all"`).
- `withStateTextures(String propertyName, String propertyValue, Map<String, ResourceId> textureMap)` — full texture map override for a state value.

> [!NOTE]
> Only one `stateTextureProperty` is supported per `BlockModelSpec`; calling `withStateTexture(s)` with a different property name throws `IllegalArgumentException`.

### `BlockRenderLayer`

| Constant | Typical Use |
| --- | --- |
| `SOLID` | Default opaque blocks (stone, planks, ores). |
| `CUTOUT` | Binary transparency with sharp edges (glass bars, foliage, crosses). |
| `CUTOUT_MIPPED` | Cutout transparency with mipmapping (grass, leaves). |
| `TRANSLUCENT` | Partial alpha transparency (stained glass, ice, water-like crystals). |

## Sound Groups (`BlockSoundGroup`)

Built-in presets (all default to `volume = 1.0f`, `pitch = 1.0f`):

`STONE`, `WOOD`, `METAL`, `GLASS`, `GRASS`, `GRAVEL`, `SAND`, `WOOL`, `SNOW`, `SLIME`, `HONEY`, `COPPER`, `DEEPSLATE`, `AMETHYST`, `BAMBOO`, `NETHERRACK`, `SOUL_SAND`, `ANVIL`, `LADDER`, `SCAFFOLDING`.

You can also fetch any non-custom preset via `BlockSoundGroup.preset(BlockSoundGroup.Preset)` (passing `Preset.CUSTOM` throws `IllegalArgumentException`).

For custom audio, use `BlockSoundGroup.custom(...)`:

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

Accessors: `preset()`, `isCustom()`, `volume()`, `pitch()`, `breakSound()`, `stepSound()`, `placeSound()`, `hitSound()`, `fallSound()`.

## Block State Properties & Snapshots

`BlockStateProperty<T>` defines typed block state properties with `Kind` enum values `BOOLEAN`, `INTEGER`, `DIRECTION`, and `ENUM`:

| Factory Method | Type | Notes |
| --- | --- | --- |
| `bool(String name, boolean defaultValue)` | `Boolean` | Allowed values: `[false, true]`. |
| `integer(String name, int min, int max, int defaultValue)` | `Integer` | Throws if `min > max` or `defaultValue` is out of range. |
| `direction(String name, Direction defaultValue, Direction... allowed)` | `Direction` | Empty/null `allowed` defaults to all `Direction.values()`. |
| `horizontalFacing(String name)` | `Direction` | Default `NORTH`; allowed: `NORTH`, `SOUTH`, `WEST`, `EAST`. |
| `ofEnum(String name, Class<E> enumClass, E defaultValue)` | `E extends Enum<E>` | Uses `enumClass.getEnumConstants()`. |

Accessors: `name()`, `kind()`, `defaultValue()`, `allowedValues()`.

`BlockStateSnapshot` provides an immutable read-only view of a block state:

- `get(BlockStateProperty<T> property)` — returns the stored value or `property.defaultValue()`.
- `getBoolean(String name)` — returns `true` if value is a `Boolean` and `true`, otherwise `false`.
- `getInt(String name)` — returns `Number.intValue()`, otherwise `0`.
- `asMap()` — returns the unmodifiable `Map<String, Object>`.

## Dynamic Tinting (`BlockTintProvider`)

```java
@FunctionalInterface
public interface BlockTintProvider {
    int getTintRgb(BlockStateSnapshot state, int tintIndex);
}
```

Use `tintProvider(BlockTintProvider)` when your model uses multiple tint indices, or `tintProvider(ToIntFunction<BlockStateSnapshot>)` to tint only `tintIndex == 0` (other indices default to `0xFFFFFF`).

## Redstone & Comparator Outputs

```java
@FunctionalInterface
public interface RedstoneOutputProvider {
    int getRedstoneSignal(WorldAccess world, BlockPos pos, BlockStateSnapshot state, Direction side);
}

@FunctionalInterface
public interface ComparatorOutputProvider {
    int getSignal(WorldAccess world, BlockPos pos, BlockStateSnapshot state);
}
```

Wire them with `.redstoneOutput(...)`, `.comparatorOutput(...)`, and `.redstoneConnectSides(BiPredicate<BlockStateSnapshot, Direction>)`.

## Lifecycle & Interaction (`BlockBehavior`)

All methods on `BlockBehavior` have default no-op implementations (or return `InteractionResult.PASS`), and `BlockBehavior.NONE` is provided as the default empty instance:

| Method | Return Type | Trigger |
| --- | --- | --- |
| `onUse(BlockUseContext context)` | `InteractionResult` | Player right-clicks the block. Default: `InteractionResult.PASS`. |
| `onPlace(BlockEventContext context)` | `void` | Block is placed in the world. |
| `onBreak(BlockEventContext context)` | `void` | Block is broken. |
| `onStepOn(BlockEventContext context)` | `void` | Entity steps onto the block. |
| `onRandomTick(BlockEventContext context)` | `void` | Random tick fires (requires `.randomTicks(true)`). |
| `onWorldEvent(ResourceId eventId, BlockEventContext context)` | `void` | Custom block/world event dispatched. |
| `onNeighborChanged(BlockEventContext context)` | `void` | Adjacent block updates. |
| `onEntityInside(BlockEventContext context)` | `void` | Entity enters the block's bounds. |
| `onExploded(BlockEventContext context)` | `void` | Block is hit by an explosion. |
| `onProjectileHit(BlockEventContext context)` | `void` | Projectile strikes the block. |

### `BlockUseContext` & `BlockEventContext`

```java
public record BlockEventContext(
        WorldAccess world,
        ResourceId blockId,
        BlockPos pos,
        boolean isClientSide
) {}

public record BlockUseContext(
        WorldAccess world,
        ResourceId blockId,
        BlockPos pos,
        Direction hitFace,
        boolean isClientSide,
        boolean isSneaking,
        ItemStackData heldItem,
        Consumer<ItemStackData> heldItemSetter
)
```

`BlockUseContext` also has a 6-argument overload that defaults `heldItem` to `ItemStackData.EMPTY` and `heldItemSetter` to a no-op, and exposes `setHeldItem(ItemStackData newStack)` (null-safe, converting `null` to `ItemStackData.EMPTY`).

## Mining Enums & `PushReaction`

| Enum | Constants |
| --- | --- |
| `MiningTool` | `NONE`, `PICKAXE`, `AXE`, `SHOVEL`, `HOE`, `SWORD`, `SHEARS` |
| `MiningTier` | `NONE`, `WOOD`, `STONE`, `IRON`, `DIAMOND`, `NETHERITE` |
| `PushReaction` | `NORMAL`, `DESTROY`, `BLOCK`, `IGNORE`, `PUSH_ONLY` |

## Connections (`BlockConnectionSpec`)

`BlockConnectionSpec` configures auto-connecting blocks such as surface wires (`Form.SURFACE_WIRE`) and 3D pipes/cables (`Form.PIPE_3D`) with configurable `thicknessPixels` (default `4.0`, valid range `(0, 16]`), `climbBlocks` (default `true`), and either simple `Predicate<ResourceId>` or sided `NeighborPredicate` filters via `connectsTo(...)`. Passing a non-null spec to `BlockSettings.Builder#connection(...)` automatically enables `dynamicShape` and `noOcclusion`.

For full wire, cable, and capability network guides, see [Capabilities & Wires](Capabilities-and-Wires).

## Practical Recipes

### Stateful Lamp with Dynamic Light & Texture Swap

```java
import com.reveltechnologies.revel_lib.api.block.BlockModelSpec;
import com.reveltechnologies.revel_lib.api.block.BlockSettings;
import com.reveltechnologies.revel_lib.api.block.BlockStateProperty;
import com.reveltechnologies.revel_lib.api.block.BlockSoundGroup;
import com.reveltechnologies.revel_lib.api.ResourceId;

BlockStateProperty<Boolean> LIT = BlockStateProperty.bool("lit", false);

BlockModelSpec lampModel = BlockModelSpec.cubeAll(ResourceId.of("mymod", "block/lamp_off"))
        .withStateTexture("lit", "true", ResourceId.of("mymod", "block/lamp_on"))
        .withStateTexture("lit", "false", ResourceId.of("mymod", "block/lamp_off"));

BlockSettings lamp = BlockSettings.builder()
        .strength(0.5f)
        .soundGroup(BlockSoundGroup.GLASS)
        .addStateProperty(LIT)
        .lightLevelProvider(state -> state.get(LIT) ? 15 : 0)
        .model(lampModel)
        .build();
```

### Custom Pedestal Hitbox

```java
import com.reveltechnologies.revel_lib.api.block.BlockShape;

BlockShape pedestalShape = BlockShape.union(
        BlockShape.box(0, 0, 0, 16, 4, 16),   // Base
        BlockShape.box(4, 4, 4, 12, 14, 12)   // Pillar
);

BlockSettings pedestal = BlockSettings.builder()
        .strength(2.0f, 6.0f)
        .shape(pedestalShape) // Also sets noOcclusion = true
        .build();
```

## Common Pitfalls & Tips

- **Non-full cubes and occlusion**: Calling `shape(customShape)` with a shape that is not `fullCube()` automatically sets `noOcclusion = true` so adjacent block faces are not culled.
- **Random ticks**: Overriding `BlockBehavior#onRandomTick` does nothing unless you also call `.randomTicks(true)`.
- **`placedByItem` vs. `registerBlockItem`**: Calling `placedByItem(id)` automatically sets `registerBlockItem = false` and changes default loot (if unset) to drop `id`.
- **Single state texture property**: `BlockModelSpec` only allows one `stateTextureProperty` per block; for complex multi-property visuals, use `BlockModelSpec.custom(...)` or `BlockModelSpec.blockbench(...)`.
- **Sided vs. simple connection predicates**: Using `connectsTo(NeighborPredicate)` also populates the simple `neighborFilter` by calling the sided predicate with an empty `BlockStateSnapshot` and `Direction.NORTH`.

**Previous:** [Getting Started](Getting-Started) | **Next:** [Custom Items](Custom-Items)
