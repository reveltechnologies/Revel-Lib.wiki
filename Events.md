[← Back to Wiki Home](Home)

# Events

Revel Lib provides a loader-agnostic, typed event bus (`EventBus.INSTANCE`) for subscribing to and posting gameplay, lifecycle, tick, world, block, entity, player, and loot table events from common mod code. All event types live in `com.reveltechnologies.revel_lib.api.event`.

## On This Page

- [Quick Start](#quick-start)
- [Core EventBus API](#core-eventbus-api)
- [CancellableEvent and EventResult](#cancellableevent-and-eventresult)
- [Event Overview](#event-overview)
- [Block Events](#block-events)
- [Entity and Living Events](#entity-and-living-events)
- [Player Events](#player-events)
- [World and Chunk Events](#world-and-chunk-events)
- [Tick and Lifecycle Events](#tick-and-lifecycle-events)
- [Loot Table Events](#loot-table-events)
- [Practical Recipes](#practical-recipes)
- [Common Pitfalls and Tips](#common-pitfalls-and-tips)

## Quick Start

Subscribe to an event through `EventBus.INSTANCE.subscribe(...)` and keep the returned `EventSubscription` if you need to unregister the listener later.

```java
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.event.BlockBreakEvent;
import com.reveltechnologies.revel_lib.api.event.EventBus;
import com.reveltechnologies.revel_lib.api.event.EventSubscription;

public final class ModEvents {
    private static final ResourceId PROTECTED_BLOCK = ResourceId.of("examplemod", "vault_casing");

    public static EventSubscription register() {
        return EventBus.INSTANCE.subscribe(BlockBreakEvent.class, event -> {
            if (event.blockId().equals(PROTECTED_BLOCK)) {
                event.cancel();
            }
        });
    }
}
```

## Core EventBus API

Package: `com.reveltechnologies.revel_lib.api.event`

### `EventBus`

`EventBus` is loaded via `java.util.ServiceLoader`. If no platform implementation is registered, `EventBus.INSTANCE` falls back to `EventBus.InMemoryEventBus`.

| Member | Signature | Description |
| :--- | :--- | :--- |
| `INSTANCE` | `EventBus` | Global event bus instance resolved via `ServiceLoader`, defaulting to `InMemoryEventBus`. |
| `subscribe` | `<T> EventSubscription subscribe(Class<T> eventType, Consumer<T> listener)` | Registers a listener for the exact `eventType` class and returns an `EventSubscription` handle. |
| `post` | `<T> T post(T event)` | Dispatches `event` to listeners registered for `event.getClass()` and returns the same `event` instance. |

> [!NOTE]
> `EventBus.InMemoryEventBus` stores listeners in a `ConcurrentHashMap<Class<?>, CopyOnWriteArrayList<Consumer<?>>>`, rejects `null` arguments with `Objects.requireNonNull`, and dispatches only to listeners registered for the **exact** runtime class `event.getClass()` (not superclasses or interfaces).

### `EventSubscription`

A `@FunctionalInterface` returned by `EventBus.subscribe(...)`.

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `unsubscribe()` | `void` | Removes the registered listener from the bus. |

## CancellableEvent and EventResult

### `CancellableEvent`

Abstract base class extended by events that listeners can cancel (`BlockBreakEvent`, `BlockInteractEvent`, `BlockPlaceEvent`, `EntitySpawnEvent`, `LivingDamageEvent`, `LivingDeathEvent`).

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `isCancelled()` | `boolean` | Returns `true` if the event has been cancelled. |
| `setCancelled(boolean cancelled)` | `void` | Explicitly sets the cancelled state. |
| `cancel()` | `void` | Marks the event as cancelled (`cancelled = true`). |

### `EventResult`

Enum representing generic tri-state hook outcomes.

| Constant | Description |
| :--- | :--- |
| `PASS` | Take no special action; let normal processing or other listeners continue. |
| `ALLOW` | Explicitly allow the action. |
| `CANCEL` | Cancel/deny the action. |

## Event Overview

| Event | Kind | Cancellable | Summary |
| :--- | :--- | :--- | :--- |
| `BlockBreakEvent` | Class | Yes | Fired when a block is about to be broken; supports modifying XP drops. |
| `BlockInteractEvent` | Class | Yes | Fired when a player interacts with a block with a hand and held stack. |
| `BlockPlaceEvent` | Class | Yes | Fired when a block is about to be placed, replacing an existing block. |
| `ChunkLoadEvent` | Record | No | Fired when a chunk is loaded or unloaded (`loaded` flag). |
| `ClientTickEvent` | Record | No | Fired at `START` and `END` of each client tick with a tick counter. |
| `EntitySpawnEvent` | Class | Yes | Fired when an entity is about to spawn in a world. |
| `LivingDamageEvent` | Class | Yes | Fired when a living entity takes damage; supports modifying damage `amount`. |
| `LivingDeathEvent` | Class | Yes | Fired when a living entity dies from a damage type. |
| `LootTableModifyEvent` | Class | No | Fired to append custom `LootDropEntry` entries to a loot table. |
| `PlayerEvent` | Record | No | Fired for player lifecycle events (`JOIN`, `LEAVE`, `RESPAWN`, `CHANGED_DIMENSION`, `DEATH`). |
| `ServerLifecycleEvent` | Record | No | Fired during server startup and shutdown phases. |
| `ServerTickEvent` | Record | No | Fired at `START` and `END` of each server tick with a tick counter. |
| `WorldTickEvent` | Record | No | Fired at `START` and `END` of each world tick for a `WorldAccess`. |

## Block Events

All three block events extend `CancellableEvent` and accept a nullable `PlayerAccess player`.

### `BlockBreakEvent`

Constructor: `BlockBreakEvent(WorldAccess world, PlayerAccess player, BlockPos pos, ResourceId blockId, int experienceToDrop)`

| Accessor / Mutator | Type | Notes |
| :--- | :--- | :--- |
| `world()` | `WorldAccess` | Non-null world where the break occurs. |
| `player()` | `PlayerAccess` | Player breaking the block (may be `null`). |
| `pos()` | `BlockPos` | Non-null block position. |
| `blockId()` | `ResourceId` | Non-null ID of the block being broken. |
| `experienceToDrop()` | `int` | Clamped to `>= 0` in the constructor and setter. |
| `setExperienceToDrop(int experienceToDrop)` | `void` | Updates XP drop amount (clamped with `Math.max(0, ...)`). |

### `BlockInteractEvent`

Constructor: `BlockInteractEvent(WorldAccess world, PlayerAccess player, BlockPos pos, Direction face, ResourceId blockId, ItemStackData heldItem, boolean mainHand)`

| Accessor | Type | Notes |
| :--- | :--- | :--- |
| `world()` | `WorldAccess` | Non-null world where the interaction occurs. |
| `player()` | `PlayerAccess` | Interacting player (may be `null`). |
| `pos()` | `BlockPos` | Non-null target block position. |
| `face()` | `Direction` | Clicked block face (may be `null`). |
| `blockId()` | `ResourceId` | Non-null ID of the interacted block. |
| `heldItem()` | `ItemStackData` | Defaults to `ItemStackData.EMPTY` if `null` is passed. |
| `mainHand()` | `boolean` | `true` for main hand, `false` for off-hand. |

### `BlockPlaceEvent`

Constructor: `BlockPlaceEvent(WorldAccess world, PlayerAccess player, BlockPos pos, ResourceId placedBlockId, ResourceId replacedBlockId)`

| Accessor | Type | Notes |
| :--- | :--- | :--- |
| `world()` | `WorldAccess` | Non-null world where the placement occurs. |
| `player()` | `PlayerAccess` | Placing player (may be `null`). |
| `pos()` | `BlockPos` | Non-null placement position. |
| `placedBlockId()` | `ResourceId` | Non-null ID of the block being placed. |
| `replacedBlockId()` | `ResourceId` | Defaults to `ResourceId.minecraft("air")` if `null` is passed. |

## Entity and Living Events

All three events extend `CancellableEvent` and carry non-null `WorldAccess` and `EntitySnapshot` values.

### `EntitySpawnEvent`

Constructor: `EntitySpawnEvent(WorldAccess world, EntitySnapshot entity)`

| Accessor | Type | Notes |
| :--- | :--- | :--- |
| `world()` | `WorldAccess` | Non-null world. |
| `entity()` | `EntitySnapshot` | Non-null snapshot of the spawning entity. |

### `LivingDamageEvent`

Constructor: `LivingDamageEvent(WorldAccess world, EntitySnapshot entity, ResourceId damageType, float amount)`

| Accessor / Mutator | Type | Notes |
| :--- | :--- | :--- |
| `world()` | `WorldAccess` | Non-null world. |
| `entity()` | `EntitySnapshot` | Non-null snapshot of the damaged entity. |
| `damageType()` | `ResourceId` | Non-null damage type ID. |
| `amount()` | `float` | Clamped to `>= 0.0f` in the constructor and setter. |
| `setAmount(float amount)` | `void` | Replaces damage amount (clamped with `Math.max(0.0f, ...)`). |

### `LivingDeathEvent`

Constructor: `LivingDeathEvent(WorldAccess world, EntitySnapshot entity, ResourceId damageType)`

| Accessor | Type | Notes |
| :--- | :--- | :--- |
| `world()` | `WorldAccess` | Non-null world. |
| `entity()` | `EntitySnapshot` | Non-null snapshot of the entity that died. |
| `damageType()` | `ResourceId` | Non-null fatal damage type ID. |

## Player Events

### `PlayerEvent`

Record: `PlayerEvent(PlayerAccess player, Type type)` — both components are validated non-null.

Nested enum `PlayerEvent.Type`:

| Constant | Description |
| :--- | :--- |
| `JOIN` | Player joined the server. |
| `LEAVE` | Player left the server. |
| `RESPAWN` | Player respawned. |
| `CHANGED_DIMENSION` | Player moved to a different dimension. |
| `DEATH` | Player died. |

## World and Chunk Events

### `ChunkLoadEvent`

Record: `ChunkLoadEvent(WorldAccess world, int chunkX, int chunkZ, boolean loaded)`

| Component | Type | Notes |
| :--- | :--- | :--- |
| `world` | `WorldAccess` | Non-null world owning the chunk. |
| `chunkX` | `int` | Chunk X coordinate. |
| `chunkZ` | `int` | Chunk Z coordinate. |
| `loaded` | `boolean` | `true` when loaded, `false` when unloaded. |

## Tick and Lifecycle Events

All four types are immutable records with non-null `phase` (and non-null `world` on `WorldTickEvent`).

### `ClientTickEvent`

Record: `ClientTickEvent(Phase phase, long tickCount)`

- `ClientTickEvent.Phase`: `START`, `END`

### `ServerTickEvent`

Record: `ServerTickEvent(Phase phase, long tickCount)`

- `ServerTickEvent.Phase`: `START`, `END`

### `WorldTickEvent`

Record: `WorldTickEvent(WorldAccess world, Phase phase)`

- `WorldTickEvent.Phase`: `START`, `END`

### `ServerLifecycleEvent`

Record: `ServerLifecycleEvent(Phase phase)`

- `ServerLifecycleEvent.Phase`: `STARTING`, `STARTED`, `STOPPING`, `STOPPED`

## Loot Table Events

### `LootTableModifyEvent`

Constructor: `LootTableModifyEvent(ResourceId lootTableId)`

| Member | Signature | Description |
| :--- | :--- | :--- |
| `lootTableId()` | `ResourceId` | Non-null ID of the loot table being modified. |
| `addDrop` | `void addDrop(ResourceId itemId, int minCount, int maxCount, float chance)` | Appends a `LootDropEntry` with a `[minCount, maxCount]` range and drop probability. |
| `addDrop` | `void addDrop(ResourceId itemId, int count, float chance)` | Convenience overload calling `addDrop(itemId, count, count, chance)`. |
| `addedDrops()` | `List<LootDropEntry>` | Returns an unmodifiable view of all added drop entries. |

### `LootTableModifyEvent.LootDropEntry`

Record: `LootDropEntry(ResourceId itemId, int minCount, int maxCount, float chance)`

Validation rules enforced in the compact constructor:
- `itemId` must be non-null.
- `minCount >= 0` and `maxCount >= minCount` (otherwise throws `IllegalArgumentException`).
- `chance` must be in `[0.0f, 1.0f]` (otherwise throws `IllegalArgumentException`).

## Practical Recipes

### Modifying Incoming Damage

```java
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.event.EventBus;
import com.reveltechnologies.revel_lib.api.event.LivingDamageEvent;

EventBus.INSTANCE.subscribe(LivingDamageEvent.class, event -> {
    if (event.damageType().equals(ResourceId.minecraft("fall")) && event.entity().isPlayer()) {
        event.setAmount(event.amount() * 0.5f);
    }
});
```

### Adding Bonus Loot Drops

```java
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.event.EventBus;
import com.reveltechnologies.revel_lib.api.event.LootTableModifyEvent;

EventBus.INSTANCE.subscribe(LootTableModifyEvent.class, event -> {
    if (event.lootTableId().equals(ResourceId.minecraft("chests/simple_dungeon"))) {
        event.addDrop(ResourceId.of("examplemod", "relic_shard"), 1, 3, 0.25f);
    }
});
```

### Greeting Players on Join and Running Periodic Server Work

```java
import com.reveltechnologies.revel_lib.api.event.EventBus;
import com.reveltechnologies.revel_lib.api.event.PlayerEvent;
import com.reveltechnologies.revel_lib.api.event.ServerTickEvent;

EventBus.INSTANCE.subscribe(PlayerEvent.class, event -> {
    if (event.type() == PlayerEvent.Type.JOIN) {
        event.player().sendMessage("Welcome, " + event.player().name() + "!");
    }
});

EventBus.INSTANCE.subscribe(ServerTickEvent.class, event -> {
    if (event.phase() == ServerTickEvent.Phase.END && event.tickCount() % 20 == 0) {
        // Runs once per second at the end of a server tick
    }
});
```

### Posting a Custom Event

```java
import com.reveltechnologies.revel_lib.api.event.EventBus;

public record CustomMachineOverheatedEvent(String machineName, int heat) {}

CustomMachineOverheatedEvent result = EventBus.INSTANCE.post(
        new CustomMachineOverheatedEvent("Arc Smelter", 1200)
);
```

## Common Pitfalls and Tips

- **Check `event.player() != null` on block events.** `BlockBreakEvent`, `BlockInteractEvent`, and `BlockPlaceEvent` all allow `player` to be `null` (for example, automated or non-player actions).
- **Check `event.face() != null` on `BlockInteractEvent`.** The `face` field is not enforced non-null.
- **Always check tick `phase()`.** `ClientTickEvent`, `ServerTickEvent`, and `WorldTickEvent` fire twice per tick (`START` and `END`). Forgetting to filter on phase doubles execution frequency.
- **Check `world.isClientSide()` before server-only logic.** `WorldTickEvent` and block/entity events carry a `WorldAccess`; guard mutations or rewards appropriately.
- **Exact-class dispatch in `InMemoryEventBus`.** Subscribing to `CancellableEvent.class` will **not** receive `BlockBreakEvent` posts on the default bus. Always subscribe to the concrete event class.
- **Remember to unsubscribe temporary listeners.** Save the `EventSubscription` returned by `subscribe(...)` and call `unsubscribe()` when a screen, test, or subsystem shuts down.

---

**Previous:** [Effects, Potions & Enchantments](Effects-Potions-and-Enchantments) | **Next:** [World & Raycasting](World-and-Raycasting)
