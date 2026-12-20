[← Back to Wiki Home](Home)

# Capabilities, Wires & Block Graphs

Revel Lib stays domain-agnostic by providing sided capabilities, standard inventory and fluid interfaces, connectable wire/pipe specifications, and graph traversal utilities so any mod can build energy, fluid, item, mana, heat, or signal networks.

## On This Page

- [Quick Start](#quick-start)
- [Sided Capabilities](#sided-capabilities)
  - [Standard Capability IDs](#standard-capability-ids)
  - [Redstone Signals](#redstone-signals)
- [ItemInventory Reference](#iteminventory-reference)
- [FluidStorage Overview](#fluidstorage-overview)
- [BlockConnectionSpec Reference](#blockconnectionspec-reference)
  - [Form Enum](#form-enum)
  - [Builder Methods & Defaults](#builder-methods--defaults)
  - [NeighborPredicate](#neighborpredicate)
- [Traversing Connected Networks with findConnectedBlocks](#traversing-connected-networks-with-findconnectedblocks)
- [Practical Recipes](#practical-recipes)
  - [Exposing Custom Energy Capability](#exposing-custom-energy-capability)
  - [Sided 3D Pipe Connections](#sided-3d-pipe-connections)
- [Common Pitfalls & Tips](#common-pitfalls--tips)

## Quick Start

Define a surface wire block using `BlockConnectionSpec` on `BlockSettings`, and traverse connected blocks with `WorldAccess#findConnectedBlocks(...)`:

```java
import com.reveltechnologies.revel_lib.api.BlockPos;
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.block.BlockConnectionSpec;
import com.reveltechnologies.revel_lib.api.block.BlockRenderLayer;
import com.reveltechnologies.revel_lib.api.block.BlockSettings;
import com.reveltechnologies.revel_lib.api.world.WorldAccess;

import java.util.Set;

ResourceId wireId = ResourceId.of("mymod", "signal_wire");

BlockSettings wire = BlockSettings.builder()
        .instabreak()
        .noCollision()
        .renderLayer(BlockRenderLayer.CUTOUT)
        .connection(BlockConnectionSpec.builder(BlockConnectionSpec.Form.SURFACE_WIRE)
                .climbBlocks(true)
                .connectsTo(id -> id.namespace().equals("mymod"))
                .build())
        .build();

RegistryService.INSTANCE.registerBlock(wireId, wire);

// Later, inside a block or block entity method:
Set<BlockPos> network = world.findConnectedBlocks(
        startPos,
        id -> id.equals(wireId),
        256
);
```

## Sided Capabilities

Any `BlockEntityInstance` can expose capabilities per face by overriding `getCapability(ResourceId capabilityId, Direction side)`:

```java
<T> T getCapability(ResourceId capabilityId, Direction side)
```

Neighbors and tools query capabilities through `WorldAccess`:

```java
<T> Optional<T> getCapability(BlockPos pos, ResourceId capabilityId, Direction side)
```

By default, `BlockEntityInstance#getCapability` returns `null`, and `WorldAccess#getCapability` returns `Optional.empty()` when no block entity or matching capability is present on that side.

### Standard Capability IDs

| Interface | Capability ID Constant | Resource ID | Page |
| :--- | :--- | :--- | :--- |
| `ItemInventory` | `ItemInventory.CAPABILITY_ID` | `revel_lib:item_inventory` | This page |
| `FluidStorage` | `FluidStorage.CAPABILITY_ID` | `revel_lib:fluid_storage` | [Fluids & Compat](Fluids-and-Compat) |
| `KineticInput` | `KineticInput.CAPABILITY_ID` | `revel_lib:kinetic_input` | [Fluids & Compat](Fluids-and-Compat) |
| `KineticOutput` | `KineticOutput.CAPABILITY_ID` | `revel_lib:kinetic_output` | [Fluids & Compat](Fluids-and-Compat) |

Because capabilities are keyed by `ResourceId`, mods can define custom capabilities (for example, energy, heat, or mana) with their own `ResourceId` and interface without modifying Revel Lib.

### Redstone Signals

`WorldAccess` also provides redstone query helpers:

- `int getRedstoneSignal(BlockPos pos)` — reads the redstone signal at `pos`.
- `int getRedstoneSignal(BlockPos pos, Direction side)` — defaults to `getRedstoneSignal(pos.relative(side))`.
- `void updateComparatorOutput(BlockPos pos)` — notifies comparators (defaults to `markDirty(pos)`).

## ItemInventory Reference

`com.reveltechnologies.revel_lib.api.inventory.ItemInventory` provides a platform-independent item storage capability (`ItemInventory.CAPABILITY_ID` = `ResourceId.of("revel_lib", "item_inventory")`).

| Method | Default | Description |
| :--- | :--- | :--- |
| `int getSlotCount()` | Required | Total number of slots in this inventory. |
| `ItemStackData getStack(int slot)` | Required | Returns the stack currently in `slot`. |
| `void setStack(int slot, ItemStackData stack)` | Required | Replaces the stack in `slot`. |
| `int getMaxStackSize(int slot)` | `64` | Maximum stack size permitted in `slot`. |
| `boolean canInsert(int slot, ResourceId itemId)` | `true` | Returns whether `itemId` may be inserted into `slot`. |
| `boolean canExtract(int slot)` | `true` | Returns whether items may be extracted from `slot`. |

See [Block Entities & Rendering](Block-Entities-and-Rendering) for a complete `ItemInventory` block entity example.

## FluidStorage Overview

`com.reveltechnologies.revel_lib.api.fluid.FluidStorage` is the standard capability interface for fluid tanks and conduits (`FluidStorage.CAPABILITY_ID` = `ResourceId.of("revel_lib", "fluid_storage")`). It defines `getFluid()`, `getCapacityMb()`, `fill(FluidStackData, boolean simulate)`, `drain(int maxDrainMb, boolean simulate)`, and default helpers `canFill()`, `canDrain()`, and `getFillRatio()`.

For full documentation of `FluidSettings`, `FluidStackData`, and `FluidStorage`, see [Fluids & Compat](Fluids-and-Compat).

## BlockConnectionSpec Reference

`com.reveltechnologies.revel_lib.api.block.BlockConnectionSpec` configures how a wire or pipe block visually and logically connects to neighboring blocks. Attach it via `BlockSettings.Builder#connection(BlockConnectionSpec)`.

### Form Enum

| Constant | Description |
| :--- | :--- |
| `SURFACE_WIRE` | Flat wire laid on a block surface (like redstone dust); can optionally climb adjacent vertical blocks. |
| `PIPE_3D` | Centered 3D pipe or cable geometry that connects along matching faces. |

### Builder Methods & Defaults

Start a builder with `BlockConnectionSpec.builder(BlockConnectionSpec.Form form)`.

| Method | Default | Description |
| :--- | :--- | :--- |
| `thicknessPixels(double pixels)` | `4.0` | Wire or pipe thickness in pixels. Throws `IllegalArgumentException` if outside `(0, 16]`. |
| `climbBlocks(boolean climbBlocks)` | `true` | Controls whether a surface wire climbs onto adjacent vertical faces. |
| `connectsTo(Predicate<ResourceId> neighborFilter)` | `id -> false` | Connects to neighbors whose block ID passes `neighborFilter`. Also wraps it into `sidedNeighborFilter`. |
| `connectsTo(NeighborPredicate sidedNeighborFilter)` | `(id, state, side) -> false` | Connects using the neighbor's ID, `BlockStateSnapshot`, and `Direction sideOnNeighbor`. |
| `build()` | — | Produces an immutable `BlockConnectionSpec` instance. |

Accessors on `BlockConnectionSpec`: `form()`, `thicknessPixels()`, `climbBlocks()`, `neighborFilter()`, and `sidedNeighborFilter()`.

### NeighborPredicate

```java
@FunctionalInterface
public interface NeighborPredicate {
    boolean canConnect(ResourceId neighborId, BlockStateSnapshot neighborState, Direction sideOnNeighbor);
}
```

> **Note:** When you call `connectsTo(NeighborPredicate)`, the non-sided `neighborFilter()` fallback invokes your predicate with an empty `BlockStateSnapshot` and `Direction.NORTH`. Prefer checking state properties and side safely without assuming they are always populated when queried via the non-sided predicate.

## Traversing Connected Networks with findConnectedBlocks

`WorldAccess` includes a built-in graph search helper:

```java
Set<BlockPos> findConnectedBlocks(
        BlockPos start,
        Predicate<ResourceId> blockFilter,
        int maxNodes
)
```

Use it to discover all contiguous wires, pipes, or machines starting at `start` whose block ID matches `blockFilter`, bounded by `maxNodes` to prevent runaway traversals in large worlds.

## Practical Recipes

### Exposing Custom Energy Capability

```java
import com.reveltechnologies.revel_lib.api.Direction;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.blockentity.BlockEntityInstance;

public interface EnergyStorage {
    ResourceId CAPABILITY_ID = ResourceId.of("mymod", "energy_storage");

    int getEnergy();
    int getCapacity();
    int receiveEnergy(int maxReceive, boolean simulate);
    int extractEnergy(int maxExtract, boolean simulate);
}

public class BatteryBlockEntity implements BlockEntityInstance, EnergyStorage {
    private int energy;
    private static final int CAPACITY = 10_000;

    @Override
    public int getEnergy() { return energy; }

    @Override
    public int getCapacity() { return CAPACITY; }

    @Override
    public int receiveEnergy(int maxReceive, boolean simulate) {
        int accepted = Math.min(CAPACITY - energy, Math.max(0, maxReceive));
        if (!simulate) energy += accepted;
        return accepted;
    }

    @Override
    public int extractEnergy(int maxExtract, boolean simulate) {
        int extracted = Math.min(energy, Math.max(0, maxExtract));
        if (!simulate) energy -= extracted;
        return extracted;
    }

    @Override
    @SuppressWarnings("unchecked")
    public <T> T getCapability(ResourceId capabilityId, Direction side) {
        if (EnergyStorage.CAPABILITY_ID.equals(capabilityId) && side != Direction.UP) {
            return (T) this;
        }
        return null;
    }
}
```

### Sided 3D Pipe Connections

Use `PIPE_3D` with `thicknessPixels` and a sided `NeighborPredicate` when pipes should only connect to specific sides or block states:

```java
import com.reveltechnologies.revel_lib.api.Direction;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.block.BlockConnectionSpec;
import com.reveltechnologies.revel_lib.api.block.BlockSettings;

ResourceId fluidPipeId = ResourceId.of("mymod", "fluid_pipe");

BlockSettings pipeSettings = BlockSettings.builder()
        .connection(BlockConnectionSpec.builder(BlockConnectionSpec.Form.PIPE_3D)
                .thicknessPixels(6.0)
                .connectsTo((neighborId, neighborState, sideOnNeighbor) ->
                        neighborId.equals(fluidPipeId) || sideOnNeighbor != Direction.UP)
                .build())
        .build();
```

## Common Pitfalls & Tips

- **Always bound `findConnectedBlocks`.** Choose a sensible `maxNodes` limit so massive player-built grids do not stall a server tick.
- **Keep `thicknessPixels` within `(0, 16]`.** Values `<= 0` or `> 16` throw an `IllegalArgumentException` at build time.
- **Prefer `ResourceId` constants for capabilities.** Define `public static final ResourceId CAPABILITY_ID` on your interface just like `ItemInventory`, `FluidStorage`, `KineticInput`, and `KineticOutput`.
- **Check `side` carefully in `getCapability`.** Returning `null` for disallowed faces keeps pipes and hoppers from connecting to decorative sides.
- **Use `BlockRenderLayer.CUTOUT` for surface wires.** Flat wire textures with transparency require cutout rendering to avoid solid black backgrounds.

---

**Previous:** [Block Entities & Rendering](Block-Entities-and-Rendering) | **Next:** [Fluids & Compat](Fluids-and-Compat)
