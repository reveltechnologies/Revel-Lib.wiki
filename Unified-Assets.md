# Unified Single-Folder Assets & Auto-Resources

Revel Lib removes the need to scatter and duplicate `.json` and `.png` files across `blockstates/`, `models/block/`, `models/item/`, `textures/block/`, `textures/item/`, `data/.../loot_tables/`, and `data/.../loot_table/`.

## Single-Folder Layout (`assets/<modid>/revel/`)

Drop your raw Blockbench export (`.json` + `.png`) into ONE folder:

```text
src/main/resources/
  assets/<modid>/
    revel/
      monitor.json
      monitor.png
      solar_panel.json
      solar_panel.png
    lang/
      en_us.json
```

Revel Lib's `AutoResourceGenerator` automatically synthesizes all required Minecraft resource-pack and datapack files in memory for both **1.20.1** and **1.21.1**:
- **Texture aliases**: exposes `assets/<modid>/revel/<name>.png` directly to Minecraft's texture atlas without copying PNGs into `textures/block/` or `textures/item/`.
- **Blockbench group splitting**: splits a single Blockbench `.json` into static base + named dynamic part models (for `BlockEntityRenderer`), rewrites Blockbench's relative texture keys, and strips non-22.5° rotations so 1.20.1 never fails to load.
- **Auto blockstates & item models**: generates `blockstates/<id>.json` (handling horizontal `facing` or `SURFACE_WIRE` multipart automatically) and `models/item/<id>.json` (combining all elements + Blockbench `display` transforms).
- **Dual-version loot tables**: generates both `data/<modid>/loot_tables/blocks/<id>.json` (1.20.1) and `data/<modid>/loot_table/blocks/<id>.json` (1.21.1) from `BlockLootSpec`.

## Examples

### Static Blockbench Block (with Horizontal Facing)

```java
BlockSettings.builder()
        .addStateProperty(BlockStateProperty.horizontalFacing("facing"))
        .blockbenchModel(BlockbenchModelSpec.forBlock(MONITOR_ID).build())
        .dropsSelf()
        .build();
```

### Split Dynamic Blockbench Block (Base + Moving Part)

```java
BlockSettings.builder()
        .blockbenchModel(BlockbenchModelSpec.forBlock(SOLAR_PANEL_ID)
                .baseGroup("BottomStaticPart")
                .partGroup("top", "TopDynamicMax12,5Degree")
                .build())
        .dropsSelf()
        .build();

// Reference the auto-generated part model in BlockEntityRenderer:
ResourceId topModel = BlockbenchModelSpec.partModelId(SOLAR_PANEL_ID, "top");
```

### Zero-JSON Standard Block & Item Shortcuts

For standard shapes and 2D items, you don't need any `.json` file at all — just drop your `.png` into `assets/<modid>/revel/` and use the one-liner shortcuts:

```java
// Solid full block (with optional state-based texture switching)
BlockSettings.builder()
        .model(BlockModelSpec.cubeAll(ResourceId.of("mymod", "revel/lamp_on"))
                .withStateTexture("lit", "false", ResourceId.of("mymod", "revel/lamp_off"))
                .withStateTexture("lit", "true", ResourceId.of("mymod", "revel/lamp_on")))
        .build();

// Other zero-JSON block shapes:
// .orientable(front, side, top)
// .slabModel(texture)
// .stairsModel(texture)
// .wallModel(texture)
// .fenceModel(texture)
// .carpetModel(texture)
// .crossModel(texture)
// .surfaceWireModel()

// 2D flat or handheld items (auto-uses assets/<modid>/revel/<path>.png):
ItemSettings.builder().flatIcon(GEM_ID).build();
ItemSettings.builder().handheldIcon(WRENCH_ID).build();
```

### Redstone-Style Surface Wire (Zero JSON Files Required)

```java
BlockSettings.builder()
        .surfaceWireModel()
        .placedByItem(ResourceId.minecraft("lapis_lazuli")) // auto-defaults loot to drop lapis_lazuli!
        .tintProvider(state -> ...)
        .build();
```
