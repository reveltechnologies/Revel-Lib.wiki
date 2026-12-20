[← Back to Wiki Home](Home)

# Fluids & Compat

Register custom fluids with `FluidSettings`, track fluid stacks and tanks with `FluidStackData` and `FluidStorage`, expose Create-style kinetic capabilities with `KineticInput` / `KineticOutput`, and publish recipe-viewer documentation with `RecipeViewerInfoSpec`.

## On This Page

- [Quick Start](#quick-start)
- [FluidSettings Reference](#fluidsettings-reference)
- [FluidStackData Reference](#fluidstackdata-reference)
- [FluidStorage Reference](#fluidstorage-reference)
- [Kinetic Capabilities](#kinetic-capabilities)
  - [KineticInput](#kineticinput)
  - [KineticOutput](#kineticoutput)
- [RecipeViewerInfoSpec Reference](#recipeviewerinfospec-reference)
- [Practical Recipes](#practical-recipes)
  - [Simple Fluid Tank Block Entity](#simple-fluid-tank-block-entity)
  - [Registering Recipe Viewer Info](#registering-recipe-viewer-info)
- [Common Pitfalls & Tips](#common-pitfalls--tips)

## Quick Start

Register a custom glowing fluid using `FluidSettings.builder(stillTexture, flowingTexture)` and `RegistryService.INSTANCE.registerFluid(...)`:

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.fluid.FluidSettings;

ResourceId coolantId = ResourceId.of("mymod", "coolant");

FluidSettings settings = FluidSettings.builder(
        ResourceId.of("mymod", "block/coolant_still"),
        ResourceId.of("mymod", "block/coolant_flow")
)
        .tintColorRgb(0x38BDF8)
        .density(1050)
        .viscosity(1200)
        .temperatureKelvin(260)
        .lightLevel(4)
        .creativeTab(ResourceId.of("mymod", "main"))
        .build();

RegistryService.INSTANCE.registerFluid(coolantId, settings);
```

## FluidSettings Reference

`com.reveltechnologies.revel_lib.api.fluid.FluidSettings` defines the textures, physics, lighting, and auto-registration flags for a fluid. Construct it with `FluidSettings.builder(ResourceId stillTexture, ResourceId flowingTexture)` (both textures must be non-null).

| Builder Method | Default | Description |
| :--- | :--- | :--- |
| `tintColorRgb(int tintColorRgb)` | `0xFFFFFF` | RGB tint color, masked to `0xFFFFFF`. |
| `density(int density)` | `1000` | Fluid density value (default matches water-like scale). |
| `viscosity(int viscosity)` | `1000` | Fluid viscosity value. |
| `temperatureKelvin(int temperatureKelvin)` | `300` | Temperature in Kelvin. |
| `lightLevel(int lightLevel)` | `0` | Light emitted by the fluid. Throws `IllegalArgumentException` if outside `[0, 15]`. |
| `slopeFindDistance(int slopeFindDistance)` | `4` | Distance the fluid searches for a downward slope. |
| `levelDecreasePerBlock(int levelDecreasePerBlock)` | `1` | Fluid level drop per horizontal block traveled. |
| `tickRate(int tickRate)` | `5` | Ticks between flow updates. |
| `gaseous(boolean gaseous)` | `false` | Marks the fluid as gaseous. |
| `registerBucket(boolean registerBucket)` | `true` | Automatically registers a bucket item for the fluid. |
| `registerBlock(boolean registerBlock)` | `true` | Automatically registers a fluid block in the world. |
| `creativeTab(ResourceId creativeTab)` | `null` | Creative tab ID where the fluid's bucket is placed. |
| `build()` | — | Produces an immutable `FluidSettings` instance. |

All builder options have matching record-style accessor methods on `FluidSettings` (`stillTexture()`, `flowingTexture()`, `tintColorRgb()`, `density()`, `viscosity()`, `temperatureKelvin()`, `lightLevel()`, `slopeFindDistance()`, `levelDecreasePerBlock()`, `tickRate()`, `gaseous()`, `registerBucket()`, `registerBlock()`, `creativeTab()`).

## FluidStackData Reference

`com.reveltechnologies.revel_lib.api.fluid.FluidStackData` is an immutable record representing a fluid ID, an amount in millibuckets (`amountMb`), and an optional `DataTag`:

```java
public record FluidStackData(ResourceId fluidId, int amountMb, DataTag data)
```

In its compact constructor:

- `fluidId` must be non-null.
- `amountMb` must be `>= 0` (otherwise throws `IllegalArgumentException`).
- `data` defaults to a new empty `DataTag()` if passed as `null`.

| Member | Description |
| :--- | :--- |
| `FluidStackData.EMPTY` | Constant empty stack (`minecraft:empty`, `0` mB, empty `DataTag`). |
| `FluidStackData.of(ResourceId fluidId, int amountMb)` | Creates a stack with an empty `DataTag`. |
| `boolean isEmpty()` | Returns `true` if `amountMb <= 0` or `fluidId` equals `minecraft:empty`. |
| `FluidStackData withAmount(int newAmountMb)` | Returns `EMPTY` if `newAmountMb <= 0`; otherwise returns a copy with `data.copy()`. |
| `FluidStackData withData(DataTag newData)` | Returns a new stack with the same `fluidId` and `amountMb` and the given `newData`. |

## FluidStorage Reference

`com.reveltechnologies.revel_lib.api.fluid.FluidStorage` is the standard sided capability interface for fluid containers (`FluidStorage.CAPABILITY_ID` = `ResourceId.of("revel_lib", "fluid_storage")`). See [Capabilities & Wires](Capabilities-and-Wires) for exposing and querying capabilities.

| Method | Default | Description |
| :--- | :--- | :--- |
| `FluidStackData getFluid()` | Required | Returns the fluid currently stored (never return `null`; use `FluidStackData.EMPTY`). |
| `int getCapacityMb()` | Required | Maximum tank capacity in millibuckets. |
| `int fill(FluidStackData resource, boolean simulate)` | Required | Inserts up to `resource.amountMb()` and returns the amount accepted. When `simulate` is `true`, do not modify state. |
| `FluidStackData drain(int maxDrainMb, boolean simulate)` | Required | Extracts up to `maxDrainMb` and returns the drained stack. When `simulate` is `true`, do not modify state. |
| `boolean canFill()` | `true` | Returns whether external callers may fill this storage. |
| `boolean canDrain()` | `true` | Returns whether external callers may drain this storage. |
| `float getFillRatio()` | Computed | Returns `getFluid().amountMb() / (float) getCapacityMb()` clamped to `[0.0f, 1.0f]`, or `0.0f` if capacity is `<= 0`. |

## Kinetic Capabilities

Revel Lib defines lightweight compatibility interfaces for rotational kinetic power in `com.reveltechnologies.revel_lib.api.compat`.

### KineticInput

Capability ID: `KineticInput.CAPABILITY_ID` = `ResourceId.of("revel_lib", "kinetic_input")`.

| Method | Default | Description |
| :--- | :--- | :--- |
| `float getStressImpact()` | Required | Stress units consumed per RPM. |
| `float getInputRpm()` | Required | Current input rotational speed in RPM. |
| `void onKineticTick(float rpm, float availableStress)` | Required | Receives the active RPM and available stress on a kinetic tick. |
| `Direction getAxisDirection()` | Required | Axis direction along which the shaft/gear aligns. |
| `boolean isCogwheel()` | `true` | Whether this input acts as a cogwheel. |
| `boolean isLargeCogwheel()` | `false` | Whether this input acts as a large cogwheel. |

### KineticOutput

Capability ID: `KineticOutput.CAPABILITY_ID` = `ResourceId.of("revel_lib", "kinetic_output")`.

| Method | Default | Description |
| :--- | :--- | :--- |
| `float getGeneratedRpm()` | Required | Rotational speed produced in RPM. |
| `float getStressCapacity()` | Required | Stress units provided per RPM. |
| `Direction getAxisDirection()` | Required | Axis direction along which the output shaft/gear aligns. |
| `boolean isCogwheel()` | `true` | Whether this output acts as a cogwheel. |
| `boolean isLargeCogwheel()` | `false` | Whether this output acts as a large cogwheel. |

## RecipeViewerInfoSpec Reference

`com.reveltechnologies.revel_lib.api.compat.RecipeViewerInfoSpec` describes informational pages and display examples for recipe viewers (such as JEI/REI/EMI adapters). Register it via `RegistryService.INSTANCE.registerRecipeViewerInfo(spec)`.

Construct an instance with `RecipeViewerInfoSpec.builder(ResourceId id)` (`id` must be non-null):

| Builder Method | Default | Description |
| :--- | :--- | :--- |
| `addTarget(ResourceId itemId)` | Empty list | Adds a target item ID that this info entry applies to. |
| `addTargets(Iterable<ResourceId> itemIds)` | Empty list | Adds multiple target item IDs. |
| `workstation(ResourceId workstation)` | `null` | Optional workstation item/block ID associated with the entry. |
| `titleKey(String titleKey)` | `null` | Optional translation key for the info page title. |
| `addDescriptionKey(String descriptionKey)` | Empty list | Appends a translation key for a description paragraph/line. |
| `addExample(DynamicRecipeHandler.DisplayExample example)` | Empty list | Appends a `DisplayExample(id, inputs, output, indicatorKey)` preview. |
| `build()` | — | Produces an immutable `RecipeViewerInfoSpec` instance. |

Accessors: `id()`, `targetItems()`, `workstation()`, `titleKey()`, `descriptionKeys()`, and `examples()`.

## Practical Recipes

### Simple Fluid Tank Block Entity

```java
import com.reveltechnologies.revel_lib.api.Direction;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.blockentity.BlockEntityInstance;
import com.reveltechnologies.revel_lib.api.fluid.FluidStackData;
import com.reveltechnologies.revel_lib.api.fluid.FluidStorage;

public class TankBlockEntity implements BlockEntityInstance, FluidStorage {
    private static final int CAPACITY_MB = 4000;
    private FluidStackData fluid = FluidStackData.EMPTY;

    @Override
    public FluidStackData getFluid() {
        return fluid;
    }

    @Override
    public int getCapacityMb() {
        return CAPACITY_MB;
    }

    @Override
    public int fill(FluidStackData resource, boolean simulate) {
        if (resource == null || resource.isEmpty()) {
            return 0;
        }
        if (!fluid.isEmpty() && !fluid.fluidId().equals(resource.fluidId())) {
            return 0;
        }
        int space = CAPACITY_MB - fluid.amountMb();
        int accepted = Math.min(space, resource.amountMb());
        if (!simulate && accepted > 0) {
            fluid = new FluidStackData(resource.fluidId(), fluid.amountMb() + accepted, resource.data().copy());
        }
        return accepted;
    }

    @Override
    public FluidStackData drain(int maxDrainMb, boolean simulate) {
        if (fluid.isEmpty() || maxDrainMb <= 0) {
            return FluidStackData.EMPTY;
        }
        int drained = Math.min(fluid.amountMb(), maxDrainMb);
        FluidStackData result = fluid.withAmount(drained);
        if (!simulate) {
            fluid = fluid.withAmount(fluid.amountMb() - drained);
        }
        return result;
    }

    @Override
    @SuppressWarnings("unchecked")
    public <T> T getCapability(ResourceId capabilityId, Direction side) {
        if (FluidStorage.CAPABILITY_ID.equals(capabilityId)) {
            return (T) this;
        }
        return null;
    }
}
```

### Registering Recipe Viewer Info

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.compat.RecipeViewerInfoSpec;
import com.reveltechnologies.revel_lib.api.item.ItemStackData;
import com.reveltechnologies.revel_lib.api.resource.DynamicRecipeHandler;

import java.util.List;

RecipeViewerInfoSpec info = RecipeViewerInfoSpec.builder(ResourceId.of("mymod", "coolant_info"))
        .addTarget(ResourceId.of("mymod", "coolant_bucket"))
        .workstation(ResourceId.of("mymod", "fluid_tank"))
        .titleKey("info.mymod.coolant.title")
        .addDescriptionKey("info.mymod.coolant.desc_1")
        .addExample(new DynamicRecipeHandler.DisplayExample(
                ResourceId.of("mymod", "coolant_example"),
                List.of(ItemStackData.of(ResourceId.minecraft("water_bucket"), 1)),
                ItemStackData.of(ResourceId.of("mymod", "coolant_bucket"), 1),
                "info.mymod.coolant.indicator"
        ))
        .build();

RegistryService.INSTANCE.registerRecipeViewerInfo(info);
```

## Common Pitfalls & Tips

- **Validate `lightLevel` range.** `FluidSettings.Builder#lightLevel(int)` throws an `IllegalArgumentException` if outside `[0, 15]`.
- **Honor the `simulate` flag in `FluidStorage`.** Callers regularly simulate `fill` and `drain` to check capacity before committing a transfer. Never mutate internal state when `simulate` is `true`.
- **Never return `null` from `getFluid()` or `drain(...)`.** Always return `FluidStackData.EMPTY` instead.
- **Avoid negative amounts in `FluidStackData`.** The constructor throws `IllegalArgumentException` if `amountMb < 0`. Use `withAmount(0)` to safely convert to `FluidStackData.EMPTY`.
- **Copy `DataTag` when storing incoming stacks.** `FluidStackData#withAmount` copies `data` automatically, but if you build a new `FluidStackData` directly from a caller's stack, call `resource.data().copy()` to avoid aliasing bugs.

---

**Previous:** [Capabilities & Wires](Capabilities-and-Wires) | **Next:** [Entities & Villagers](Entities-and-Villagers)
