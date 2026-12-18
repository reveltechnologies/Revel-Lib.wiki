# Custom Items & Creative Tabs

Use `ItemSettings.builder()` to configure stack size, durability, rarity, food, fuel, models, sounds, particles, tooltips, and behavior hooks.

```java
ItemSettings wand = ItemSettings.builder()
        .maxDamage(250)
        .rarity(ItemRarity.RARE)
        .fireResistant()
        .useAnimation(UseAnimation.SPEAR)
        .useDurationTicks(20)
        .glintOverride(true)
        .addTooltipKey("tooltip.mymod.magic_wand")
        .model(ItemModelSpec.handheld(ResourceId.of("mymod", "item/magic_wand")))
        .useSound(ResourceId.of("mymod", "wand_cast"))
        .addUseParticle(ParticleSpawnSpec.of(ResourceId.minecraft("enchant")))
        .behavior(new ItemBehavior() {
            @Override
            public InteractionResult onUse(ItemUseContext ctx) {
                return InteractionResult.SUCCESS;
            }
        })
        .build();

RegistryService.INSTANCE.registerItem(ResourceId.of("mymod", "magic_wand"), wand);
```
