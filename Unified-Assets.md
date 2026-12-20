[← Back to Wiki Home](Home)

# Unified Assets

Revel Lib's `AutoResourceGenerator` synthesizes blockstates, block/item models, Blockbench group splits, texture aliases, and dual-version (1.20.1 + 1.21.1) loot tables from compact Java specs — dramatically reducing hand-maintained JSON files.

## On This Page

- [Quick Start](#quick-start)
- [Blockbench Models (`BlockbenchModelSpec`)](#blockbench-models-blockbenchmodelspec)
- [Surface Wires (`BlockModelSpec.surfaceWire()`)](#surface-wires-blockmodelspecsurfacewire)
- [Block Loot (`BlockLootSpec`)](#block-loot-blocklootspec)
- [Auto Resource Generator (`AutoResourceGenerator`)](#auto-resource-generator-autoresourcegenerator)
- [JSON Serialization (`MiniJson`)](#json-serialization-minijson)
- [Practical Recipes](#practical-recipes)
- [Common Pitfalls & Tips](#common-pitfalls--tips)

## Quick Start

Combine `BlockbenchModelSpec`, `BlockLootSpec`, and `BlockSettings` so `AutoResourceGenerator` can emit all models, blockstates, and loot tables automatically.

```java
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.block.BlockModelSpec;
import com.reveltechnologies.revel_lib.api.block.BlockSettings;
import com.reveltechnologies.revel_lib.api.resource.BlockLootSpec;
import com.reveltechnologies.revel_lib.api.resource.BlockbenchModelSpec;

ResourceId panelId = ResourceId.of("mymod", "solar_panel");

BlockbenchModelSpec bbSpec = BlockbenchModelSpec.forBlock(panelId)
        .baseGroup("BottomStaticPart")
        .partGroup("top", "TopDynamicPart")
        .build();

BlockSettings panelSettings = BlockSettings.builder()
        .model(BlockModelSpec.blockbench(bbSpec))
        .loot(BlockLootSpec.dropSelf())
        .build();

// Reference the auto-generated moving part model in a BlockEntityRenderer:
ResourceId topPartModel = BlockbenchModelSpec.partModelId(panelId, "top");
```

For standard non-Blockbench block templates (`cubeAll`, `slab`, `stairs`, `wall`, `fence`, `pane`, `carpet`, `cross`, `orientable`), see [Custom Blocks](Custom-Blocks).

## Blockbench Models (`BlockbenchModelSpec`)

Package: `com.reveltechnologies.revel_lib.api.resource.BlockbenchModelSpec`

Describes a raw Blockbench `.json` export and how `AutoResourceGenerator` should split it into a static base model, named dynamic part models, blockstates, and an item model.

### `BlockbenchModelSpec.PartGroup`

Record: `(String partName, String groupName, boolean stripRotations)` — both `partName` and `groupName` must be non-null and non-blank.

### Static Factory & ID Helpers

| Method | Return Type | Description |
| --- | --- | --- |
| `builder(ResourceId assetId)` | `Builder` | Creates a builder for an explicit asset ID. |
| `simple(String namespace, String name)` | `BlockbenchModelSpec` | Shorthand for `builder(ResourceId.of(namespace, "blocks/" + name)).build()`. |
| `forBlock(ResourceId blockId)` | `Builder` | Shorthand for `builder(ResourceId.of(blockId.namespace(), "blocks/" + blockId.path()))`. |
| `partModelId(ResourceId blockId, String partName)` | `ResourceId` | Returns `<ns>:block/<path>_<partName>`. |
| `partModelId(ResourceId blockId, String partName, String stateValue)` | `ResourceId` | Returns `<ns>:block/<path>_<partName>_<stateValue>`. |

### Accessors & Builder Options

| Accessor | Builder Method | Default | Description |
| --- | --- | --- | --- |
| `assetId()` | `builder(ResourceId)` | *(required)* | Model asset ID (`modelResourcePath()` appends `.json` if missing). |
| `textureId()` | `texture(ResourceId)` | `assetId` | Texture ID (`textureResourcePath()` appends `.png` if missing). |
| `baseGroup()` | `baseGroup(String groupName)` | `null` | Blockbench group name for the static base model. `null` includes all elements. |
| `partGroups()` | `partGroup(String partName, String groupName)` / `partGroup(partName, groupName, stripRotations)` | `List.of()` | Named dynamic part groups. 2-arg overload defaults `stripRotations = true`. |
| `stateTextureProperty()` | `stateTexture(String prop, String value, ResourceId tex)` | `null` | Single blockstate property driving texture swaps. Throws if more than one property name is used. |
| `stateTextures()` | `stateTexture(String prop, String value, ResourceId tex)` | `Map.of()` | Maps state values to texture IDs. |
| `autoBlockState()` | `autoBlockState(boolean)` | `true` | Generates `assets/<ns>/blockstates/<path>.json`. |
| `autoItemModel()` | `autoItemModel(boolean)` | `true` | Generates `assets/<ns>/models/item/<path>.json` (includes supported Blockbench `display` slots). |

> **Rotation sanitization:** For elements where `stripRotations` is `false`, `AutoResourceGenerator` keeps only standard Minecraft rotations (`0°`, `±22.5°`, `±45°`) and strips non-standard angles so 1.20.1 never fails to load the model. When `stripRotations` is `true`, all element rotations are stripped from that part model.

## Surface Wires (`BlockModelSpec.surfaceWire()`)

`BlockModelSpec.surfaceWire()` (`com.reveltechnologies.revel_lib.api.block.BlockModelSpec`) selects the `SURFACE_WIRE` template. When passed to `AutoResourceGenerator.generateBlockAssets(...)`, it generates a redstone-dust-style multipart blockstate (`assets/<ns>/blockstates/<path>.json`) referencing vanilla `minecraft:block/redstone_dust_*` models for `dot`, `side0`, `side1`, `side_alt0`, `side_alt1`, and `up` connections.

See [Custom Blocks](Custom-Blocks) for full block registration and tinting details.

## Block Loot (`BlockLootSpec`)

Package: `com.reveltechnologies.revel_lib.api.resource.BlockLootSpec`

Immutable loot table specification that `AutoResourceGenerator.generateBlockData(...)` emits in both 1.20.1 (`data/<ns>/loot_tables/blocks/<path>.json`) and 1.21.1 (`data/<ns>/loot_table/blocks/<path>.json`) formats.

### `BlockLootSpec.Mode`

Enum constants: `DROP_SELF`, `DROP_ITEM`, `DROP_ORE`, `NONE`, `CUSTOM`.

### Factory Methods

| Method | Mode | Defaults & Validation |
| --- | --- | --- |
| `dropSelf()` | `DROP_SELF` | Drops 1 of the block itself; `survivesExplosion = true`. |
| `dropItem(ResourceId itemId)` | `DROP_ITEM` | Drops 1 of `itemId`; `survivesExplosion = true`. |
| `dropItem(ResourceId itemId, int minCount, int maxCount)` | `DROP_ITEM` | `survivesExplosion = true`; requires `0 <= minCount <= maxCount`. |
| `dropItem(ResourceId itemId, int minCount, int maxCount, boolean survivesExplosion)` | `DROP_ITEM` | Requires `0 <= minCount <= maxCount`. |
| `dropOre(ResourceId itemId)` | `DROP_ORE` | Drops 1 of `itemId` with Silk Touch & `fortune = true`. |
| `dropOre(ResourceId itemId, int minCount, int maxCount, boolean fortune)` | `DROP_ORE` | Silk Touch drops block self; otherwise drops `[minCount, maxCount]` with optional Fortune (`minecraft:ore_drops`) and `explosion_decay`. |
| `none()` | `NONE` | Empty `pools` array (drops nothing). |
| `custom(ResourceId lootTableId)` | `CUSTOM` | References an existing custom loot table (`generateBlockData` returns an empty map). |

**Accessors:** `mode()`, `itemId()`, `minCount()`, `maxCount()`, `survivesExplosion()`, `fortune()`, `customLootTable()`.

## Auto Resource Generator (`AutoResourceGenerator`)

Package: `com.reveltechnologies.revel_lib.api.resource.AutoResourceGenerator`

Static utility class returning `Map<String, String>` maps of resource-pack / datapack paths to JSON strings (or alias target paths).

| Method | Description |
| --- | --- |
| `generateBlockAssets(ResourceId blockId, BlockSettings settings, String rawBlockbenchJson)` | Generates blockstates, block models, split Blockbench part models, and block-item models. |
| `generateItemAssets(ResourceId itemId, ItemSettings settings)` | Generates item models and predicate `overrides` models. |
| `textureAliases(BlockSettings settings)` | Maps `assets/<ns>/textures/<blocks\|items>/...` to `assets/<ns>/<blocks\|items>/...` (including `.png.mcmeta`). |
| `textureAliases(ItemSettings settings)` | Same unified texture alias mapping for item models and wearable armor/state textures. |
| `textureAliases(FluidSettings settings)` | Same unified texture alias mapping for fluid still/flowing textures. |
| `generateBlockData(ResourceId blockId, BlockSettings settings)` | Generates dual-version block loot tables (1.20.1 `loot_tables/` + 1.21.1 `loot_table/`). |
| `generateItemData(ResourceId itemId, ItemSettings settings)` / `generateItemData(Map<ResourceId, ItemSettings>)` | Generates dual-version item tag JSONs for `itemTags()` and wearable accessory slots (Curios & Trinkets). |
| `generateItemTagData(ItemTagSpec)` / `generateItemTagData(List<ItemTagSpec>)` | Generates dual-version item tag JSONs (`tags/items/` + `tags/item/`). |
| `generateBlockTagData(BlockTagSpec)` / `generateBlockTagData(List<BlockTagSpec>)` / `generateBlockTagData(Map<ResourceId, BlockSettings>)` | Generates dual-version block tag JSONs (`tags/blocks/` + `tags/block/`), including auto-derived `mineable/*` and `needs_*_tool` tags from `BlockSettings`. |
| `generateAdvancementData(AdvancementSpec)` / `generateAdvancementData(List<AdvancementSpec>)` | Generates dual-version advancement JSONs (`advancements/` + `advancement/`). |
| `generateEnchantmentData(ResourceId id, EnchantmentSettings settings)` | Generates `data/<ns>/enchantment/<path>.json`. |
| `generateRecipeData(RecipeSpec)` / `generateRecipeData(List<RecipeSpec>)` | Generates dual-version recipe JSONs (`recipes/` + `recipe/`). |
| `generateOreWorldgenData(OreGenerationSpec)` / `generateOreWorldgenData(List<OreGenerationSpec>)` | Generates configured feature, placed feature, and Forge + NeoForge biome modifiers. |

See [Recipes, Tags, Advancements & Worldgen](Recipes-Tags-Advancements-and-Worldgen) for details on the data specs passed into these methods.

> **Texture alias path convention:** `AutoResourceGenerator.textureAliases(...)` aliases textures whose path starts with `blocks/` or `items/` (ignoring the `minecraft` namespace). For example, `mymod:blocks/solar_panel` maps `assets/mymod/textures/blocks/solar_panel.png` → `assets/mymod/blocks/solar_panel.png` (and matching `.png.mcmeta`).

## JSON Serialization (`MiniJson`)

`MiniJson` (`com.reveltechnologies.revel_lib.api.resource.MiniJson`) is a **package-private** zero-dependency JSON parser and serializer used internally by `AutoResourceGenerator`. It is not part of the public modder API.

## Practical Recipes

### Blockbench Block with State-Based Texture Switching

```java
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.block.BlockModelSpec;
import com.reveltechnologies.revel_lib.api.block.BlockSettings;
import com.reveltechnologies.revel_lib.api.resource.BlockLootSpec;
import com.reveltechnologies.revel_lib.api.resource.BlockbenchModelSpec;

ResourceId monitorId = ResourceId.of("mymod", "monitor");

BlockbenchModelSpec monitorModel = BlockbenchModelSpec.forBlock(monitorId)
        .stateTexture("lit", "false", ResourceId.of("mymod", "blocks/monitor_off"))
        .stateTexture("lit", "true", ResourceId.of("mymod", "blocks/monitor_on"))
        .build();

BlockSettings monitorSettings = BlockSettings.builder()
        .model(BlockModelSpec.blockbench(monitorModel))
        .loot(BlockLootSpec.dropSelf())
        .build();
```

### Ore Block with Silk Touch & Fortune Loot

```java
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.block.BlockSettings;
import com.reveltechnologies.revel_lib.api.resource.BlockLootSpec;

BlockSettings oreSettings = BlockSettings.builder()
        .loot(BlockLootSpec.dropOre(ResourceId.of("mymod", "raw_cobalt"), 1, 3, true))
        .build();
```

## Common Pitfalls & Tips

- **Only one `stateTextureProperty` per `BlockbenchModelSpec`:** Calling `.stateTexture("a", ...)` and then `.stateTexture("b", ...)` throws `IllegalArgumentException`.
- **`BlockbenchModelSpec.partGroup` defaults to `stripRotations = true`:** Pass `false` explicitly if your dynamic part needs standard `±22.5°` or `±45°` rotations preserved.
- **Custom loot tables are skipped by `AutoResourceGenerator`:** When using `BlockLootSpec.custom(id)`, provide the corresponding JSON file in your datapack yourself.
- **Non-22.5°/45° Blockbench rotations are silently stripped:** Validate element angles in Blockbench when exporting static models.

---

**Previous:** [Sounds & Particles](Sounds-and-Particles) | **Next:** [Recipes, Tags, Advancements & Worldgen](Recipes-Tags-Advancements-and-Worldgen)
