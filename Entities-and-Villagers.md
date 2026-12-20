[← Back to Wiki Home](Home)

# Entities & Villagers

Revel Lib provides a cross-loader API for defining custom entities (dimensions, attributes, AI goals, natural spawns, spawn eggs, visuals, and behavior hooks) alongside custom villager professions and level-tiered trades. All definitions are registered through `RegistryService.INSTANCE` during mod initialization.

## On This Page

- [Quick Start](#quick-start)
- [EntitySettings Reference](#entitysettings-reference)
- [EntityAttributes Reference](#entityattributes-reference)
- [EntityCategory Reference](#entitycategory-reference)
- [EntityGoalSpec Reference](#entitygoalspec-reference)
- [EntitySpawnRule Reference](#entityspawnrule-reference)
- [EntityBehavior and EntityContext](#entitybehavior-and-entitycontext)
- [VillagerProfessionSpec Reference](#villagerprofessionspec-reference)
- [VillagerTradeSpec Reference](#villagertradespec-reference)
- [Practical Recipes](#practical-recipes)
- [Common Pitfalls and Tips](#common-pitfalls-and-tips)

---

## Quick Start

Register a custom monster with attributes, AI goals, a spawn egg, and a biome spawn rule:

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.entity.EntityAttributes;
import com.reveltechnologies.revel_lib.api.entity.EntityCategory;
import com.reveltechnologies.revel_lib.api.entity.EntityGoalSpec;
import com.reveltechnologies.revel_lib.api.entity.EntitySettings;
import com.reveltechnologies.revel_lib.api.entity.EntitySpawnRule;

import java.util.List;

public final class ModEntities {
    public static final ResourceId EMBER_GOLEM = ResourceId.of("examplemod", "ember_golem");

    public static void register() {
        EntitySettings settings = EntitySettings.builder(EntityCategory.MONSTER)
                .sized(1.2f, 2.4f)
                .fireImmune(true)
                .attributes(EntityAttributes.builder()
                        .maxHealth(60.0)
                        .movementSpeed(0.20)
                        .attackDamage(8.0)
                        .armor(6.0)
                        .knockbackResistance(0.75)
                        .build())
                .addGoal(EntityGoalSpec.of(EntityGoalSpec.GoalType.FLOAT, 0))
                .addGoal(EntityGoalSpec.of(EntityGoalSpec.GoalType.MELEE_ATTACK, 1, 1.1))
                .addGoal(EntityGoalSpec.of(EntityGoalSpec.GoalType.WANDER_RANDOMLY, 2, 0.8))
                .addGoal(EntityGoalSpec.of(EntityGoalSpec.GoalType.LOOK_AT_PLAYER, 3))
                .addGoal(EntityGoalSpec.target(1, ResourceId.minecraft("player")))
                .spawnRule(new EntitySpawnRule(
                        EntityCategory.MONSTER,
                        25,
                        1,
                        2,
                        List.of(ResourceId.minecraft("is_nether"))
                ))
                .spawnEgg(0x3B1D14, 0xFF6B1A)
                .texture(ResourceId.of("examplemod", "textures/entity/ember_golem.png"))
                .model(ResourceId.of("examplemod", "models/entity/ember_golem.json"))
                .build();

        RegistryService.INSTANCE.registerEntity(EMBER_GOLEM, settings);
    }
}
```

### Registration Methods (`RegistryService`)

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `registerEntity(String modId, String name, EntitySettings settings)` | `void` | Registers a custom entity under `modId:name`. |
| `registerEntity(ResourceId id, EntitySettings settings)` | `ResourceId` | Convenience overload that delegates to the `(modId, name, settings)` overload and returns `id`. |
| `registerVillagerProfession(VillagerProfessionSpec profession)` | `void` | Registers a custom villager profession bound to a workstation block. |
| `registerVillagerTrade(VillagerTradeSpec trade)` | `void` | Adds a level-tiered trade offer to an existing or custom villager profession. |

> [!NOTE]
> These methods throw `UnsupportedOperationException` on platform adapters that have not implemented them yet.

---

## EntitySettings Reference

Package: `com.reveltechnologies.revel_lib.api.entity.EntitySettings`

`EntitySettings` is an immutable configuration object built via `EntitySettings.builder(EntityCategory)` (or `new EntitySettings.Builder(EntityCategory)`). The `category` argument must be non-null.

### Builder Methods & Defaults

| Method | Default | Validation / Behavior |
| :--- | :--- | :--- |
| `sized(float width, float height)` | `0.6f`, `1.8f` | Both `width` and `height` must be `> 0.0f`. |
| `fireImmune(boolean fireImmune)` | `false` | Marks the entity immune to fire and lava damage. |
| `trackingRange(int trackingRange)` | `64` | Client entity-tracking range; must be `>= 1`. |
| `attributes(EntityAttributes attributes)` | `EntityAttributes.builder().build()` | Must be non-null. |
| `addGoal(EntityGoalSpec goal)` | Empty list | Appends a goal; must be non-null. Stored via `List.copyOf`. |
| `spawnRule(EntitySpawnRule spawnRule)` | `null` | Optional natural spawning rule; may be `null`. |
| `spawnEgg(int primaryColorRgb, int secondaryColorRgb)` | Disabled (`0xFFFFFF`, `0x888888`) | Sets `registerSpawnEgg` to `true` and masks both colors with `& 0xFFFFFF`. |
| `texture(ResourceId textureId)` | `null` | Optional entity texture resource ID. |
| `model(ResourceId modelId)` | `null` | Optional entity model resource ID. |
| `behavior(EntityBehavior behavior)` | `EntityBehavior.NONE` | Must be non-null. |
| `build()` | — | Returns an immutable `EntitySettings` instance. |

### Accessors

| Method | Return Type |
| :--- | :--- |
| `category()` | `EntityCategory` |
| `width()` | `float` |
| `height()` | `float` |
| `fireImmune()` | `boolean` |
| `trackingRange()` | `int` |
| `attributes()` | `EntityAttributes` |
| `goals()` | `List<EntityGoalSpec>` |
| `spawnRule()` | `EntitySpawnRule` |
| `registerSpawnEgg()` | `boolean` |
| `eggPrimaryColorRgb()` | `int` |
| `eggSecondaryColorRgb()` | `int` |
| `textureId()` | `ResourceId` |
| `modelId()` | `ResourceId` |
| `behavior()` | `EntityBehavior` |

---

## EntityAttributes Reference

Package: `com.reveltechnologies.revel_lib.api.entity.EntityAttributes`

`EntityAttributes` is a record defining core living-entity stats. Use `EntityAttributes.builder()` for defaults or the canonical constructor to specify every value explicitly.

| Component / Builder Method | Type | Default | Constraint |
| :--- | :--- | :--- | :--- |
| `maxHealth` | `double` | `20.0` | `> 0.0` |
| `movementSpeed` | `double` | `0.25` | `>= 0.0` |
| `attackDamage` | `double` | `2.0` | `>= 0.0` |
| `armor` | `double` | `0.0` | `>= 0.0` |
| `followRange` | `double` | `16.0` | `>= 0.0` |
| `knockbackResistance` | `double` | `0.0` | `[0.0, 1.0]` |

---

## EntityCategory Reference

Package: `com.reveltechnologies.revel_lib.api.entity.EntityCategory`

Enum classifying entities for spawning caps and platform entity-type registration:

| Constant | Description |
| :--- | :--- |
| `CREATURE` | Passive land animals and friendly mobs. |
| `MONSTER` | Hostile mobs. |
| `AMBIENT` | Ambient mobs (such as bats). |
| `WATER_CREATURE` | Aquatic creatures (such as squid or dolphins). |
| `WATER_AMBIENT` | Small ambient aquatic mobs (such as fish). |
| `MISC` | Non-living or utility entities. |
| `PROJECTILE` | Projectile entities. |

---

## EntityGoalSpec Reference

Package: `com.reveltechnologies.revel_lib.api.entity.EntityGoalSpec`

Record describing a single AI goal entry:

```java
public record EntityGoalSpec(
    GoalType type,
    int priority,
    ResourceId targetEntityType,
    double speedMultiplier
)
```

| Component | Constraint |
| :--- | :--- |
| `type` | Non-null `GoalType`. |
| `priority` | `>= 0` (lower numbers represent higher priority in Minecraft's goal selector). |
| `targetEntityType` | Nullable except when created via `target(...)`. |
| `speedMultiplier` | `> 0.0`. |

### Factory Methods

| Method | Behavior |
| :--- | :--- |
| `EntityGoalSpec.of(GoalType type, int priority)` | Sets `targetEntityType = null` and `speedMultiplier = 1.0`. |
| `EntityGoalSpec.of(GoalType type, int priority, double speedMultiplier)` | Sets `targetEntityType = null` and uses the provided `speedMultiplier`. |
| `EntityGoalSpec.target(int priority, ResourceId targetEntityType)` | Creates a `GoalType.TARGET_NEAREST` goal targeting the non-null `targetEntityType` with `speedMultiplier = 1.0`. |

### `EntityGoalSpec.GoalType` Enum

| Constant | Purpose |
| :--- | :--- |
| `FLOAT` | Keep the entity afloat in water. |
| `MELEE_ATTACK` | Pursue and strike targets in melee range. |
| `RANGED_ATTACK` | Attack targets from a distance. |
| `WANDER_RANDOMLY` | Patrol/stroll randomly when idle. |
| `LOOK_AT_PLAYER` | Turn to look at nearby players. |
| `LOOK_AROUND` | Periodically glance around randomly. |
| `FLEE_SUN` | Seek shade or avoid direct sunlight. |
| `PANIC` | Run away when hurt. |
| `TARGET_NEAREST` | Acquire the nearest entity matching `targetEntityType`. |

---

## EntitySpawnRule Reference

Package: `com.reveltechnologies.revel_lib.api.entity.EntitySpawnRule`

Record controlling natural world spawning:

```java
public record EntitySpawnRule(
    EntityCategory category,
    int weight,
    int minGroupSize,
    int maxGroupSize,
    List<ResourceId> biomeTags
)
```

| Component | Constraint / Behavior |
| :--- | :--- |
| `category` | Non-null `EntityCategory`. |
| `weight` | Must be `>= 1`. Higher values spawn more frequently relative to other entries. |
| `minGroupSize` | Must be `>= 1`. |
| `maxGroupSize` | Must be `>= minGroupSize`. |
| `biomeTags` | Optional list of biome tag IDs; `null` becomes `List.of()`, otherwise copied immutably with `List.copyOf`. |

---

## EntityBehavior and EntityContext

### `EntityContext`

Package: `com.reveltechnologies.revel_lib.api.entity.EntityContext`

Record passed into entity behavior callbacks (and also reused by status effects and enchantments):

```java
public record EntityContext(
    int entityId,
    WorldAccess world,
    Vec3 position,
    DataTag data,
    PlayerAccess player
)
```

| Component | Notes |
| :--- | :--- |
| `entityId` | Runtime integer ID of the entity. |
| `world` | Non-null `WorldAccess` for the entity's level (see [World & Raycasting](World-and-Raycasting)). |
| `position` | Non-null `Vec3` position of the entity. |
| `data` | Persistent custom `DataTag`; if `null` is passed to the constructor, it defaults to `new DataTag()`. |
| `player` | Interacting `PlayerAccess`, or `null` for callbacks not triggered by a player. |

### `EntityBehavior`

Package: `com.reveltechnologies.revel_lib.api.entity.EntityBehavior`

Functional-style interface with default no-op/pass-through hooks. Use `EntityBehavior.NONE` when no custom callbacks are needed.

| Method | Default | Behavior |
| :--- | :--- | :--- |
| `onTick(EntityContext context)` | No-op | Called each entity tick. |
| `onInteract(EntityContext context)` | `InteractionResult.PASS` | Called when a player interacts with the entity. |
| `onHurt(EntityContext context, ResourceId damageType, float amount)` | `true` | Called when the entity takes damage. Return `false` to cancel the hit. |
| `onDeath(EntityContext context, ResourceId damageType)` | No-op | Called when the entity dies. |

---

## VillagerProfessionSpec Reference

Package: `com.reveltechnologies.revel_lib.api.trade.VillagerProfessionSpec`

Record defining a custom villager profession and its workstation block:

```java
public record VillagerProfessionSpec(
    ResourceId id,
    ResourceId workstationBlockId,
    ResourceId workSoundId,
    int maxTickets
)
```

| Component | Constraint / Notes |
| :--- | :--- |
| `id` | Non-null profession `ResourceId`. |
| `workstationBlockId` | Non-null block `ResourceId` that claims this profession. |
| `workSoundId` | Optional sound event `ResourceId` played when working (may be `null`). |
| `maxTickets` | Point-of-interest capacity for the workstation; must be `>= 1`. |

### Factory Method

- `VillagerProfessionSpec.of(ResourceId id, ResourceId workstationBlockId, ResourceId workSoundId)` — creates a profession spec with `maxTickets = 1`.

---

## VillagerTradeSpec Reference

Package: `com.reveltechnologies.revel_lib.api.trade.VillagerTradeSpec`

Record defining a single trade offer for a villager profession:

```java
public record VillagerTradeSpec(
    ResourceId professionId,
    int level,
    ItemStackData costA,
    ItemStackData costB,
    ItemStackData result,
    int maxUses,
    int villagerXp,
    float priceMultiplier
)
```

| Component | Constraint / Notes |
| :--- | :--- |
| `professionId` | Non-null `ResourceId` matching a vanilla or custom villager profession. |
| `level` | Villager tier in `[1, 5]` (1 = Novice, 2 = Apprentice, 3 = Journeyman, 4 = Expert, 5 = Master). |
| `costA` | Non-null primary input `ItemStackData`. |
| `costB` | Optional secondary input `ItemStackData`; `null` defaults to `ItemStackData.EMPTY`. |
| `result` | Non-null output `ItemStackData`. |
| `maxUses` | Trades available before restock; must be `>= 1`. |
| `villagerXp` | Experience granted to the villager per trade; must be `>= 0`. |
| `priceMultiplier` | Reputation/demand price scaling factor (`0.05f` in the `of(...)` factory). |

### Factory Method

- `VillagerTradeSpec.of(ResourceId professionId, int level, ItemStackData costA, ItemStackData result, int maxUses, int villagerXp)` — sets `costB = ItemStackData.EMPTY` and `priceMultiplier = 0.05f`.

---

## Practical Recipes

### Custom Behavior with Damage Immunity & Interaction

```java
import com.reveltechnologies.revel_lib.api.InteractionResult;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.entity.EntityBehavior;
import com.reveltechnologies.revel_lib.api.entity.EntityContext;

EntityBehavior behavior = new EntityBehavior() {
    @Override
    public boolean onHurt(EntityContext context, ResourceId damageType, float amount) {
        // Ignore fall damage
        return !ResourceId.minecraft("fall").equals(damageType);
    }

    @Override
    public InteractionResult onInteract(EntityContext context) {
        int pets = context.data().getInt("pet_count", 0) + 1;
        context.data().putInt("pet_count", pets);
        return InteractionResult.SUCCESS;
    }

    @Override
    public void onDeath(EntityContext context, ResourceId damageType) {
        // Trigger custom drop or effect using context.world() and context.position()
    }
};
```

### Custom Villager Profession with Single- and Dual-Cost Trades

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.item.ItemStackData;
import com.reveltechnologies.revel_lib.api.trade.VillagerProfessionSpec;
import com.reveltechnologies.revel_lib.api.trade.VillagerTradeSpec;

public final class ModVillagers {
    public static final ResourceId ARTIFICER = ResourceId.of("examplemod", "artificer");

    public static void register() {
        RegistryService.INSTANCE.registerVillagerProfession(
                VillagerProfessionSpec.of(
                        ARTIFICER,
                        ResourceId.of("examplemod", "arcane_workbench"),
                        ResourceId.minecraft("block.anvil.use")
                )
        );

        // Level 1 single-cost trade (defaults: costB = EMPTY, priceMultiplier = 0.05f)
        RegistryService.INSTANCE.registerVillagerTrade(
                VillagerTradeSpec.of(
                        ARTIFICER,
                        1,
                        ItemStackData.of(ResourceId.minecraft("emerald"), 4),
                        ItemStackData.of(ResourceId.of("examplemod", "runic_shard"), 2),
                        12,
                        2
                )
        );

        // Level 3 dual-cost trade with custom price multiplier
        RegistryService.INSTANCE.registerVillagerTrade(
                new VillagerTradeSpec(
                        ARTIFICER,
                        3,
                        ItemStackData.of(ResourceId.minecraft("emerald"), 12),
                        ItemStackData.of(ResourceId.minecraft("book"), 1),
                        ItemStackData.of(ResourceId.of("examplemod", "arcana_tome"), 1),
                        4,
                        15,
                        0.2f
                )
        );
    }
}
```

---

## Common Pitfalls and Tips

- **Colors are masked to 24-bit RGB**: `spawnEgg(primaryColorRgb, secondaryColorRgb)` strips the alpha byte with `& 0xFFFFFF`. Pass values like `0xFF6B1A`, not ARGB.
- **Goal priority order**: Lower integer values mean higher priority (e.g., `FLOAT` at `0`, `MELEE_ATTACK` at `1`, `WANDER_RANDOMLY` at `2`). Priorities must be `>= 0`.
- **Use `EntityGoalSpec.target(...)` for targeting goals**: `of(...)` leaves `targetEntityType` as `null`. `target(priority, targetEntityType)` enforces a non-null `ResourceId` and sets `GoalType.TARGET_NEAREST`.
- **Villager `costB` null handling**: Passing `null` for `costB` is safe and normalizes to `ItemStackData.EMPTY`, whereas `costA` and `result` must be non-null.
- **Villager trade levels**: Only levels `1` through `5` are accepted; passing `0` or `6` throws `IllegalArgumentException`.
- **Null-check `context.player()`**: In `onTick`, `onHurt`, and `onDeath`, `context.player()` may be `null`. Always guard before calling player methods.
- **Immutable collections**: `EntitySettings.goals()` and `EntitySpawnRule.biomeTags()` return immutable copies; modifying the source list after building has no effect.

---

**Previous:** [Fluids & Compat](Fluids-and-Compat) | **Next:** [Effects, Potions & Enchantments](Effects-Potions-and-Enchantments)
