[← Back to Wiki Home](Home)

# Custom Items

Define and register cross-platform items using `ItemSettings.builder()` and `RegistryService.INSTANCE.registerItem(id, settings)`. Revel Lib supports custom stack sizes, durability, rarity, food and status effects, tools and tiers, wearables/armor, rechargeable item resources, held energy beams, dynamic tooltips, models, audio, particles, and lifecycle behavior hooks.

## On This Page

- [Quick Start](#quick-start)
- [ItemSettings Reference](#itemsettings-reference)
  - [Core Properties](#core-properties)
  - [Food, Use & Resources](#food-use--resources)
  - [Tools, Wearables, Attributes & Beams](#tools-wearables-attributes--beams)
  - [Presentation, Models, Tooltips, Audio & Particles](#presentation-models-tooltips-audio--particles)
- [Item Models (ItemModelSpec)](#item-models-itemmodelspec)
- [Food & Status Effects (FoodProperties & StatusEffectSpec)](#food--status-effects-foodproperties--statuseffectspec)
- [Tools & Tiers (ToolSettings, ToolTierSpec & ToolType)](#tools--tiers-toolsettings-tooltierspec--tooltype)
- [Wearables & Equipment Slots](#wearables--equipment-slots)
- [Attribute Modifiers (ItemAttributeModifier)](#attribute-modifiers-itemattributemodifier)
- [Item Resources (ItemResourceSpec)](#item-resources-itemresourcespec)
- [Held Beams (HeldBeamSpec)](#held-beams-heldbeamspec)
- [Dynamic Tooltips (ItemTooltipProvider & ItemTooltipLine)](#dynamic-tooltips-itemtooltipprovider--itemtooltipline)
- [Item Stack Data (ItemStackData)](#item-stack-data-itemstackdata)
- [Item Behavior & Contexts](#item-behavior--contexts)
- [Enums: ItemRarity & UseAnimation](#enums-itemrarity--useanimation)
- [Practical Recipes](#practical-recipes)
- [Common Pitfalls & Tips](#common-pitfalls--tips)

## Quick Start

```java
import com.reveltechnologies.revel_lib.api.InteractionResult;
import com.reveltechnologies.revel_lib.api.ItemSettings;
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.item.ItemBehavior;
import com.reveltechnologies.revel_lib.api.item.ItemRarity;
import com.reveltechnologies.revel_lib.api.item.ItemUseContext;

ResourceId wandId = ResourceId.of("mymod", "spark_wand");

ItemSettings wand = ItemSettings.builder()
        .maxDamage(250) // Automatically sets maxStackSize to 1
        .rarity(ItemRarity.RARE)
        .handheldIcon(wandId)
        .creativeTab(ResourceId.of("mymod", "main_tab"))
        .behavior(new ItemBehavior() {
            @Override
            public InteractionResult onUse(ItemUseContext context) {
                if (!context.isClientSide()) {
                    // Server-side logic using context.world(), context.heldItem(), etc.
                }
                return InteractionResult.SUCCESS;
            }
        })
        .build();

RegistryService.INSTANCE.registerItem(wandId, wand);
```

## ItemSettings Reference

`ItemSettings` is located in `com.reveltechnologies.revel_lib.api.ItemSettings`. You can use `ItemSettings.defaults()`, the two-arg constructor `new ItemSettings(maxStackSize, fireResistant)`, or `ItemSettings.builder()`.

### Core Properties

| Builder Method | Parameters | Default | Notes |
| --- | --- | --- | --- |
| `maxStackSize` | `(int maxStackSize)` | `64` | Must be in `[1, 99]`. |
| `maxDamage` | `(int maxDamage)` | `0` | Must be `>= 0`. If `> 0`, automatically sets `maxStackSize = 1`. |
| `fireResistant` | `(boolean fireResistant)` / `()` | `false` | No-arg overload sets `true`. |
| `rarity` | `(ItemRarity rarity)` | `ItemRarity.COMMON` | Non-null required. |
| `craftRemainder` | `(ResourceId craftRemainder)` | `null` | Item left behind after crafting (like an empty bucket). |
| `burnTimeTicks` | `(int burnTimeTicks)` | `0` | Furnace fuel duration in ticks. Must be `>= 0`. |
| `enchantmentValue` | `(int enchantmentValue)` | `0` | Enchantability score. Must be `>= 0`. |
| `glintOverride` | `(boolean glint)` | `null` | Forces enchantment glint on or off when non-null. |
| `creativeTab` | `(ResourceId creativeTab)` | `null` | Target creative tab ID. |
| `addTag` / `addTags` / `itemTags` | `(ResourceId)` / `(ResourceId...)` / `(List<ResourceId>)` | empty list | Item tags to apply. |

### Food, Use & Resources

| Builder Method | Parameters | Default | Notes |
| --- | --- | --- | --- |
| `food` | `(FoodProperties food)` | `null` | Makes the item edible. |
| `useDurationTicks` | `(int useDurationTicks)` | `0` | Must be `>= 0`. |
| `useAnimation` | `(UseAnimation useAnimation)` | `UseAnimation.NONE` | Non-null required. |
| `resource` | `(ItemResourceSpec resource)` | `null` | Defines a rechargeable/consumable numeric bar stored in stack data. |
| `behavior` | `(ItemBehavior behavior)` | `ItemBehavior.NONE` | Non-null required. |

### Tools, Wearables, Attributes & Beams

| Builder Method | Parameters | Default | Notes |
| --- | --- | --- | --- |
| `tool` | `(ToolSettings tool)` | `null` | Non-null sets `maxStackSize = 1`; if `maxDamage == 0`, sets `maxDamage = tool.tier().uses()`. |
| `wearable` | `(WearableSettings wearable)` | `null` | Non-null sets `maxStackSize = 1`. |
| `addAttributeModifier` | `(EquipmentSlot slot, AttributeModifierSpec modifier)` | empty list | Adds an `ItemAttributeModifier`. |
| `heldBeam` | `(HeldBeamSpec heldBeam)` | `null` | Renders a held raycast beam when active. |

### Presentation, Models, Tooltips, Audio & Particles

| Builder Method | Parameters | Default | Notes |
| --- | --- | --- | --- |
| `model` | `(ItemModelSpec model)` | `null` | Explicit model specification. |
| `flatIcon` | `(ResourceId itemId)` | — | Shorthand for `ItemModelSpec.unifiedGenerated(itemId)`. |
| `handheldIcon` | `(ResourceId itemId)` | — | Shorthand for `ItemModelSpec.unifiedHandheld(itemId)`. |
| `addTooltipKey` / `tooltipKeys` | `(String)` / `(List<String>)` | empty list | Static translation keys appended to the item tooltip. |
| `tooltipProvider` | `(ItemTooltipProvider tooltipProvider)` | `null` | Dynamic per-stack tooltip lines. |
| `useSound` | `(ResourceId useSound)` | `null` | Sound played on item use. |
| `equipSound` | `(ResourceId equipSound)` | `null` | Sound played when equipping. |
| `eatSound` | `(ResourceId eatSound)` | `null` | Sound played while eating. |
| `breakSound` | `(ResourceId breakSound)` | `null` | Sound played when durability breaks. |
| `addUseParticle` / `useParticles` | `(ParticleSpawnSpec)` / `(List<ParticleSpawnSpec>)` | empty list | Particles spawned on use. |
| `addSwingParticle` / `swingParticles` | `(ParticleSpawnSpec)` / `(List<ParticleSpawnSpec>)` | empty list | Particles spawned on swing. |

## Item Models (`ItemModelSpec`)

`ItemModelSpec.Template` values: `GENERATED`, `HANDHELD`, `BLOCK`, `CUSTOM`.

Built-in predicate constants:
- `ItemModelSpec.PREDICATE_EMPTY` (`revel_lib:empty`)
- `ItemModelSpec.PREDICATE_ACTIVE` (`revel_lib:active`)

| Factory Method | Template | Notes |
| --- | --- | --- |
| `generated(ResourceId layer0)` | `GENERATED` | Sets `layer0`. |
| `generated(ResourceId layer0, ResourceId layer1)` | `GENERATED` | Sets `layer0` and `layer1`. |
| `unifiedGenerated(ResourceId itemId)` | `GENERATED` | Uses `<namespace>:items/<path>` as `layer0`. |
| `handheld(ResourceId layer0)` | `HANDHELD` | Sets `layer0`. |
| `unifiedHandheld(ResourceId itemId)` | `HANDHELD` | Uses `<namespace>:items/<path>` as `layer0`. |
| `blockParent(ResourceId blockModelId)` | `BLOCK` | Parents the item model to a block model. |
| `custom(ResourceId modelId)` | `CUSTOM` | References a custom model ID. |
| `custom(ResourceId modelId, Map<String, ResourceId> textures)` | `CUSTOM` | Custom model with texture overrides. |

Chain `.withPredicateTexture(ResourceId predicateId, ResourceId textureId)` to swap item textures dynamically based on predicates such as `PREDICATE_EMPTY` or `PREDICATE_ACTIVE`.

Accessors: `template()`, `customModel()`, `textures()`, `predicateTextures()`.

## Food & Status Effects (`FoodProperties` & `StatusEffectSpec`)

`FoodProperties.builder()` fields:

| Builder Method | Default | Notes |
| --- | --- | --- |
| `nutrition(int nutrition)` | `0` | Must be `>= 0`. |
| `saturationModifier(float saturationModifier)` | `0.0f` | Saturation factor. |
| `alwaysEdible(boolean)` / `alwaysEdible()` | `false` | Can be eaten when hunger is full. |
| `fastFood(boolean)` / `fastFood()` | `false` | Faster eat duration. |
| `meat(boolean)` / `meat()` | `false` | Marks as meat (e.g. for wolves). |
| `addEffect(StatusEffectSpec effect)` | empty list | Effect applied on consume. |

`StatusEffectSpec` is a record:

```java
public record StatusEffectSpec(
        ResourceId effectId,
        int durationTicks,    // must be > 0
        int amplifier,        // must be >= 0
        float probability,    // must be in [0, 1]
        boolean showParticles,
        boolean showIcon
)
```

Convenience factories:
- `StatusEffectSpec.of(effectId, durationTicks, amplifier)` — sets `probability = 1.0f`, `showParticles = true`, `showIcon = true`.
- `StatusEffectSpec.of(effectId, durationTicks, amplifier, probability)` — sets `showParticles = true`, `showIcon = true`.

## Tools & Tiers (`ToolSettings`, `ToolTierSpec` & `ToolType`)

`ToolType` enum constants: `SWORD`, `PICKAXE`, `AXE`, `SHOVEL`, `HOE`, `SHEARS`, `CUSTOM`.

`ToolTierSpec` record:

```java
public record ToolTierSpec(
        MiningTier miningTier,
        int uses,                       // must be >= 1
        float speed,                    // must be > 0.0f
        float attackDamageBonus,
        int enchantmentValue,           // must be >= 0
        ResourceId repairIngredientItem,
        ResourceId repairIngredientTag
)
```

Factories:
- `ToolTierSpec.of(miningTier, uses, speed, attackDamageBonus, enchantmentValue, repairIngredientItem)`
- `ToolTierSpec.withTagRepair(miningTier, uses, speed, attackDamageBonus, enchantmentValue, repairIngredientTag)`

`ToolSettings` record:

```java
public record ToolSettings(ToolType type, ToolTierSpec tier, float attackDamage, float attackSpeed)
```

Factory: `ToolSettings.of(type, tier, attackDamage, attackSpeed)`.

## Wearables & Equipment Slots

`EquipmentSlot` enum constants: `HEAD`, `CHEST`, `LEGS`, `FEET`, `MAINHAND`, `OFFHAND`.

`WearableSettings` record:

```java
public record WearableSettings(
        EquipmentSlot slot,
        ResourceId armorLayerTexture,
        Map<String, ResourceId> stateTextures,
        int defense,                // must be >= 0
        float toughness,            // must be >= 0f
        boolean emissive,
        String accessorySlot,
        int animationFrames,        // must be >= 1
        int animationFrameTimeTicks // must be >= 1
)
```

Also provides 6-arg (no `accessorySlot`, `animationFrames = 1`, `animationFrameTimeTicks = 4`) and 7-arg (`animationFrames = 1`, `animationFrameTimeTicks = 4`) constructors, plus `isAnimated()` (`animationFrames > 1`).

Builders:
- `WearableSettings.head(armorLayerTexture)` — shorthand for `builder(EquipmentSlot.HEAD, armorLayerTexture)`.
- `WearableSettings.builder(slot, armorLayerTexture)` — supports `.stateTexture(stateKey, textureId)`, `.defense(int)`, `.toughness(float)`, `.emissive(boolean)`, `.accessorySlot(String)`, and `.animated(frameCount, frameTimeTicks)`.

## Attribute Modifiers (`ItemAttributeModifier`)

```java
public record ItemAttributeModifier(EquipmentSlot slot, AttributeModifierSpec modifier)
```

Attach via `ItemSettings.Builder#addAttributeModifier(EquipmentSlot slot, AttributeModifierSpec modifier)`. See [Effects, Potions & Enchantments](Effects-Potions-and-Enchantments) for `AttributeModifierSpec` details.

## Item Resources (`ItemResourceSpec`)

Defines a numeric resource stored on an item stack's `DataTag` (for energy cells, mana reservoirs, ammo, etc.):

```java
public record ItemResourceSpec(
        String dataKey,     // non-blank
        long maxCapacity,   // >= 0
        long craftCost,     // >= 0
        int barColorRgb     // masked with 0xFFFFFF
)
```

Builder: `ItemResourceSpec.builder(dataKey)` with defaults `maxCapacity = 0L`, `craftCost = 0L`, `barColorRgb = 0x3CCDFF`.

## Held Beams (`HeldBeamSpec`)

Renders a continuous beam from the player when the boolean key `activeDataKey` is active on the held stack:

```java
public record HeldBeamSpec(
        String activeDataKey,               // non-blank
        double maxDistance,                 // > 0.0
        int colorRgb,                       // masked with 0xFFFFFF
        float thickness,                    // > 0.0f
        float impactFlareSize,              // >= 0.0f
        boolean stopAtEntities,
        boolean visibleToAllPlayers,
        String requiredPositiveResourceKey,
        ProjectionMode projectionMode
)
```

`HeldBeamSpec.ProjectionMode`: `NONE`, `OTHER_HAND_BLOCK`.

Builder: `HeldBeamSpec.builder(activeDataKey)` defaults: `maxDistance = 64.0`, `colorRgb = 0x38F2FF`, `thickness = 0.025f`, `impactFlareSize = 0.16f`, `stopAtEntities = true`, `visibleToAllPlayers = true`, `requiredPositiveResourceKey = null`, `projectionMode = ProjectionMode.NONE`.

## Dynamic Tooltips (`ItemTooltipProvider` & `ItemTooltipLine`)

```java
@FunctionalInterface
public interface ItemTooltipProvider {
    List<ItemTooltipLine> getTooltipLines(ItemStackData stack);
}
```

`ItemTooltipLine` contains a list of `ItemTooltipLine.Segment(String text, int colorRgb)` and offers these factories:

| Factory | Behavior |
| --- | --- |
| `of(String text, int colorRgb)` | Single colored text segment. |
| `segmented(Segment...)` / `segmented(List<Segment>)` | Multi-color line from segments. |
| `progressBar(long value, long max, int barWidth, int filledColorRgb, int emptyColorRgb)` | Renders `[||||||] 60%` using explicit colors (minimum width `1`). |
| `progressBar(long value, long max, int barWidth)` | Auto-colors by ratio: `< 0.20` red (`0xFF4444`), `< 0.50` orange (`0xFFAA33`), `< 0.85` cyan (`0x3CCDFF`), `>= 0.85` green (`0x44FF99`). |
| `resourceReadout(String label, long value, long max, String unit, int colorRgb)` | Formats `"Label: 1,200 / 5,000 unit"` using `Locale.ROOT`. |

## Item Stack Data (`ItemStackData`)

Cross-platform immutable snapshot of an item stack:

```java
public record ItemStackData(ResourceId itemId, int count, DataTag data)
```

- Constant: `ItemStackData.EMPTY` (`minecraft:air`, count `0`, empty `DataTag`).
- If `count == 0` or `itemId` is `minecraft:air`, the constructor normalizes the stack to `EMPTY`.
- Factories: `of(itemId, count)` and `of(itemId, count, data)`, plus 2-arg constructor `new ItemStackData(itemId, count)`.
- Methods: `isEmpty()`, `withCount(int newCount)`, `withData(DataTag newData)`.
- Serialization: `save(DataTag tag, String keyPrefix)` and `ItemStackData.load(DataTag tag, String keyPrefix)` (uses `<prefix>_id`, `<prefix>_count`, and `<prefix>_data`).

## Item Behavior & Contexts

All `ItemBehavior` methods have defaults (no-op, `PASS`, or `false`). `ItemBehavior.NONE` is the empty instance.

| Method | Return Type | Trigger |
| --- | --- | --- |
| `onUse(ItemUseContext context)` | `InteractionResult` | Right-click in air. Default: `PASS`. |
| `onUseOnBlock(ItemUseContext context)` | `InteractionResult` | Right-click on a block. Default: `PASS`. |
| `onFinishUsing(ItemUseContext context)` | `void` | Use duration completes. |
| `onReleaseUsing(ItemUseContext context, int remainingTicks)` | `void` | Player releases use button early. |
| `onInventoryTick(ItemTickContext context)` | `void` | Called each tick while in inventory. |
| `onAttackEntity(ItemUseContext context, EntityContext target)` | `boolean` | Player attacks an entity. Default: `false`. |
| `onMineBlock(ItemUseContext context, BlockPos minedPos)` | `boolean` | Player breaks a block with this item. Default: `false`. |
| `onInteractEntity(ItemUseContext context, EntityContext target)` | `InteractionResult` | Right-click on an entity. Default: `PASS`. |

Context records:

```java
public record ItemUseContext(
        ResourceId itemId,
        BlockPos clickedPos,
        Direction clickedFace,
        boolean isClientSide,
        boolean isSneaking,
        WorldAccess world,
        ItemStackData heldItem,
        Consumer<ItemStackData> heldItemSetter
)

public record ItemTickContext(
        WorldAccess world,
        ItemStackData stack,
        Consumer<ItemStackData> stackSetter,
        boolean isClientSide,
        boolean isHeldInMainOrOffHand
)
```

Both provide null-safe mutators: `ItemUseContext#setHeldItem(ItemStackData)` and `ItemTickContext#setStack(ItemStackData)`. `ItemUseContext` also has 5-arg and 7-arg convenience constructors.

## Enums: `ItemRarity` & `UseAnimation`

| Enum | Constants |
| --- | --- |
| `ItemRarity` | `COMMON`, `UNCOMMON`, `RARE`, `EPIC` |
| `UseAnimation` | `NONE`, `EAT`, `DRINK`, `BLOCK`, `BOW`, `SPEAR`, `CROSSBOW`, `SPYGLASS`, `TOOT_HORN`, `BRUSH` |

## Practical Recipes

### Food Item with Status Effect

```java
import com.reveltechnologies.revel_lib.api.ItemSettings;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.item.FoodProperties;
import com.reveltechnologies.revel_lib.api.item.StatusEffectSpec;
import com.reveltechnologies.revel_lib.api.item.UseAnimation;

FoodProperties berryFood = FoodProperties.builder()
        .nutrition(4)
        .saturationModifier(0.6f)
        .alwaysEdible()
        .fastFood()
        .addEffect(StatusEffectSpec.of(ResourceId.minecraft("speed"), 200, 0, 1.0f))
        .build();

ItemSettings glowingBerry = ItemSettings.builder()
        .food(berryFood)
        .useAnimation(UseAnimation.EAT)
        .flatIcon(ResourceId.of("mymod", "glowing_berry"))
        .build();
```

### Powered Tool with Dynamic Resource Tooltip

```java
import com.reveltechnologies.revel_lib.api.ItemSettings;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.block.MiningTier;
import com.reveltechnologies.revel_lib.api.item.ItemResourceSpec;
import com.reveltechnologies.revel_lib.api.item.ItemTooltipLine;
import com.reveltechnologies.revel_lib.api.item.ToolSettings;
import com.reveltechnologies.revel_lib.api.item.ToolTierSpec;
import com.reveltechnologies.revel_lib.api.item.ToolType;

import java.util.List;

ToolTierSpec plasmaTier = ToolTierSpec.of(
        MiningTier.DIAMOND, 1200, 9.0f, 3.5f, 14, ResourceId.of("mymod", "plasma_cell")
);

ItemSettings plasmaPick = ItemSettings.builder()
        .tool(ToolSettings.of(ToolType.PICKAXE, plasmaTier, 1.0f, -2.8f))
        .resource(ItemResourceSpec.builder("energy")
                .maxCapacity(10_000L)
                .craftCost(500L)
                .barColorRgb(0x3CCDFF)
                .build())
        .tooltipProvider(stack -> {
            long energy = stack.data().getLong("energy", 0L);
            return List.of(
                    ItemTooltipLine.resourceReadout("Energy", energy, 10_000L, "EU", 0x3CCDFF),
                    ItemTooltipLine.progressBar(energy, 10_000L, 20)
            );
        })
        .handheldIcon(ResourceId.of("mymod", "plasma_pickaxe"))
        .build();
```

## Common Pitfalls & Tips

- **Order of `tool(...)` and `maxDamage(...)`**: Calling `tool(...)` sets `maxStackSize = 1` and initializes `maxDamage` from `tool.tier().uses()` **only if** `maxDamage` is currently `0`. Call `maxDamage(...)` either before or after if you want to override the tier's durability.
- **Stack size side effects**: Setting `maxDamage > 0`, `tool(...)`, or `wearable(...)` automatically resets `maxStackSize` to `1`.
- **Unified icon paths**: `flatIcon(id)` and `handheldIcon(id)` map to `<namespace>:items/<path>`. See [Unified Assets](Unified-Assets) for folder layout details.
- **ItemStackData copying**: `withCount(...)` and `save(...)`/`load(...)` copy primitive and nested `DataTag` entries cleanly; modifying the original `DataTag` after calling `withData(...)` should be avoided since `withData` stores the passed reference directly.

**Previous:** [Custom Blocks](Custom-Blocks) | **Next:** [Creative Tabs](Creative-Tabs)
