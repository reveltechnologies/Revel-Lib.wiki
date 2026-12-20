[← Back to Wiki Home](Home)

# World & Raycasting

`WorldAccess` provides a loader-agnostic view of the world for block entities, events, block/item behaviors, and screens. Together with `PlayerAccess`, entity/damage records, and raycasting helpers, the `com.reveltechnologies.revel_lib.api.world` package lets common code inspect, mutate, and trace through the world without touching loader-specific classes.

## On This Page

- [Quick Start](#quick-start)
- [WorldAccess Queries](#worldaccess-queries)
- [WorldAccess Mutations and Effects](#worldaccess-mutations-and-effects)
- [Entities, Players, and World Data on WorldAccess](#entities-players-and-world-data-on-worldaccess)
- [Raycasting and Clearance Checks](#raycasting-and-clearance-checks)
- [PlayerAccess](#playeraccess)
- [Value Types and Constants](#value-types-and-constants)
- [Practical Recipes](#practical-recipes)
- [Common Pitfalls and Tips](#common-pitfalls-and-tips)

## Quick Start

```java
import com.reveltechnologies.revel_lib.api.BlockPos;
import com.reveltechnologies.revel_lib.api.Direction;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.world.RayFilter;
import com.reveltechnologies.revel_lib.api.world.RayHitResult;
import com.reveltechnologies.revel_lib.api.world.WorldAccess;

public final class SolarCheck {
    public static void inspectSky(WorldAccess world, BlockPos pos) {
        if (world.isClientSide() || !world.isDay()) {
            return;
        }
        boolean clearUp = world.isDirectionClear(pos, Direction.UP, 320, RayFilter.SOLID);
        if (clearUp) {
            world.playSound(pos, ResourceId.minecraft("block.note_block.chime"), 0.8f, 1.2f);
            return;
        }
        RayHitResult hit = world.raycastFromBlock(pos, -90.0f, 0.0f, 64.0, RayFilter.OPAQUE);
        if (hit.hit()) {
            ResourceId blockingId = hit.blockId();
            // Handle obstruction at hit.blockPos()
        }
    }
}
```

## WorldAccess Queries

Interface: `com.reveltechnologies.revel_lib.api.world.WorldAccess`

### Time, Weather, and Dimension

| Method | Return Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `isClientSide()` | `boolean` | — | `true` on client, `false` on logical server. |
| `getGameTime()` | `long` | — | Total world ticks elapsed. |
| `getDayTime()` | `long` | — | Current time of day in ticks. |
| `isDay()` | `boolean` | — | Whether the world is currently in daytime. |
| `isNight()` | `boolean` | — | Whether the world is currently in nighttime. |
| `isRaining()` | `boolean` | — | Whether it is currently raining. |
| `isThundering()` | `boolean` | — | Whether it is currently thundering. |
| `getSunAngle()` | `float` | — | Sun angle in degrees. |
| `dimensionId()` | `ResourceId` | `minecraft:overworld` | ID of this world's dimension. |
| `biomeId(BlockPos pos)` | `ResourceId` | `minecraft:plains` | ID of the biome at `pos`. |
| `isLoaded(BlockPos pos)` | `boolean` | `true` | Whether the position/chunk is currently loaded. |

### Light, Redstone, Blocks, and Capabilities

| Method | Return Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `canSeeSky(BlockPos pos)` | `boolean` | — | Whether `pos` has direct sky access. |
| `getSkyLight(BlockPos pos)` | `int` | — | Sky light level at `pos`. |
| `getBlockLight(BlockPos pos)` | `int` | — | Block light level at `pos`. |
| `getRedstoneSignal(BlockPos pos)` | `int` | — | Incoming redstone signal at `pos`. |
| `getRedstoneSignal(BlockPos pos, Direction side)` | `int` | Calls `getRedstoneSignal(pos.relative(side))` | Redstone signal from the neighbor in `side`. |
| `getBlockId(BlockPos pos)` | `ResourceId` | — | Block ID at `pos`. |
| `isAir(BlockPos pos)` | `boolean` | — | Whether the block at `pos` is air. |
| `isBlockSolid(BlockPos pos)` | `boolean` | — | Whether the block at `pos` is solid. |
| `isBlockOpaque(BlockPos pos)` | `boolean` | — | Whether the block at `pos` is opaque. |
| `isBlockRegistered(ResourceId blockId)` | `boolean` | `false` | Whether `blockId` is registered on this platform. |
| `getBlockState(BlockPos pos)` | `BlockStateSnapshot` | Empty snapshot (`Map.of()`) | Snapshot of block state properties at `pos`. |
| `getBlockEntity(BlockPos pos)` | `Optional<BlockEntityInstance>` | — | Block entity at `pos`, if present. |
| `getCapability(BlockPos pos, ResourceId capabilityId, Direction side)` | `Optional<T>` | — | Queries a sided capability on the block entity at `pos`. |
| `findConnectedBlocks(BlockPos start, Predicate<ResourceId> blockFilter, int maxNodes)` | `Set<BlockPos>` | — | Traverses connected blocks matching `blockFilter`, bounded by `maxNodes`. |

### Recipe, Fuel, and Armor Lookups

| Method | Return Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `findSmeltingRecipe(ResourceId inputItemId)` | `Optional<SmeltingRecipeResult>` | `Optional.empty()` | Looks up a smelting recipe for `inputItemId`. |
| `getFuelBurnTime(ResourceId itemId)` | `int` | `0` | Furnace burn time in ticks for `itemId`. |
| `getArmorSlot(ResourceId itemId)` | `Optional<EquipmentSlot>` | `Optional.empty()` | Returns the armor `EquipmentSlot` if `itemId` is wearable armor. |

## WorldAccess Mutations and Effects

| Method | Return Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `setBlock(BlockPos pos, ResourceId blockId)` | `void` | — | Replaces the block at `pos`. |
| `removeBlock(BlockPos pos)` | `void` | `setBlock(pos, minecraft:air)` | Removes the block at `pos` by replacing it with air. |
| `setBlockStateProperty(BlockPos pos, BlockStateProperty<T> property, T value)` | `void` | Throws `UnsupportedOperationException` | Updates a single `BlockStateProperty` on the block at `pos`. |
| `markDirty(BlockPos pos)` | `void` | — | Marks the block entity at `pos` as needing save. |
| `updateComparatorOutput(BlockPos pos)` | `void` | Calls `markDirty(pos)` | Updates comparator output for the block at `pos`. |
| `syncBlockEntity(BlockPos pos)` | `void` | — | Syncs block entity data to tracking clients. |
| `playSound(BlockPos pos, ResourceId soundId, float volume, float pitch)` | `void` | — | Plays a sound at `pos`. |
| `spawnParticle(ResourceId particleId, double x, double y, double z, double vx, double vy, double vz)` | `void` | — | Spawns a particle with position and velocity. |
| `spawnBeamEffect(Vec3 from, Vec3 to, BeamEffectSpec spec)` | `void` | No-op | Renders/spawns a beam visual between `from` and `to`. |
| `triggerWorldEffect(ResourceId effectId, BlockPos pos, boolean visualOnly)` | `void` | No-op | Triggers a named world effect (see `WorldEvents`). |
| `explode(BlockPos pos, float power, boolean causesFire, boolean breaksBlocks)` | `void` | No-op | Creates an explosion at `pos`. |
| `dropItem(Vec3 position, ItemStackData stack)` | `void` | No-op | Drops an item stack in the world at `position`. |
| `openScreen(ResourceId screenId, BlockPos pos)` | `void` | No-op | Opens a registered screen associated with `pos`. |
| `scheduleTick(BlockPos pos, int delayTicks, Runnable task)` | `void` | No-op | Schedules a delayed callback tied to `pos`. |

## Entities, Players, and World Data on WorldAccess

| Method | Return Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `findLivingEntities(Vec3 min, Vec3 max)` | `List<EntitySnapshot>` | `List.of()` | Finds living entities inside the axis-aligned box `[min, max]`. |
| `spawnEntity(ResourceId entityType, Vec3 position, DataTag nbt)` | `Optional<EntitySnapshot>` | `Optional.empty()` | Spawns an entity at `position` with optional `DataTag` data. |
| `damageEntity(int entityId, DamageSpec spec)` | `boolean` | `false` | Applies damage described by `DamageSpec` to `entityId`. |
| `applyStatusEffect(int entityId, StatusEffectSpec effect)` | `boolean` | `false` | Applies a status effect to `entityId`. |
| `setEntityVelocity(int entityId, Vec3 velocity)` | `void` | No-op | Sets the velocity vector of `entityId`. |
| `getNearestPlayer(Vec3 position, double maxDistance)` | `Optional<PlayerAccess>` | `Optional.empty()` | Returns the closest player within `maxDistance`. |
| `findPlayers(Vec3 min, Vec3 max)` | `List<PlayerAccess>` | `List.of()` | Returns players inside `[min, max]`. |
| `getPlayerByUuid(UUID uuid)` | `Optional<PlayerAccess>` | `Optional.empty()` | Looks up a player by `UUID`. |
| `getWorldData(ResourceId id)` | `DataTag` | `new DataTag()` | Reads persisted world-scoped data stored under `id`. |
| `saveWorldData(ResourceId id, DataTag data)` | `void` | No-op | Saves world-scoped data under `id`. |

## Raycasting and Clearance Checks

### `WorldAccess` Raycasting Methods

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `raycast(Vec3 origin, Vec3 direction, double maxDistance, RayFilter filter)` | `RayHitResult` | Casts a ray from `origin` along `direction` up to `maxDistance`, stopping according to `filter`. |
| `raycastFromBlock(BlockPos pos, float pitchDegrees, float yawDegrees, double maxDistance, RayFilter filter)` | `RayHitResult` | Default helper: computes `dir = Vec3.fromAngles(pitchDegrees, yawDegrees).normalize()` and starts at `Vec3.blockCenter(pos).add(dir.scale(0.55))` so the source block itself is skipped. |
| `isRayClear(Vec3 origin, Vec3 direction, double maxDistance, RayFilter filter)` | `boolean` | Default helper returning `!raycast(origin, direction, maxDistance, filter).hit()`. |
| `isAngleClear(BlockPos pos, float pitchDegrees, float yawDegrees, double maxDistance, RayFilter filter)` | `boolean` | Default helper returning `!raycastFromBlock(pos, pitchDegrees, yawDegrees, maxDistance, filter).hit()`. |
| `isDirectionClear(BlockPos pos, Direction direction, int maxDistance, RayFilter filter)` | `boolean` | Default helper: casts along `Vec3.fromDirection(direction)` starting `0.55` blocks out from `Vec3.blockCenter(pos)` and returns `true` when nothing is hit. |

### `RayFilter`

Enum: `com.reveltechnologies.revel_lib.api.world.RayFilter`

| Constant | Description |
| :--- | :--- |
| `SOLID` | Stops on solid collision shapes. |
| `OPAQUE` | Stops on opaque/light-blocking blocks. |
| `NON_AIR` | Stops on any non-air block. |
| `FLUIDS` | Stops on fluids as well as solid blocks. |

### `RayHitResult`

Record: `com.reveltechnologies.revel_lib.api.world.RayHitResult`

| Component | Type | Notes |
| :--- | :--- | :--- |
| `hit` | `boolean` | `true` if the ray struck a block matching the filter. |
| `blockPos` | `BlockPos` | Position of the hit block (`null` on miss). |
| `blockId` | `ResourceId` | Block ID of the hit block (`null` on miss). |
| `hitFace` | `Direction` | Face struck by the ray (`null` on miss). |
| `hitLocation` | `Vec3` | Non-null exact hit coordinates (or ray end on miss). |
| `distance` | `double` | Distance from ray origin to `hitLocation`. |

Static factory methods:
- `RayHitResult.miss(Vec3 endLocation, double distance)`
- `RayHitResult.hit(BlockPos blockPos, ResourceId blockId, Direction hitFace, Vec3 hitLocation, double distance)`

## PlayerAccess

Interface: `com.reveltechnologies.revel_lib.api.world.PlayerAccess`

| Method | Return Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `uuid()` | `UUID` | — | Unique player ID. |
| `name()` | `String` | — | Player display/account name. |
| `position()` | `Vec3` | — | Player feet position. |
| `eyePosition()` | `Vec3` | — | Player eye position. |
| `lookVector()` | `Vec3` | — | Normalized look direction vector. |
| `isSneaking()` | `boolean` | — | Whether the player is sneaking. |
| `isCreative()` | `boolean` | — | Whether the player is in creative mode. |
| `isSpectator()` | `boolean` | — | Whether the player is in spectator mode. |
| `health()` | `float` | — | Current health points. |
| `maxHealth()` | `float` | — | Maximum health points. |
| `foodLevel()` | `int` | — | Current food/hunger level. |
| `experienceLevel()` | `int` | — | Current XP level. |
| `dimensionId()` | `ResourceId` | — | Dimension the player is currently in. |
| `mainHand()` | `ItemStackData` | — | Item stack in the main hand. |
| `offHand()` | `ItemStackData` | — | Item stack in the off-hand. |
| `equipment(EquipmentSlot slot)` | `ItemStackData` | — | Item stack in the given `EquipmentSlot`. |
| `giveItem(ItemStackData stack)` | `boolean` | — | Inserts/gives an item stack to the player; returns whether it succeeded. |
| `sendMessage(String text)` | `void` | — | Sends a chat message to the player. |
| `sendActionBar(String text)` | `void` | — | Displays text on the player's action bar. |
| `addEffect(StatusEffectSpec effect)` | `void` | — | Applies a status effect to the player. |
| `removeEffect(ResourceId effectId)` | `void` | — | Removes the specified status effect from the player. |
| `teleport(ResourceId dimensionId, Vec3 target)` | `void` | — | Teleports the player to `target` in `dimensionId`. |
| `hasPermission(int level)` | `boolean` | — | Checks whether the player has operator permission `level`. |
| `persistentData()` | `DataTag` | `new DataTag()` | Returns a `DataTag` for player-scoped custom data. |

## Value Types and Constants

### `EntitySnapshot`

Record: `EntitySnapshot(int entityId, ResourceId entityType, Vec3 position, Vec3 boundingCenter, boolean isPlayer)`

- `entityType`, `position`, and `boundingCenter` are validated non-null.

### `DamageSpec`

Record: `DamageSpec(ResourceId damageType, float amount, Integer hurtTintRgb, boolean bypassArmor)`

Validation rules:
- `damageType` must be non-null.
- `amount` must be `>= 0` (otherwise throws `IllegalArgumentException`).
- When `hurtTintRgb` is non-null, it is masked to 24-bit RGB (`hurtTintRgb & 0xFFFFFF`).

Builder API:

```java
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.world.DamageSpec;

DamageSpec spec = DamageSpec.builder(ResourceId.minecraft("magic"), 6.0f)
        .hurtTintRgb(0x38BDF8)
        .bypassArmor(true)
        .build();
```

| Builder Method | Return Type | Default |
| :--- | :--- | :--- |
| `DamageSpec.builder(ResourceId damageType, float amount)` | `Builder` | — |
| `hurtTintRgb(Integer hurtTintRgb)` | `Builder` | `null` |
| `bypassArmor(boolean bypassArmor)` | `Builder` | `false` |
| `build()` | `DamageSpec` | — |

### `SmeltingRecipeResult`

Record: `SmeltingRecipeResult(ResourceId outputItemId, int outputCount, int cookingTimeTicks, float experience)`

Validation rules:
- `outputItemId` must be non-null.
- `outputCount` must be `> 0`.
- `cookingTimeTicks` must be `> 0`.

### `WorldEvents`

Final utility class: `com.reveltechnologies.revel_lib.api.world.WorldEvents`

| Constant | Value |
| :--- | :--- |
| `LIGHTNING_STRIKE` | `ResourceId.minecraft("lightning_strike")` |
| `POI_LIGHTNING_ROD` | `ResourceId.minecraft("lightning_rod")` |

## Practical Recipes

### Damaging Nearby Living Entities in a Box

```java
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.Vec3;
import com.reveltechnologies.revel_lib.api.world.DamageSpec;
import com.reveltechnologies.revel_lib.api.world.EntitySnapshot;
import com.reveltechnologies.revel_lib.api.world.WorldAccess;

Vec3 min = new Vec3(-4, 60, -4);
Vec3 max = new Vec3(4, 68, 4);
DamageSpec zap = DamageSpec.builder(ResourceId.minecraft("lightning_bolt"), 4.0f)
        .hurtTintRgb(0x7DD3FC)
        .build();

for (EntitySnapshot entity : world.findLivingEntities(min, max)) {
    if (!entity.isPlayer()) {
        world.damageEntity(entity.entityId(), zap);
    }
}
```

### Checking Line of Sight From a Block Angle

```java
import com.reveltechnologies.revel_lib.api.BlockPos;
import com.reveltechnologies.revel_lib.api.world.RayFilter;
import com.reveltechnologies.revel_lib.api.world.WorldAccess;

// True if nothing opaque blocks a 64-block ray pitched up 45° facing yaw 0°
boolean clear = world.isAngleClear(pos, -45.0f, 0.0f, 64.0, RayFilter.OPAQUE);
```

### Triggering a Visual Lightning Strike

```java
import com.reveltechnologies.revel_lib.api.BlockPos;
import com.reveltechnologies.revel_lib.api.world.WorldAccess;
import com.reveltechnologies.revel_lib.api.world.WorldEvents;

world.triggerWorldEffect(WorldEvents.LIGHTNING_STRIKE, pos, true);
```

## Common Pitfalls and Tips

- **Check `hit.hit()` before reading `blockPos`, `blockId`, or `hitFace`.** On a miss (`RayHitResult.miss(...)`), those three components are `null`; only `hitLocation` is guaranteed non-null.
- **Keep `isLoaded(pos)` in mind before querying distant coordinates.** Some platform adapters default `isLoaded` to `true`, while real world implementations let you avoid forcing chunk loads.
- **Remember default no-op methods on `WorldAccess`.** Methods such as `explode`, `dropItem`, `triggerWorldEffect`, `scheduleTick`, `saveWorldData`, and `spawnBeamEffect` have safe default no-ops, and `setBlockStateProperty` throws `UnsupportedOperationException` if a platform adapter has not implemented it yet.
- **Always call `markDirty(pos)` (or `updateComparatorOutput(pos)`) after changing block entity state.** Call `syncBlockEntity(pos)` as well when the change must be pushed to tracking clients.
- **`raycastFromBlock` and `isDirectionClear` already offset the origin by `0.55` blocks.** This prevents the ray from immediately colliding with the block at `pos`.

---

**Previous:** [Events](Events) | **Next:** [UI & Screens](UI-and-Screens)
