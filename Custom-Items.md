# Custom Items

Use `ItemSettings.builder()` and `RegistryService.INSTANCE.registerItem(id, settings)` to register items with custom stack sizes, durability, rarity, food, fuel, models, sounds, particles, tooltips, and behavior hooks.

## Food & Status Effects

```java
FoodProperties berryFood = FoodProperties.builder()
        .nutrition(4)
        .saturationModifier(0.6f)
        .alwaysEdible()
        .fastFood()
        .addEffect(StatusEffectSpec.of(ResourceId.minecraft("speed"), 200, 0, 1.0f))
        .build();
```

## Models (`ItemModelSpec`)

- `ItemModelSpec.generated(layer0)` or `ItemModelSpec.generated(layer0, layer1)`
- `ItemModelSpec.handheld(layer0)`
- `ItemModelSpec.blockParent(blockModelId)`
- `ItemModelSpec.custom(modelId)` or `ItemModelSpec.custom(modelId, texturesMap)`

## Full `ItemSettings.Builder` Options

- **Core**: `maxStackSize(1..99)`, `maxDamage(int)` (automatically sets stack size to 1), `fireResistant()`, `rarity(ItemRarity)`, `craftRemainder(ResourceId)`, `burnTimeTicks(int)`, `enchantmentValue(int)`, `glintOverride(boolean)`.
- **Consumption**: `food(FoodProperties)`, `useDurationTicks(int)`, `useAnimation(UseAnimation)`.
- **Presentation**: `model(ItemModelSpec)`, `addTooltipKey(String)`, `creativeTab(ResourceId)`.
- **Audio & Particles**: `useSound(ResourceId)`, `equipSound(ResourceId)`, `eatSound(ResourceId)`, `breakSound(ResourceId)`, `addUseParticle(ParticleSpawnSpec)`, `addSwingParticle(ParticleSpawnSpec)`.
- **Behavior**: `behavior(ItemBehavior)` with `onUse(ItemUseContext)`, `onUseOnBlock(ItemUseContext)`, and `onFinishUsing(ItemUseContext)`.
