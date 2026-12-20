[← Back to Wiki Home](Home)

# Recipes, Tags, Advancements & Worldgen

Revel Lib provides immutable datapack specs in `com.reveltechnologies.revel_lib.api.resource` that register through `RegistryService.INSTANCE` and emit dual-version (1.20.1 + 1.21.1) JSON files automatically via `AutoResourceGenerator`.

## On This Page

- [Quick Start](#quick-start)
- [Recipes (`RecipeSpec`)](#recipes-recipespec)
- [Dynamic Recipes (`DynamicRecipeHandler`)](#dynamic-recipes-dynamicrecipehandler)
- [Block & Item Tags (`BlockTagSpec` & `ItemTagSpec`)](#block--item-tags-blocktagspec--itemtagspec)
- [Advancements (`AdvancementSpec`)](#advancements-advancementspec)
- [Ore Worldgen (`OreGenerationSpec`)](#ore-worldgen-oregenerationspec)
- [Practical Recipes](#practical-recipes)
- [Common Pitfalls & Tips](#common-pitfalls--tips)

## Quick Start

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.resource.AdvancementSpec;
import com.reveltechnologies.revel_lib.api.resource.BlockTagSpec;
import com.reveltechnologies.revel_lib.api.resource.ItemTagSpec;
import com.reveltechnologies.revel_lib.api.resource.OreGenerationSpec;
import com.reveltechnologies.revel_lib.api.resource.RecipeSpec;

import java.util.List;
import java.util.Map;

ResourceId ingotId = ResourceId.of("mymod", "cobalt_ingot");
ResourceId rawId = ResourceId.of("mymod", "raw_cobalt");
ResourceId oreId = ResourceId.of("mymod", "cobalt_ore");

RegistryService.INSTANCE.registerRecipe(RecipeSpec.shaped(
        ResourceId.of("mymod", "cobalt_block"),
        ResourceId.of("mymod", "cobalt_block"),
        List.of("###", "###", "###"),
        Map.of('#', RecipeSpec.Ingredient.item(ingotId))
));

RegistryService.INSTANCE.registerRecipe(RecipeSpec.smelting(
        ResourceId.of("mymod", "cobalt_ingot_smelting"),
        RecipeSpec.Ingredient.item(rawId),
        ingotId,
        0.7f
));

RegistryService.INSTANCE.registerBlockTag(BlockTagSpec.builder(ResourceId.minecraft("mineable/pickaxe"))
        .addBlock(oreId)
        .build());

RegistryService.INSTANCE.registerItemTag(ItemTagSpec.builder(ResourceId.of("c", "ingots/cobalt"))
        .addItem(ingotId)
        .build());

RegistryService.INSTANCE.registerAdvancement(AdvancementSpec.builder(
                ResourceId.of("mymod", "got_cobalt"),
                ingotId,
                "advancement.mymod.got_cobalt.title",
                "advancement.mymod.got_cobalt.desc")
        .requireItem(ingotId)
        .rewardExperience(25)
        .build());

RegistryService.INSTANCE.registerOreGeneration(OreGenerationSpec.builder(
                ResourceId.of("mymod", "cobalt_ore_gen"), oreId)
        .deepslateOre(ResourceId.of("mymod", "deepslate_cobalt_ore"))
        .veinSize(8)
        .veinsPerChunk(6)
        .heightRange(-32, 48)
        .build());
```

## Recipes (`RecipeSpec`)

Package: `com.reveltechnologies.revel_lib.api.resource.RecipeSpec`

Register with `RegistryService.INSTANCE.registerRecipe(RecipeSpec)`. `AutoResourceGenerator.generateRecipeData(...)` emits both `data/<ns>/recipes/<path>.json` (1.20.1) and `data/<ns>/recipe/<path>.json` (1.21.1).

### `RecipeSpec.Type`

Enum constants:
`SHAPELESS`, `SHAPED`, `DYNAMIC`, `SMELTING`, `BLASTING`, `SMOKING`, `CAMPFIRE_COOKING`, `STONECUTTING`, `SMITHING_TRANSFORM`.

### `RecipeSpec.Ingredient`

Record: `(ResourceId id, boolean isTag)`

- `Ingredient.item(ResourceId id)` — item ingredient (`isTag = false`).
- `Ingredient.tag(ResourceId tagId)` — tag ingredient (`isTag = true`).

### Factory Methods

| Method | Type | Defaults / Notes |
| --- | --- | --- |
| `shapeless(id, resultItem, resultCount, List<Ingredient>)` | `SHAPELESS` | Non-empty `ingredients`; `resultCount >= 1`. |
| `shapeless(id, resultItem, resultCount, Ingredient...)` | `SHAPELESS` | Varargs overload. |
| `shapeless(id, resultItem, Ingredient...)` | `SHAPELESS` | Defaults `resultCount = 1`. |
| `shaped(id, resultItem, resultCount, List<String> pattern, Map<Character, Ingredient> key)` | `SHAPED` | Non-empty `pattern` and `key`; `resultCount >= 1`. |
| `shaped(id, resultItem, List<String> pattern, Map<Character, Ingredient> key)` | `SHAPED` | Defaults `resultCount = 1`. |
| `dynamic(id, DynamicRecipeHandler handler)` | `DYNAMIC` | `resultItem` may be `null`; `handler` non-null. |
| `smelting(id, Ingredient input, resultItem, float experience, int cookingTime)` | `SMELTING` | `cookingTime >= 1`. |
| `smelting(id, Ingredient input, resultItem, float experience)` | `SMELTING` | Defaults `cookingTime = 200`. |
| `blasting(id, Ingredient input, resultItem, float experience, int cookingTime)` | `BLASTING` | `cookingTime >= 1`. |
| `blasting(id, Ingredient input, resultItem, float experience)` | `BLASTING` | Defaults `cookingTime = 100`. |
| `smoking(id, Ingredient input, resultItem, float experience, int cookingTime)` | `SMOKING` | `cookingTime >= 1`. |
| `smoking(id, Ingredient input, resultItem, float experience)` | `SMOKING` | Defaults `cookingTime = 100`. |
| `campfireCooking(id, Ingredient input, resultItem, float experience, int cookingTime)` | `CAMPFIRE_COOKING` | `cookingTime >= 1`. |
| `campfireCooking(id, Ingredient input, resultItem, float experience)` | `CAMPFIRE_COOKING` | Defaults `cookingTime = 600`. |
| `stonecutting(id, Ingredient input, resultItem, int resultCount)` | `STONECUTTING` | `resultCount >= 1`. |
| `stonecutting(id, Ingredient input, resultItem)` | `STONECUTTING` | Defaults `resultCount = 1`. |
| `smithingTransform(id, Ingredient template, Ingredient base, Ingredient addition, resultItem)` | `SMITHING_TRANSFORM` | All three ingredients required. |
| `withGroup(String group)` | *(same)* | Returns a copy with recipe book `group` set. |

## Dynamic Recipes (`DynamicRecipeHandler`)

Package: `com.reveltechnologies.revel_lib.api.resource.DynamicRecipeHandler`

Implement this interface for custom crafting recipes whose output depends on NBT/data tags or arbitrary grid logic. Pass it to `RecipeSpec.dynamic(id, handler)`.

| Method | Signature | Description |
| --- | --- | --- |
| `assemble` | `Optional<ItemStackData> assemble(List<ItemStackData> grid)` | **Required.** Returns the crafted output, or `Optional.empty()` if the grid does not match. |
| `getRemainingItems` | `default List<ItemStackData> getRemainingItems(List<ItemStackData> grid)` | Returns leftover items per slot. Defaults to a list of `ItemStackData.EMPTY` matching `grid.size()`. |
| `getDisplayExamples` | `default List<DisplayExample> getDisplayExamples()` | Optional examples for recipe viewers (JEI/EMI/REI). Defaults to `List.of()`. |

**`DynamicRecipeHandler.DisplayExample`** record:
`(ResourceId id, List<ItemStackData> inputs, ItemStackData output, String indicatorKey)` — `id`, `inputs`, and `output` are non-null (`inputs` is copied with `List.copyOf`).

## Block & Item Tags (`BlockTagSpec` & `ItemTagSpec`)

### `BlockTagSpec`

Package: `com.reveltechnologies.revel_lib.api.resource.BlockTagSpec`

Register via `RegistryService.INSTANCE.registerBlockTag(BlockTagSpec)`. `AutoResourceGenerator.generateBlockTagData(...)` emits both `data/<ns>/tags/blocks/<path>.json` and `data/<ns>/tags/block/<path>.json`.

| Component / Accessor | Type | Default | Description |
| --- | --- | --- | --- |
| `tagId()` | `ResourceId` | *(required)* | Target tag ID. |
| `replace()` | `boolean` | `false` | Whether to replace lower-priority tag entries. |
| `entries()` | `List<BlockTagSpec.Entry>` | `List.of()` | Entries of `(String id, boolean required)`. |

**Builder methods (`BlockTagSpec.builder(ResourceId tagId)`):**
`replace(boolean)`, `addBlock(ResourceId)`, `addOptionalBlock(ResourceId)`, `addTag(ResourceId)`, `addOptionalTag(ResourceId)`, `build()`.

### `ItemTagSpec`

Package: `com.reveltechnologies.revel_lib.api.resource.ItemTagSpec`

Register via `RegistryService.INSTANCE.registerItemTag(ItemTagSpec)`. `AutoResourceGenerator.generateItemTagData(...)` emits both `data/<ns>/tags/items/<path>.json` and `data/<ns>/tags/item/<path>.json`.

| Component / Accessor | Type | Description |
| --- | --- | --- |
| `tagId()` | `ResourceId` | Target tag ID. |
| `entries()` | `List<ItemTagSpec.Entry>` | Entries of `(ResourceId id, boolean isTag, boolean required)`. |

**`ItemTagSpec.Entry` factories:** `item(id)`, `optionalItem(id)`, `tag(tagId)`, `optionalTag(tagId)`.

**Builder methods (`ItemTagSpec.builder(ResourceId tagId)`):**
`addItem(ResourceId)`, `addOptionalItem(ResourceId)`, `addTag(ResourceId)`, `addOptionalTag(ResourceId)`, `build()`.

## Advancements (`AdvancementSpec`)

Package: `com.reveltechnologies.revel_lib.api.resource.AdvancementSpec`

Register via `RegistryService.INSTANCE.registerAdvancement(AdvancementSpec)`. `AutoResourceGenerator.generateAdvancementData(...)` emits both `data/<ns>/advancements/<path>.json` (1.20.1, icon key `"item"`) and `data/<ns>/advancement/<path>.json` (1.21.1, icon key `"id"`).

### `AdvancementSpec.Frame`

Enum constants: `TASK`, `GOAL`, `CHALLENGE`.

### Accessors & Builder Options

Created with `AdvancementSpec.builder(ResourceId id, ResourceId iconItem, String titleKey, String descriptionKey)`.

| Accessor | Builder Method | Default | Description |
| --- | --- | --- | --- |
| `id()` | `builder(...)` | *(required)* | Advancement ID. |
| `parent()` | `parent(ResourceId)` | `null` | Parent advancement ID (omit for root tab). |
| `iconItem()` | `builder(...)` | *(required)* | Display icon item ID. |
| `titleKey()` | `builder(...)` | *(required)* | Title translation key. |
| `descriptionKey()` | `builder(...)` | *(required)* | Description translation key. |
| `frame()` | `frame(Frame)` | `Frame.TASK` | Advancement frame style. |
| `showToast()` | `showToast(boolean)` | `true` | Shows popup toast when completed. |
| `announceToChat()` | `announceToChat(boolean)` | `true` | Announces completion in chat. |
| `hidden()` | `hidden(boolean)` | `false` | Hides until completed. |
| `backgroundTexture()` | `backgroundTexture(ResourceId)` | `null` | Background texture for root advancements. |
| `triggerInventoryItems()` | `requireItem(ResourceId)` | `List.of()` | Emits `minecraft:inventory_changed` criteria. If empty, emits a `minecraft:tick` trigger. |
| `rewardRecipe()` | `rewardRecipe(ResourceId)` | `null` | Optional recipe unlock reward. |
| `rewardExperience()` | `rewardExperience(int)` | `0` | Optional XP reward (must be `>= 0`). |

## Ore Worldgen (`OreGenerationSpec`)

Package: `com.reveltechnologies.revel_lib.api.resource.OreGenerationSpec`

Register via `RegistryService.INSTANCE.registerOreGeneration(OreGenerationSpec)`. `AutoResourceGenerator.generateOreWorldgenData(...)` emits:
- `data/<ns>/worldgen/configured_feature/<path>.json`
- `data/<ns>/worldgen/placed_feature/<path>.json`
- `data/<ns>/forge/biome_modifier/<path>.json`
- `data/<ns>/neoforge/biome_modifier/<path>.json`

| Accessor | Builder Method | Default | Validation / Notes |
| --- | --- | --- | --- |
| `id()` | `builder(id, stoneOreBlock)` | *(required)* | Feature ID. |
| `stoneOreBlock()` | `builder(id, stoneOreBlock)` | *(required)* | Replaces `#minecraft:stone_ore_replaceables`. |
| `deepslateOreBlock()` | `deepslateOre(ResourceId)` | `null` | Optional; replaces `#minecraft:deepslate_ore_replaceables`. |
| `veinSize()` | `veinSize(int)` | `8` | Must be `>= 1`. |
| `veinsPerChunk()` | `veinsPerChunk(int)` | `6` | Must be `>= 1`. |
| `minY()`, `maxY()` | `heightRange(int minY, int maxY)` | `-32`, `48` | Requires `minY <= maxY`. |
| `triangleDistribution()` | `triangleDistribution(boolean)` | `true` | `true` emits `minecraft:trapezoid`, `false` emits `minecraft:uniform`. |
| `biomeTag()` | `biomeTag(String)` | `"#minecraft:is_overworld"` | Non-null biome tag string. |

## Practical Recipes

### Smelting, Blasting, Stonecutting, and Smithing Together

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.resource.RecipeSpec;

ResourceId raw = ResourceId.of("mymod", "raw_cobalt");
ResourceId ingot = ResourceId.of("mymod", "cobalt_ingot");
ResourceId block = ResourceId.of("mymod", "cobalt_block");
ResourceId slab = ResourceId.of("mymod", "cobalt_slab");

RegistryService.INSTANCE.registerRecipe(
        RecipeSpec.blasting(ResourceId.of("mymod", "cobalt_ingot_blasting"), RecipeSpec.Ingredient.item(raw), ingot, 0.7f)
                .withGroup("cobalt_ingot"));

RegistryService.INSTANCE.registerRecipe(
        RecipeSpec.stonecutting(ResourceId.of("mymod", "cobalt_slab_cut"), RecipeSpec.Ingredient.item(block), slab, 2));

RegistryService.INSTANCE.registerRecipe(
        RecipeSpec.smithingTransform(
                ResourceId.of("mymod", "cobalt_upgrade"),
                RecipeSpec.Ingredient.item(ResourceId.of("mymod", "cobalt_template")),
                RecipeSpec.Ingredient.item(ResourceId.minecraft("iron_pickaxe")),
                RecipeSpec.Ingredient.item(ingot),
                ResourceId.of("mymod", "cobalt_pickaxe")));
```

### Dynamic Recipe with Display Example

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.item.ItemStackData;
import com.reveltechnologies.revel_lib.api.resource.DynamicRecipeHandler;
import com.reveltechnologies.revel_lib.api.resource.RecipeSpec;

import java.util.List;
import java.util.Optional;

RegistryService.INSTANCE.registerRecipe(RecipeSpec.dynamic(
        ResourceId.of("mymod", "charge_cell"),
        new DynamicRecipeHandler() {
            @Override
            public Optional<ItemStackData> assemble(List<ItemStackData> grid) {
                // Inspect grid and return modified output stack, or Optional.empty()
                return Optional.empty();
            }

            @Override
            public List<DisplayExample> getDisplayExamples() {
                return List.of(new DisplayExample(
                        ResourceId.of("mymod", "charge_cell_example"),
                        List.of(ItemStackData.of(ResourceId.of("mymod", "cell"), 1),
                                ItemStackData.of(ResourceId.minecraft("redstone"), 1)),
                        ItemStackData.of(ResourceId.of("mymod", "cell"), 1),
                        "recipe.mymod.charge_cell.note"
                ));
            }
        }
));
```

## Common Pitfalls & Tips

- **`AdvancementSpec` with no `requireItem` triggers on `minecraft:tick`:** That's ideal for a root advancement tab, but remember to call `.requireItem(...)` for progression goals.
- **`OreGenerationSpec.biomeTag` expects the `#` prefix:** Pass `"#minecraft:is_overworld"` (the default) or `"#minecraft:is_nether"`, not a bare ID without `#`.
- **Optional tag entries won't break datapack loading:** Use `addOptionalBlock` / `addOptionalItem` / `addOptionalTag` for cross-mod compatibility tags.
- **`RecipeSpec.Ingredient.tag` formats automatically:** Pass `ResourceId.of("c", "ingots/cobalt")` — do not prepend `#` yourself.

---

**Previous:** [Unified Assets](Unified-Assets) | **Next:** [Home](Home)
