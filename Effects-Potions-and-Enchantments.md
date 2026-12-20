[← Back to Wiki Home](Home)

# Effects, Potions & Enchantments

Revel Lib provides unified builders and records for registering custom status effects (with attribute modifiers and tick behavior), brewable potions, and enchantments (with targeting, cost curves, and combat hooks). All entries are registered through `RegistryService.INSTANCE`.

## On This Page

- [Quick Start](#quick-start)
- [StatusEffectSettings Reference](#statuseffectsettings-reference)
- [EffectCategory Reference](#effectcategory-reference)
- [AttributeModifierSpec Reference](#attributemodifierspec-reference)
- [StatusEffectBehavior Reference](#statuseffectbehavior-reference)
- [PotionSettings Reference](#potionsettings-reference)
- [EnchantmentSettings Reference](#enchantmentsettings-reference)
- [EnchantmentTarget Reference](#enchantmenttarget-reference)
- [EnchantmentBehavior Reference](#enchantmentbehavior-reference)
- [Practical Recipes](#practical-recipes)
- [Common Pitfalls and Tips](#common-pitfalls-and-tips)

---

## Quick Start

Register a beneficial status effect, a brewable potion applying that effect, and a weapon enchantment:

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.effect.AttributeModifierSpec;
import com.reveltechnologies.revel_lib.api.effect.EffectCategory;
import com.reveltechnologies.revel_lib.api.effect.PotionSettings;
import com.reveltechnologies.revel_lib.api.effect.StatusEffectSettings;
import com.reveltechnologies.revel_lib.api.enchantment.EnchantmentBehavior;
import com.reveltechnologies.revel_lib.api.enchantment.EnchantmentSettings;
import com.reveltechnologies.revel_lib.api.enchantment.EnchantmentTarget;
import com.reveltechnologies.revel_lib.api.item.EquipmentSlot;
import com.reveltechnologies.revel_lib.api.item.StatusEffectSpec;

import java.util.List;

public final class ModEffects {
    public static final ResourceId VITALITY = ResourceId.of("examplemod", "vitality");
    public static final ResourceId VITALITY_POTION = ResourceId.of("examplemod", "vitality_potion");
    public static final ResourceId FROSTBITE = ResourceId.of("examplemod", "frostbite");

    public static void register() {
        // 1. Status effect
        StatusEffectSettings vitality = StatusEffectSettings.builder(EffectCategory.BENEFICIAL, 0xE63946)
                .iconTexture(ResourceId.of("examplemod", "textures/mob_effect/vitality.png"))
                .addAttributeModifier(new AttributeModifierSpec(
                        ResourceId.minecraft("generic.max_health"),
                        ResourceId.of("examplemod", "vitality_health"),
                        4.0,
                        AttributeModifierSpec.Operation.ADD_VALUE
                ))
                .build();
        RegistryService.INSTANCE.registerStatusEffect(VITALITY, vitality);

        // 2. Brewable potion
        PotionSettings potion = PotionSettings.brewable(
                List.of(StatusEffectSpec.of(VITALITY, 3600, 0)),
                ResourceId.minecraft("awkward"),
                ResourceId.of("examplemod", "ruby_dust")
        );
        RegistryService.INSTANCE.registerPotion(VITALITY_POTION, potion);

        // 3. Enchantment
        EnchantmentSettings frostbite = EnchantmentSettings.builder(EnchantmentTarget.WEAPON)
                .slots(EquipmentSlot.MAINHAND)
                .maxLevel(3)
                .weight(4)
                .anvilCost(4)
                .minCost(10, 8)
                .maxCost(30, 8)
                .behavior(new EnchantmentBehavior() {
                    @Override
                    public float getDamageBonus(int level, String entityCategory) {
                        return 1.5f * level;
                    }
                })
                .build();
        RegistryService.INSTANCE.registerEnchantment(FROSTBITE, frostbite);
    }
}
```

### Registration Methods (`RegistryService`)

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `registerStatusEffect(String modId, String name, StatusEffectSettings settings)` | `void` | Registers a status effect under `modId:name`. |
| `registerStatusEffect(ResourceId id, StatusEffectSettings settings)` | `ResourceId` | Delegates to `(modId, name, settings)` and returns `id`. |
| `registerPotion(String modId, String name, PotionSettings settings)` | `void` | Registers a potion under `modId:name`. |
| `registerPotion(ResourceId id, PotionSettings settings)` | `ResourceId` | Delegates to `(modId, name, settings)` and returns `id`. |
| `registerEnchantment(String modId, String name, EnchantmentSettings settings)` | `void` | Registers an enchantment under `modId:name`. |
| `registerEnchantment(ResourceId id, EnchantmentSettings settings)` | `ResourceId` | Delegates to `(modId, name, settings)` and returns `id`. |

> [!NOTE]
> These methods throw `UnsupportedOperationException` on platform adapters that have not implemented them yet.

---

## StatusEffectSettings Reference

Package: `com.reveltechnologies.revel_lib.api.effect.StatusEffectSettings`

Immutable configuration class created via `StatusEffectSettings.builder(EffectCategory category, int colorRgb)` (or `new StatusEffectSettings.Builder(category, colorRgb)`). `category` must be non-null; `colorRgb` is masked with `& 0xFFFFFF`.

### Builder Methods & Defaults

| Method | Default | Validation / Behavior |
| :--- | :--- | :--- |
| `instant(boolean instant)` | `false` | Marks the effect as instantaneous (like Instant Health or Instant Damage). |
| `iconTexture(ResourceId iconTexture)` | `null` | Optional icon texture resource ID. |
| `addAttributeModifier(AttributeModifierSpec modifier)` | Empty list | Appends an attribute modifier; must be non-null. Stored via `List.copyOf`. |
| `behavior(StatusEffectBehavior behavior)` | `StatusEffectBehavior.NONE` | Must be non-null. |
| `build()` | — | Returns an immutable `StatusEffectSettings` instance. |

### Accessors

| Method | Return Type |
| :--- | :--- |
| `category()` | `EffectCategory` |
| `colorRgb()` | `int` |
| `instant()` | `boolean` |
| `iconTexture()` | `ResourceId` |
| `attributeModifiers()` | `List<AttributeModifierSpec>` |
| `behavior()` | `StatusEffectBehavior` |

---

## EffectCategory Reference

Package: `com.reveltechnologies.revel_lib.api.effect.EffectCategory`

| Constant | Description |
| :--- | :--- |
| `BENEFICIAL` | Positive effects (shown with blue tooltips in vanilla). |
| `HARMFUL` | Negative effects (shown with red tooltips in vanilla). |
| `NEUTRAL` | Neither strictly helpful nor harmful. |

---

## AttributeModifierSpec Reference

Package: `com.reveltechnologies.revel_lib.api.effect.AttributeModifierSpec`

Record attaching an attribute modifier to a status effect:

```java
public record AttributeModifierSpec(
    ResourceId attributeId,
    ResourceId modifierId,
    double amount,
    Operation operation
)
```

All three object components (`attributeId`, `modifierId`, `operation`) must be non-null.

### `AttributeModifierSpec.Operation` Enum

| Constant | Description |
| :--- | :--- |
| `ADD_VALUE` | Adds `amount` directly to the base attribute value. |
| `ADD_MULTIPLIED_BASE` | Adds `amount * baseValue` to the attribute value. |
| `ADD_MULTIPLIED_TOTAL` | Multiplies the total attribute value by `1.0 + amount`. |

---

## StatusEffectBehavior Reference

Package: `com.reveltechnologies.revel_lib.api.effect.StatusEffectBehavior`

Interface defining periodic tick logic for a status effect. Use `StatusEffectBehavior.NONE` when no tick callback is needed.

| Method | Default | Behavior |
| :--- | :--- | :--- |
| `shouldApplyTick(int durationTicks, int amplifier)` | `false` | Return `true` on ticks when `applyEffectTick` should execute (e.g., `durationTicks % 20 == 0`). |
| `applyEffectTick(EntityContext context, int amplifier)` | No-op | Executes effect logic on the affected entity (see [EntityContext](Entities-and-Villagers#entitybehavior-and-entitycontext)). |

---

## PotionSettings Reference

Package: `com.reveltechnologies.revel_lib.api.effect.PotionSettings`

Record defining a potion's status effects and optional brewing recipe:

```java
public record PotionSettings(
    List<StatusEffectSpec> effects,
    ResourceId basePotion,
    ResourceId brewingIngredient
)
```

| Component | Behavior |
| :--- | :--- |
| `effects` | List of `StatusEffectSpec` entries; `null` becomes `List.of()`, otherwise copied immutably via `List.copyOf`. |
| `basePotion` | Optional base potion ID for brewing (e.g., `ResourceId.minecraft("awkward")`). |
| `brewingIngredient` | Optional ingredient item ID for brewing. |

### Factory Methods

| Method | Behavior |
| :--- | :--- |
| `PotionSettings.of(List<StatusEffectSpec> effects)` | Non-null `effects`; sets `basePotion = null` and `brewingIngredient = null` (non-brewable potion). |
| `PotionSettings.brewable(List<StatusEffectSpec> effects, ResourceId basePotion, ResourceId brewingIngredient)` | All three arguments must be non-null. Registers the potion with a brewing recipe. |

Each `StatusEffectSpec` (from `com.reveltechnologies.revel_lib.api.item.StatusEffectSpec`) takes `(ResourceId effectId, int durationTicks, int amplifier, float probability, boolean showParticles, boolean showIcon)` with convenience factories `StatusEffectSpec.of(effectId, durationTicks, amplifier)` and `StatusEffectSpec.of(effectId, durationTicks, amplifier, probability)`.

---

## EnchantmentSettings Reference

Package: `com.reveltechnologies.revel_lib.api.enchantment.EnchantmentSettings`

Immutable configuration class built via `EnchantmentSettings.builder(EnchantmentTarget target)` (or `new EnchantmentSettings.Builder(target)`). `target` must be non-null.

### Builder Methods & Defaults

| Method | Default | Validation / Behavior |
| :--- | :--- | :--- |
| `slots(EquipmentSlot... slots)` | `List.of(EquipmentSlot.MAINHAND)` | Non-null varargs; stored immutably via `List.of`. |
| `maxLevel(int maxLevel)` | `1` | Must be `>= 1`. |
| `weight(int weight)` | `5` | Rarity weight for enchanting tables; must be `>= 1`. |
| `anvilCost(int anvilCost)` | `2` | Level cost multiplier in anvils; must be `>= 0`. |
| `minCost(int base, int perLevel)` | `1`, `10` | Sets minimum enchanting cost curve (`minCostBase`, `minCostPerLevel`). |
| `maxCost(int base, int perLevel)` | `51`, `10` | Sets maximum enchanting cost curve (`maxCostBase`, `maxCostPerLevel`). |
| `treasureOnly(boolean treasureOnly)` | `false` | If `true`, cannot appear in enchanting tables (loot/trades only). |
| `curse(boolean curse)` | `false` | Marks the enchantment as a curse. |
| `tradeable(boolean tradeable)` | `true` | Allows librarians to offer this enchantment. |
| `discoverable(boolean discoverable)` | `true` | Allows discovery through loot and enchanting. |
| `supportedItemTag(ResourceId supportedItemTag)` | `null` | Optional item tag `ResourceId` restricting which items accept this enchantment. |
| `behavior(EnchantmentBehavior behavior)` | `EnchantmentBehavior.NONE` | Must be non-null. |
| `build()` | — | Returns an immutable `EnchantmentSettings` instance. |

### Accessors

| Method | Return Type |
| :--- | :--- |
| `target()` | `EnchantmentTarget` |
| `slots()` | `List<EquipmentSlot>` |
| `maxLevel()` | `int` |
| `weight()` | `int` |
| `anvilCost()` | `int` |
| `minCostBase()` | `int` |
| `minCostPerLevel()` | `int` |
| `maxCostBase()` | `int` |
| `maxCostPerLevel()` | `int` |
| `treasureOnly()` | `boolean` |
| `curse()` | `boolean` |
| `tradeable()` | `boolean` |
| `discoverable()` | `boolean` |
| `supportedItemTag()` | `ResourceId` |
| `behavior()` | `EnchantmentBehavior` |

---

## EnchantmentTarget Reference

Package: `com.reveltechnologies.revel_lib.api.enchantment.EnchantmentTarget`

| Constant | Intended Equipment |
| :--- | :--- |
| `ARMOR` | Any armor piece. |
| `ARMOR_FEET` | Boots. |
| `ARMOR_LEGS` | Leggings. |
| `ARMOR_CHEST` | Chestplate. |
| `ARMOR_HEAD` | Helmet. |
| `WEAPON` | Melee weapons (swords, etc.). |
| `DIGGER` | Mining/harvesting tools. |
| `FISHING_ROD` | Fishing rods. |
| `TRIDENT` | Tridents. |
| `BOW` | Bows. |
| `CROSSBOW` | Crossbows. |
| `WEARABLE` | Any wearable item. |
| `BREAKABLE` | Any item with durability. |
| `ALL` | Any item. |

---

## EnchantmentBehavior Reference

Package: `com.reveltechnologies.revel_lib.api.enchantment.EnchantmentBehavior`

Interface defining custom combat hooks for an enchantment. Use `EnchantmentBehavior.NONE` when no custom logic is needed.

| Method | Default | Behavior |
| :--- | :--- | :--- |
| `onPostAttack(EntityContext attacker, EntityContext target, int level)` | No-op | Called after the wearer hits `target` with the enchanted item. |
| `onPostHurt(EntityContext target, EntityContext attacker, int level)` | No-op | Called after the wearer (`target`) is damaged by `attacker`. |
| `getDamageBonus(int level, String entityCategory)` | `0.0f` | Returns bonus attack damage based on enchantment `level` and target `entityCategory`. |

---

## Practical Recipes

### Periodic Status Effect Behavior

```java
import com.reveltechnologies.revel_lib.api.effect.EffectCategory;
import com.reveltechnologies.revel_lib.api.effect.StatusEffectBehavior;
import com.reveltechnologies.revel_lib.api.effect.StatusEffectSettings;
import com.reveltechnologies.revel_lib.api.entity.EntityContext;

StatusEffectSettings emberBurn = StatusEffectSettings.builder(EffectCategory.HARMFUL, 0xFF5500)
        .behavior(new StatusEffectBehavior() {
            @Override
            public boolean shouldApplyTick(int durationTicks, int amplifier) {
                int interval = Math.max(10, 40 >> amplifier);
                return durationTicks % interval == 0;
            }

            @Override
            public void applyEffectTick(EntityContext context, int amplifier) {
                // Apply periodic effect using context.world(), context.entityId(), and context.position()
            }
        })
        .build();
```

### Multi-Slot Treasure Curse Enchantment

```java
import com.reveltechnologies.revel_lib.api.enchantment.EnchantmentSettings;
import com.reveltechnologies.revel_lib.api.enchantment.EnchantmentTarget;
import com.reveltechnologies.revel_lib.api.item.EquipmentSlot;

EnchantmentSettings brittleCurse = EnchantmentSettings.builder(EnchantmentTarget.ARMOR)
        .slots(EquipmentSlot.HEAD, EquipmentSlot.CHEST, EquipmentSlot.LEGS, EquipmentSlot.FEET)
        .maxLevel(1)
        .weight(1)
        .anvilCost(8)
        .treasureOnly(true)
        .curse(true)
        .tradeable(false)
        .discoverable(true)
        .build();
```

---

## Common Pitfalls and Tips

- **RGB color masking**: `StatusEffectSettings.builder(category, colorRgb)` masks `colorRgb` with `& 0xFFFFFF`. Pass 24-bit RGB hex values such as `0xE63946`.
- **`shouldApplyTick` defaults to `false`**: Overriding `applyEffectTick` alone will never run unless you also override `shouldApplyTick(durationTicks, amplifier)` to return `true` on the ticks you want.
- **Unique `modifierId` values**: Each `AttributeModifierSpec` requires a unique `modifierId` `ResourceId` so modifiers do not collide with other effects or items.
- **Amplifier is zero-indexed**: In `StatusEffectSpec`, amplifier `0` corresponds to level I, `1` to level II, and so on.
- **`EquipmentSlot` default on enchantments**: `EnchantmentSettings.Builder` defaults `slots` to `List.of(EquipmentSlot.MAINHAND)`. For armor or offhand enchantments, always call `.slots(...)` explicitly.
- **Non-brewable vs. brewable potions**: Use `PotionSettings.of(effects)` for command/loot-only potions and `PotionSettings.brewable(effects, basePotion, brewingIngredient)` when you want a brewing stand recipe.

---

**Previous:** [Entities & Villagers](Entities-and-Villagers) | **Next:** [Events](Events)
