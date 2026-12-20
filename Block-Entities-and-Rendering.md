[← Back to Wiki Home](Home)

# Block Entities & Dynamic Rendering

Use `BlockEntityInstance`, `BlockEntityTypeSettings`, and `BlockEntityRenderer` to attach ticking logic, persistent `DataTag` storage, client synchronization, sided capabilities, and animated moving model parts to your custom blocks.

## On This Page

- [Quick Start](#quick-start)
- [BlockEntityInstance Reference](#blockentityinstance-reference)
- [BlockEntityTypeSettings Reference](#blockentitytypesettings-reference)
- [DataTag Persistence & Client Sync](#datatag-persistence--client-sync)
- [Dynamic Rendering API](#dynamic-rendering-api)
  - [BlockEntityRenderer](#blockentityrenderer)
  - [PartTransform](#parttransform)
  - [RenderCommand](#rendercommand)
- [Practical Recipes](#practical-recipes)
  - [Persistent Inventory Block Entity](#persistent-inventory-block-entity)
  - [Translucent Glowing Core & Held Item Preview](#translucent-glowing-core--held-item-preview)
- [Common Pitfalls & Tips](#common-pitfalls--tips)

## Quick Start

Implement `BlockEntityInstance`, link your block with `BlockSettings.Builder#blockEntity(ResourceId)`, and register the type through `RegistryService.INSTANCE.registerBlockEntity(...)`.

```java
import com.reveltechnologies.revel_lib.api.BlockPos;
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.block.BlockSettings;
import com.reveltechnologies.revel_lib.api.block.BlockShape;
import com.reveltechnologies.revel_lib.api.blockentity.BlockEntityInstance;
import com.reveltechnologies.revel_lib.api.blockentity.BlockEntityTypeSettings;
import com.reveltechnologies.revel_lib.api.data.DataTag;
import com.reveltechnologies.revel_lib.api.render.PartTransform;
import com.reveltechnologies.revel_lib.api.render.RenderCommand;
import com.reveltechnologies.revel_lib.api.world.WorldAccess;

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

Register the block and its block entity type with a dynamic renderer:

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

## BlockEntityInstance Reference

`com.reveltechnologies.revel_lib.api.blockentity.BlockEntityInstance` is an interface whose methods all provide default no-op (or delegating) implementations, so you only override what your block entity needs.

| Method | Default Behavior | Description |
| :--- | :--- | :--- |
| `void tickServer(WorldAccess world, BlockPos pos)` | No-op | Called every server tick when `tickServer(true)` is enabled on the type settings. |
| `void tickClient(WorldAccess world, BlockPos pos)` | No-op | Called every client tick when `tickClient(true)` is enabled on the type settings. |
| `void save(DataTag tag)` | No-op | Writes persistent state to disk (and client sync by default). |
| `void load(DataTag tag)` | No-op | Reads persistent state from disk (and client sync by default). |
| `void writeSyncData(DataTag tag)` | Delegates to `save(tag)` | Writes state sent to clients when synced. Override to send a smaller payload. |
| `void readSyncData(DataTag tag)` | Delegates to `load(tag)` | Reads state received from the server on the client. |
| `<T> T getCapability(ResourceId capabilityId, Direction side)` | Returns `null` | Exposes a sided capability object (such as `ItemInventory` or `FluidStorage`). See [Capabilities & Wires](Capabilities-and-Wires). |

## BlockEntityTypeSettings Reference

`com.reveltechnologies.revel_lib.api.blockentity.BlockEntityTypeSettings` configures a block entity type using `BlockEntityTypeSettings.builder(Supplier<BlockEntityInstance> factory)`. Both `factory` and any added block IDs are validated non-null.

### Builder Methods

| Method | Default | Description |
| :--- | :--- | :--- |
| `addBlock(ResourceId blockId)` | Empty list | Associates a single block ID with this block entity type. |
| `validBlocks(ResourceId... blockIds)` | Empty list | Associates multiple block IDs with this block entity type. |
| `tickServer(boolean tickServer)` | `true` | Enables or disables server-side ticking. |
| `tickClient(boolean tickClient)` | `false` | Enables or disables client-side ticking. |
| `renderer(BlockEntityRenderer renderer)` | `null` | Attaches a dynamic client-side renderer. |
| `build()` | — | Produces an immutable `BlockEntityTypeSettings` instance. |

### Accessors

`BlockEntityTypeSettings` exposes `factory()`, `validBlocks()` (unmodifiable `List<ResourceId>`), `tickServer()`, `tickClient()`, and `renderer()`.

### Registration

```java
ResourceId beId = ResourceId.of("mymod", "machine_entity");
RegistryService.INSTANCE.registerBlockEntity(beId, settings);
// Or:
RegistryService.INSTANCE.registerBlockEntity("mymod", "machine_entity", settings);
```

## DataTag Persistence & Client Sync

`BlockEntityInstance` uses `com.reveltechnologies.revel_lib.api.data.DataTag` for platform-independent serialization. For an introduction to `ResourceId` and `DataTag` fundamentals, see [Getting Started](Getting-Started).

Key points for block entities:

- **Saving changes**: After mutating state on the server, call `world.markDirty(pos)` so the chunk is saved to disk.
- **Syncing to clients**: Call `world.syncBlockEntity(pos)` to trigger `writeSyncData(DataTag)` on the server and `readSyncData(DataTag)` on tracking clients.
- **Separate sync payloads**: By default `writeSyncData` calls `save` and `readSyncData` calls `load`. Override both if your block entity stores large server-only data (such as internal caches) that clients do not need.
- **Comparators**: Call `world.updateComparatorOutput(pos)` when inventory or tank levels change; its default implementation delegates to `markDirty(pos)`.

Common `DataTag` accessors used in `save` / `load` include `putInt`/`getInt`, `putLong`/`getLong`, `putFloat`/`getFloat`, `putDouble`/`getDouble`, `putBoolean`/`getBoolean`, `putString`/`getString`, `putTag`/`getTag`, and `putUuid`/`getUuid`. Typed getters accept an optional default value (for example, `tag.getInt("energy", 0)`).

## Dynamic Rendering API

Dynamic rendering in Revel Lib is declarative: your renderer emits a list of `RenderCommand` objects each frame, each positioned by a `PartTransform`.

### BlockEntityRenderer

`com.reveltechnologies.revel_lib.api.render.BlockEntityRenderer` is a `@FunctionalInterface`:

```java
@FunctionalInterface
public interface BlockEntityRenderer {
    void render(
            BlockEntityInstance entity,
            WorldAccess world,
            BlockPos pos,
            float partialTick,
            List<RenderCommand> out
    );
}
```

Use `partialTick` to smoothly interpolate between tick-based angles or positions.

### PartTransform

`com.reveltechnologies.revel_lib.api.render.PartTransform` is an immutable record defining translation, pivot point, Euler rotation (in degrees), and scale:

```java
public record PartTransform(
        double translateX, double translateY, double translateZ,
        double pivotX, double pivotY, double pivotZ,
        float rotXDegrees, float rotYDegrees, float rotZDegrees,
        float scaleX, float scaleY, float scaleZ
)
```

| Factory / Builder Method | Default | Description |
| :--- | :--- | :--- |
| `PartTransform.identity()` | `(0, 0, 0)` translate, `(0.5, 0.5, 0.5)` pivot, `(0, 0, 0)` rot, `(1, 1, 1)` scale | Returns an unmodified unit transform. |
| `PartTransform.builder()` | Same as `identity()` | Creates a mutable builder. |
| `translate(double x, double y, double z)` | `0, 0, 0` | Offsets the part in block-space units. |
| `pivot(double x, double y, double z)` | `0.5, 0.5, 0.5` | Sets the local rotation/scale pivot (defaults to block center). |
| `rotate(float xDegrees, float yDegrees, float zDegrees)` | `0, 0, 0` | Rotates around the X, Y, and Z axes in degrees. |
| `scale(float x, float y, float z)` | `1, 1, 1` | Scales each axis independently. |
| `scale(float uniform)` | `1, 1, 1` | Uniformly scales all three axes. |
| `build()` | — | Creates the `PartTransform` record. |

### RenderCommand

`com.reveltechnologies.revel_lib.api.render.RenderCommand` is an immutable record describing a single draw operation:

```java
public record RenderCommand(
        ResourceId modelId,
        PartTransform transform,
        int tintRgb,
        boolean fullBright,
        Kind kind,
        float alpha,
        EquipmentSlot equipmentSlot
)
```

In its compact constructor:

- `modelId` and `transform` are required non-null.
- `tintRgb` is masked to `0xFFFFFF`.
- A `null` `kind` defaults to `Kind.BLOCK_MODEL`.
- `alpha` is clamped to `[0.0f, 1.0f]`.

Convenience constructors are also available:

- `new RenderCommand(modelId, transform, tintRgb, fullBright)` — defaults `kind` to `BLOCK_MODEL`, `alpha` to `1.0f`, `equipmentSlot` to `null`.
- `new RenderCommand(modelId, transform, tintRgb, fullBright, kind)` — defaults `alpha` to `1.0f`, `equipmentSlot` to `null`.

#### RenderCommand.Kind Enum

| Constant | Description |
| :--- | :--- |
| `BLOCK_MODEL` | Renders a block/part model resource (default). |
| `ITEM` | Renders an item model by item ID. |
| `ARMOR_PIECE` | Renders an armor piece model for a given `EquipmentSlot`. |

#### Static Factory Methods

| Factory Method | Result |
| :--- | :--- |
| `RenderCommand.model(ResourceId modelId, PartTransform transform)` | `BLOCK_MODEL`, white tint (`0xFFFFFF`), `fullBright = false`, `alpha = 1.0f`. |
| `RenderCommand.glowingModel(ResourceId modelId, PartTransform transform, int tintRgb)` | `BLOCK_MODEL`, custom tint, `fullBright = true`, `alpha = 1.0f`. |
| `RenderCommand.translucentGlowingModel(ResourceId modelId, PartTransform transform, int tintRgb, float alpha)` | `BLOCK_MODEL`, custom tint, `fullBright = true`, clamped `alpha`. |
| `RenderCommand.item(ResourceId itemId, PartTransform transform)` | `ITEM`, white tint (`0xFFFFFF`), `fullBright = false`, `alpha = 1.0f`. |
| `RenderCommand.armorPiece(ResourceId armorItemId, EquipmentSlot slot, PartTransform transform)` | `ARMOR_PIECE`, non-null `slot`, white tint (`0xFFFFFF`), `fullBright = false`, `alpha = 1.0f`. |

## Practical Recipes

### Persistent Inventory Block Entity

`ItemInventory` (`com.reveltechnologies.revel_lib.api.inventory.ItemInventory`) is the standard capability interface for item storage. Its capability ID is `ItemInventory.CAPABILITY_ID` (`revel_lib:item_inventory`). See [Capabilities & Wires](Capabilities-and-Wires) for the full `ItemInventory` reference.

```java
import com.reveltechnologies.revel_lib.api.Direction;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.blockentity.BlockEntityInstance;
import com.reveltechnologies.revel_lib.api.inventory.ItemInventory;
import com.reveltechnologies.revel_lib.api.item.ItemStackData;

public class CrateBlockEntity implements BlockEntityInstance, ItemInventory {
    private final ItemStackData[] slots = new ItemStackData[] { ItemStackData.EMPTY, ItemStackData.EMPTY };

    @Override
    public int getSlotCount() {
        return slots.length;
    }

    @Override
    public ItemStackData getStack(int slot) {
        return slots[slot];
    }

    @Override
    public void setStack(int slot, ItemStackData stack) {
        slots[slot] = stack == null ? ItemStackData.EMPTY : stack;
    }

    @Override
    @SuppressWarnings("unchecked")
    public <T> T getCapability(ResourceId capabilityId, Direction side) {
        if (ItemInventory.CAPABILITY_ID.equals(capabilityId)) {
            return (T) this;
        }
        return null;
    }
}
```

### Translucent Glowing Core & Held Item Preview

Combine multiple `RenderCommand` entries in a single renderer callback to compose layered effects:

```java
BlockEntityRenderer renderer = (entity, world, pos, partialTick, out) -> {
    float spin = (world.getGameTime() + partialTick) * 3.0f;

    PartTransform coreTransform = PartTransform.builder()
            .pivot(0.5, 0.5, 0.5)
            .rotate(0, spin, 0)
            .scale(0.65f)
            .build();
    out.add(RenderCommand.translucentGlowingModel(
            ResourceId.of("mymod", "block/energy_core"),
            coreTransform,
            0x33CCFF,
            0.75f
    ));

    PartTransform itemTransform = PartTransform.builder()
            .translate(0.0, 0.65, 0.0)
            .rotate(0, -spin * 2.0f, 0)
            .scale(0.5f)
            .build();
    out.add(RenderCommand.item(ResourceId.of("mymod", "crystal"), itemTransform));
};
```

## Common Pitfalls & Tips

- **Client ticking is off by default.** `BlockEntityTypeSettings.Builder` defaults to `tickServer(true)` and `tickClient(false)`. If your animation relies on `tickClient`, explicitly call `.tickClient(true)`.
- **Call `world.markDirty(pos)` after server mutations.** Without it, changes written in `save(DataTag)` may not be flushed when the chunk unloads.
- **Keep `tickServer` and `save` lightweight.** Override `writeSyncData` / `readSyncData` when only a subset of fields is needed for client rendering.
- **Use `PartTransform` pivots explicitly.** The default pivot is `(0.5, 0.5, 0.5)` (center of a full block). For hinges, levers, or off-center arms, set `.pivot(...)` to match your model's hinge coordinates.
- **Avoid referencing client-only classes inside `BlockEntityInstance`.** Keep rendering logic inside the `BlockEntityRenderer` lambda passed to `BlockEntityTypeSettings`.

---

**Previous:** [Creative Tabs](Creative-Tabs) | **Next:** [Capabilities & Wires](Capabilities-and-Wires)
