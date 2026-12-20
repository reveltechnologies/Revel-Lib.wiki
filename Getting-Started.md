[← Back to Wiki Home](Home)

# Getting Started

Revel Lib lets you write a single loader-agnostic common mod module and run it across NeoForge, Forge, and Fabric loader adapters. This guide walks through Gradle setup, the `RevelLibMod` entrypoint, `RegistryService`, core data/math types, running a loader client, and building your common JAR.

## On This Page

- [Gradle Setup](#gradle-setup)
- [Quick Start: Mod Entrypoint](#quick-start-mod-entrypoint)
- [RegistryService Reference](#registryservice-reference)
- [Core Types Reference](#core-types-reference)
- [Practical Patterns](#practical-patterns)
- [Running a Loader Client](#running-a-loader-client)
- [Building the Common Mod JAR](#building-the-common-mod-jar)
- [Common Pitfalls and Tips](#common-pitfalls-and-tips)

## Gradle Setup

Add the GitHub Packages repository and depend on `com.reveltechnologies.revel_lib:common-api:<version>` in your common module:

```groovy
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/reveltechnologies/Revel-Lib")
        credentials {
            username = project.findProperty("gpr.user") ?: System.getenv("GITHUB_ACTOR")
            password = project.findProperty("gpr.key") ?: System.getenv("GITHUB_TOKEN")
        }
    }
}

dependencies {
    implementation "com.reveltechnologies.revel_lib:common-api:<version>"
}
```

Replace `<version>` with the release version you want to target (for example, the value of `revel_lib_version` in your `gradle.properties`).

## Quick Start: Mod Entrypoint

Implement `com.reveltechnologies.revel_lib.api.RevelLibMod` in your common module and use `RegistryService.INSTANCE` inside `onInitialize()` to register your mod's content:

```java
package com.example.mymod;

import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.RevelLibMod;

public class MyMod implements RevelLibMod {
    public static final String MOD_ID = "mymod";

    @Override
    public void onInitialize() {
        RegistryService registry = RegistryService.INSTANCE;
        ResourceId chimeSound = registry.registerSound(MOD_ID, "chime");
        // Register blocks, items, block entities, screens, creative tabs, configs, commands, etc.
    }
}
```

Expose your entrypoint using Java's `ServiceLoader` mechanism by creating:

```text
src/main/resources/META-INF/services/com.reveltechnologies.revel_lib.api.RevelLibMod
```

with the fully qualified class name of your implementation:

```text
com.example.mymod.MyMod
```

> **Note:** `RevelLibMod` defines a single method: `void onInitialize()`. Each platform loader discovers and invokes registered `RevelLibMod` implementations automatically.

## RegistryService Reference

`com.reveltechnologies.revel_lib.api.RegistryService` is the central registration facade, obtained via:

```java
RegistryService registry = RegistryService.INSTANCE;
```

It is loaded through `ServiceLoader.load(RegistryService.class).findFirst()`. If no platform adapter is present on the classpath, accessing `RegistryService.INSTANCE` throws `IllegalStateException("No platform RegistryService implementation found!")`.

> **Implementation note:** `registerItem(String, String, ItemSettings)` is the only abstract method. `registerConfig(String, ConfigSpec)` delegates directly to `ConfigService.INSTANCE.register(modId, spec)`. All other core registration methods are `default` methods that throw `UnsupportedOperationException` if a platform adapter has not implemented them yet. `ResourceId` overloads delegate to the `(String modId, String name, ...)` overload and return the passed `ResourceId`.

### Blocks, Items & Creative Tabs

| Method | Return Type | Notes |
| :--- | :--- | :--- |
| `registerItem(String modId, String name, ItemSettings settings)` | `void` | Abstract method. See [Custom Items](Custom-Items). |
| `registerItem(ResourceId id, ItemSettings settings)` | `ResourceId` | Delegates to `(id.namespace(), id.path(), settings)` and returns `id`. |
| `registerBlock(String modId, String name, BlockSettings settings)` | `void` | See [Custom Blocks](Custom-Blocks). |
| `registerBlock(ResourceId id, BlockSettings settings)` | `ResourceId` | Delegates to `(id.namespace(), id.path(), settings)` and returns `id`. |
| `registerBlockEntity(String modId, String name, BlockEntityTypeSettings settings)` | `void` | See [Block Entities & Rendering](Block-Entities-and-Rendering). |
| `registerBlockEntity(ResourceId id, BlockEntityTypeSettings settings)` | `ResourceId` | Delegates to `(id.namespace(), id.path(), settings)` and returns `id`. |
| `registerCreativeTab(String modId, String name, CreativeTabSettings settings)` | `void` | See [Creative Tabs](Creative-Tabs). |
| `registerCreativeTab(ResourceId id, CreativeTabSettings settings)` | `ResourceId` | Delegates to `(id.namespace(), id.path(), settings)` and returns `id`. |
| `addToCreativeTab(ResourceId tabId, List<CreativeTabEntry> entries)` | `void` | Appends entries to an existing tab. |
| `addToCreativeTab(ResourceId tabId, CreativeTabEntry... entries)` | `void` | Varargs overload delegating to `List.of(entries)`. |

### Entities, Fluids, Effects & Enchantments

| Method | Return Type | Notes |
| :--- | :--- | :--- |
| `registerEntity(String modId, String name, EntitySettings settings)` | `void` | See [Entities & Villagers](Entities-and-Villagers). |
| `registerEntity(ResourceId id, EntitySettings settings)` | `ResourceId` | Delegates and returns `id`. |
| `registerVillagerProfession(VillagerProfessionSpec profession)` | `void` | See [Entities & Villagers](Entities-and-Villagers). |
| `registerVillagerTrade(VillagerTradeSpec trade)` | `void` | See [Entities & Villagers](Entities-and-Villagers). |
| `registerFluid(String modId, String name, FluidSettings settings)` | `void` | See [Fluids & Compat](Fluids-and-Compat). |
| `registerFluid(ResourceId id, FluidSettings settings)` | `ResourceId` | Delegates and returns `id`. |
| `registerStatusEffect(String modId, String name, StatusEffectSettings settings)` | `void` | See [Effects, Potions & Enchantments](Effects-Potions-and-Enchantments). |
| `registerStatusEffect(ResourceId id, StatusEffectSettings settings)` | `ResourceId` | Delegates and returns `id`. |
| `registerPotion(String modId, String name, PotionSettings settings)` | `void` | See [Effects, Potions & Enchantments](Effects-Potions-and-Enchantments). |
| `registerPotion(ResourceId id, PotionSettings settings)` | `ResourceId` | Delegates and returns `id`. |
| `registerEnchantment(String modId, String name, EnchantmentSettings settings)` | `void` | See [Effects, Potions & Enchantments](Effects-Potions-and-Enchantments). |
| `registerEnchantment(ResourceId id, EnchantmentSettings settings)` | `ResourceId` | Delegates and returns `id`. |

### UI, HUD, Client Input, Sounds & Particles

| Method | Return Type | Notes |
| :--- | :--- | :--- |
| `registerScreen(String modId, String name, ScreenHandler handler)` | `void` | See [UI & Screens](UI-and-Screens). |
| `registerScreen(ResourceId id, ScreenHandler handler)` | `ResourceId` | Delegates and returns `id`. |
| `registerHudOverlay(String modId, String name, HudOverlayProvider provider)` | `void` | See [HUD & Client Input](HUD-and-Client-Input). |
| `registerHudOverlay(ResourceId id, HudOverlayProvider provider)` | `ResourceId` | Delegates and returns `id`. |
| `registerKeyMapping(KeyMappingSpec keyMapping)` | `void` | See [HUD & Client Input](HUD-and-Client-Input). |
| `registerSound(String modId, String name, SoundEventSettings settings)` | `void` | See [Sounds & Particles](Sounds-and-Particles). |
| `registerSound(ResourceId id, SoundEventSettings settings)` | `ResourceId` | Delegates and returns `id`. |
| `registerSound(String modId, String name)` | `ResourceId` | Convenience overload using `SoundEventSettings.defaults()`. |
| `registerParticle(String modId, String name, ParticleSettings settings)` | `void` | See [Sounds & Particles](Sounds-and-Particles). |
| `registerParticle(ResourceId id, ParticleSettings settings)` | `ResourceId` | Delegates and returns `id`. |

### Configs, Commands & Data/Worldgen

| Method | Return Type | Notes |
| :--- | :--- | :--- |
| `registerConfig(String modId, ConfigSpec spec)` | `void` | Delegates to `ConfigService.INSTANCE.register(modId, spec)`. See [Configuration & Commands](Configuration-and-Commands). |
| `registerCommand(CommandSpec command)` | `void` | See [Configuration & Commands](Configuration-and-Commands). |
| `registerRecipe(RecipeSpec recipe)` | `void` | See [Recipes, Tags, Advancements & Worldgen](Recipes-Tags-Advancements-and-Worldgen). |
| `registerItemTag(ItemTagSpec spec)` | `void` | See [Recipes, Tags, Advancements & Worldgen](Recipes-Tags-Advancements-and-Worldgen). |
| `registerBlockTag(BlockTagSpec spec)` | `void` | See [Recipes, Tags, Advancements & Worldgen](Recipes-Tags-Advancements-and-Worldgen). |
| `registerAdvancement(AdvancementSpec spec)` | `void` | See [Recipes, Tags, Advancements & Worldgen](Recipes-Tags-Advancements-and-Worldgen). |
| `registerOreGeneration(OreGenerationSpec spec)` | `void` | See [Recipes, Tags, Advancements & Worldgen](Recipes-Tags-Advancements-and-Worldgen). |
| `registerRecipeViewerInfo(RecipeViewerInfoSpec spec)` | `void` | See [Fluids & Compat](Fluids-and-Compat). |

## Core Types Reference

### `ResourceId`

`com.reveltechnologies.revel_lib.api.ResourceId` — immutable `record ResourceId(String namespace, String path)` representing a `namespace:path` identifier.

The compact constructor rejects `null` components and validates:
- `namespace`: non-empty, matches `[a-z0-9_.-]+` (throws `IllegalArgumentException` otherwise).
- `path`: non-empty, matches `[a-z0-9/._-]+` (throws `IllegalArgumentException` otherwise).

| Member | Return Type | Description |
| :--- | :--- | :--- |
| `namespace()` | `String` | Record component; identifier namespace. |
| `path()` | `String` | Record component; identifier path. |
| `ResourceId.of(String namespace, String path)` | `ResourceId` | Constructs a validated `ResourceId`. |
| `ResourceId.minecraft(String path)` | `ResourceId` | Shorthand for `new ResourceId("minecraft", path)`. |
| `ResourceId.parse(String id)` | `ResourceId` | Splits on the first `:`. If no `:` is present, defaults namespace to `"minecraft"`. |
| `toString()` | `String` | Returns `namespace + ":" + path`. |

### `BlockPos`

`com.reveltechnologies.revel_lib.api.BlockPos` — immutable `record BlockPos(int x, int y, int z)` for 3D integer block coordinates.

| Member | Return Type | Description |
| :--- | :--- | :--- |
| `x()`, `y()`, `z()` | `int` | Record components. |
| `offset(int dx, int dy, int dz)` | `BlockPos` | Returns `new BlockPos(x + dx, y + dy, z + dz)`. |
| `relative(Direction direction)` | `BlockPos` | Moves 1 block in `direction`. |
| `relative(Direction direction, int distance)` | `BlockPos` | Moves `distance` blocks in `direction`. |

### `Vec3`

`com.reveltechnologies.revel_lib.api.Vec3` — immutable `record Vec3(double x, double y, double z)` for 3D floating-point positions and vectors.

| Member | Return Type | Description |
| :--- | :--- | :--- |
| `Vec3.ZERO` | `Vec3` | Constant `(0.0, 0.0, 0.0)`. |
| `x()`, `y()`, `z()` | `double` | Record components. |
| `Vec3.of(double x, double y, double z)` | `Vec3` | Constructs a `Vec3`. |
| `Vec3.blockCenter(BlockPos pos)` | `Vec3` | Returns `(pos.x() + 0.5, pos.y() + 0.5, pos.z() + 0.5)`. |
| `Vec3.fromDirection(Direction direction)` | `Vec3` | Unit vector `(stepX, stepY, stepZ)`. |
| `Vec3.fromAngles(float pitchDegrees, float yawDegrees)` | `Vec3` | Look vector from pitch/yaw in degrees: `(-sin(yaw)*cos(pitch), -sin(pitch), cos(yaw)*cos(pitch))`. |
| `add(double dx, double dy, double dz)` | `Vec3` | Adds scalar offsets. |
| `add(Vec3 other)` | `Vec3` | Vector addition. |
| `subtract(Vec3 other)` | `Vec3` | Vector subtraction (`this - other`). |
| `scale(double factor)` | `Vec3` | Multiplies all components by `factor`. |
| `length()` | `double` | Euclidean norm. |
| `normalize()` | `Vec3` | Unit vector, or `Vec3.ZERO` if `length() < 1e-9`. |
| `distanceTo(Vec3 other)` | `double` | Euclidean distance to `other`. |

### `Direction`

`com.reveltechnologies.revel_lib.api.Direction` — enum representing the six cardinal block faces.

| Constant | `stepX()` | `stepY()` | `stepZ()` | `opposite()` | `clockWise()` | `counterClockWise()` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `DOWN` | `0` | `-1` | `0` | `UP` | `DOWN` | `DOWN` |
| `UP` | `0` | `1` | `0` | `DOWN` | `UP` | `UP` |
| `NORTH` | `0` | `0` | `-1` | `SOUTH` | `EAST` | `WEST` |
| `SOUTH` | `0` | `0` | `1` | `NORTH` | `WEST` | `EAST` |
| `WEST` | `-1` | `0` | `0` | `EAST` | `NORTH` | `SOUTH` |
| `EAST` | `1` | `0` | `0` | `WEST` | `SOUTH` | `NORTH` |

### `InteractionResult`

`com.reveltechnologies.revel_lib.api.InteractionResult` — enum returned by interaction callbacks.

| Constant | `consumesAction()` | Meaning |
| :--- | :---: | :--- |
| `SUCCESS` | `true` | Action succeeded and was consumed (typically plays arm swing). |
| `CONSUME` | `true` | Action was consumed without signaling a full swing/success animation. |
| `PASS` | `false` | Handler did not handle the interaction; allow fallback handlers to run. |
| `FAIL` | `false` | Action explicitly failed and was not consumed. |

### `PlatformInfo`

`com.reveltechnologies.revel_lib.api.platform.PlatformInfo` — runtime environment and loader query interface, accessed via `PlatformInfo.INSTANCE`.

If no platform implementation is found via `ServiceLoader`, `PlatformInfo.INSTANCE` falls back to a default instance returning the fallback values below.

| Method | Return Type | Default Fallback | Description |
| :--- | :--- | :--- | :--- |
| `loaderName()` | `String` | `"unknown"` | Active loader identifier (e.g., `neoforge`, `forge`, `fabric`). |
| `minecraftVersion()` | `String` | `"unknown"` | Running Minecraft version string. |
| `isModLoaded(String modId)` | `boolean` | `false` | Whether the given mod ID is loaded. |
| `getModVersion(String modId)` | `Optional<String>` | `Optional.empty()` | Loaded mod version string, if present. |
| `isDevelopmentEnvironment()` | `boolean` | `false` | Whether running in a dev workspace. |
| `isClient()` | `boolean` | `false` | Whether running on a client environment. |
| `configDirectory()` | `Path` | `Path.of("config")` | Path to the loader config directory. |
| `gameDirectory()` | `Path` | `Path.of(".")` | Path to the Minecraft game directory. |

### `DataTag`

`com.reveltechnologies.revel_lib.api.data.DataTag` — final, loader-agnostic key-value serialization container backed by a `LinkedHashMap<String, Object>`. All `put*` methods reject `null` keys (and `null` object values) via `Objects.requireNonNull`.

#### Primitive & String Accessors

| Put Method | Get Methods | Default When Missing / Wrong Type |
| :--- | :--- | :--- |
| `putInt(String key, int value)` | `getInt(String key)` / `getInt(String key, int defaultValue)` | `0` / `defaultValue` (accepts any `Number`) |
| `putLong(String key, long value)` | `getLong(String key)` / `getLong(String key, long defaultValue)` | `0L` / `defaultValue` (accepts any `Number`) |
| `putFloat(String key, float value)` | `getFloat(String key)` / `getFloat(String key, float defaultValue)` | `0f` / `defaultValue` (accepts any `Number`) |
| `putDouble(String key, double value)` | `getDouble(String key)` / `getDouble(String key, double defaultValue)` | `0.0` / `defaultValue` (accepts any `Number`) |
| `putBoolean(String key, boolean value)` | `getBoolean(String key)` / `getBoolean(String key, boolean defaultValue)` | `false` / `defaultValue` |
| `putString(String key, String value)` | `getString(String key)` / `getString(String key, String defaultValue)` | `""` / `defaultValue` |

#### Complex & List Accessors

| Put Method | Get Method | Behavior |
| :--- | :--- | :--- |
| `putTag(String key, DataTag tag)` | `getTag(String key)` | Returns stored `DataTag`, or a new empty `DataTag` if missing/wrong type. |
| `putUuid(String key, UUID value)` | `getUuid(String key)` | Stores as `value.toString()`. Reads `UUID` or parses non-blank `String`; returns `null` if missing or invalid UUID string. |
| `putBlockPos(String key, BlockPos pos)` | `getBlockPos(String key)` | Stores nested `DataTag` with `"x"`, `"y"`, `"z"` ints. Returns `null` unless all three keys exist. |
| `putResourceId(String key, ResourceId id)` | `getResourceId(String key)` | Stores as `id.toString()`. Reads `ResourceId` or parses non-blank `String` via `ResourceId.parse`; returns `null` if missing/blank. |
| `putStringList(String key, List<String> list)` | `getStringList(String key)` | Stores a defensive `ArrayList` copy. Returns an unmodifiable `List<String>` (empty if missing/wrong type). |
| `putTagList(String key, List<DataTag> list)` | `getTagList(String key)` | Stores deep-copied `DataTag` entries (rejects `null` elements). Returns an unmodifiable `List<DataTag>` (empty if missing/wrong type). |

#### Utility Methods

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `copy()` | `DataTag` | Deep-copies nested `DataTag` values and lists (including `DataTag` items inside lists). |
| `contains(String key)` | `boolean` | Returns `true` if `key` is present. |
| `remove(String key)` | `void` | Removes `key` if present. |
| `keys()` | `Set<String>` | Unmodifiable view of keys (insertion-ordered). |
| `asMap()` | `Map<String, Object>` | Unmodifiable view of the underlying map. |
| `isEmpty()` | `boolean` | Returns `true` when no entries exist. |

## Practical Patterns

### Saving and Loading State with `DataTag`

```java
import com.reveltechnologies.revel_lib.api.BlockPos;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.data.DataTag;
import com.reveltechnologies.revel_lib.api.platform.PlatformInfo;

public final class WaypointData {
    public static DataTag save(ResourceId dimension, BlockPos pos, String label) {
        DataTag tag = new DataTag();
        tag.putResourceId("dimension", dimension);
        tag.putBlockPos("pos", pos);
        tag.putString("label", label);
        tag.putBoolean("devCreated", PlatformInfo.INSTANCE.isDevelopmentEnvironment());
        return tag;
    }

    public static void logIfLoaded(DataTag tag) {
        BlockPos pos = tag.getBlockPos("pos");
        ResourceId dim = tag.getResourceId("dimension");
        if (pos != null && dim != null && PlatformInfo.INSTANCE.isModLoaded("jei")) {
            String label = tag.getString("label", "Unnamed");
            // Use dim, pos, label
        }
    }
}
```

### Computing a Target Position with `BlockPos`, `Direction`, and `Vec3`

```java
import com.reveltechnologies.revel_lib.api.BlockPos;
import com.reveltechnologies.revel_lib.api.Direction;
import com.reveltechnologies.revel_lib.api.Vec3;

BlockPos origin = new BlockPos(10, 64, -5);
BlockPos neighbor = origin.relative(Direction.NORTH.clockWise(), 2); // (12, 64, -5)
Vec3 spawnPoint = Vec3.blockCenter(neighbor).add(Vec3.fromDirection(Direction.UP).scale(0.5));
```

## Running a Loader Client

To launch a Revel Lib loader branch (`<mcVersion>-<loader>`) with your mod JAR from your mod project, copy `gradle/revel-runclient.gradle` into your project and add:

```groovy
apply from: file('gradle/revel-runclient.gradle')
```

Then run:

```bash
./gradlew runclient neoforge 1.21.1
./gradlew runclient forge 1.20.1
./gradlew runclient fabric 1.21.1
```

Argument order is flexible (`./gradlew runclient 1.21.1 neoforge` or `-Ploader=neoforge -Pmc=1.21.1` also work), and any future `<mcVersion>-<loader>` branch is discovered automatically.

How it works:
1. Reads `revel_lib_version` from your mod's `gradle.properties` to determine the compatible range `[x.y.z.a, x.y.(z+1).a)`.
2. Checks the `<mcVersion>-<loader>` branch's `gradle.properties` on GitHub (`reveltechnologies/Revel-Lib`). If the branch version is lower than required (or missing), it prints a warning and stops.
3. Searches GitHub Releases in `[x.y.z.a, x.y.(z+1).a)` from highest to lowest for a matching `revel_lib-<version>-<mcVersion>-<loader>.jar` asset, falling back to older releases in range if the newest one doesn't have that asset.
4. Downloads the matched Revel Lib JAR (cached under `.gradle/revel-runclient/jars/`) and stages both it and your built mod JAR into `run/mods/`.
5. Generates a lightweight loader client harness under `.gradle/revel-runclient/launcher/<mcVersion>-<loader>/` (or uses `gradle/runclient-harness.gradle` from that branch if present) and launches Minecraft using your `run/` folder.
- If a compatible `revel_lib-<version>-<mcVersion>-<loader>.jar` is already present in `run/mods/`, it is reused directly without re-searching GitHub Releases or replacing it (only your mod's JAR is updated).

## Building the Common Mod JAR

To build `<mod_id>-<version>-common.jar` into `build/libs/`:

```bash
./gradlew buildCommon
```

Aliases: `./gradlew buildcommon`, `./gradlew commonJar`.

## Common Pitfalls and Tips

- **Missing `META-INF/services` entry:** If your `onInitialize()` never runs, confirm the file path is exactly `src/main/resources/META-INF/services/com.reveltechnologies.revel_lib.api.RevelLibMod` and contains no typos or extra blank lines.
- **Invalid `ResourceId` characters:** Namespaces must match `[a-z0-9_.-]+` and paths must match `[a-z0-9/._-]+`. Uppercase letters and spaces throw `IllegalArgumentException`.
- **`ResourceId.parse` without a colon:** Calling `ResourceId.parse("stone")` silently produces `minecraft:stone`. Always include your mod namespace when parsing mod IDs.
- **`Direction.clockWise()` / `counterClockWise()` on vertical faces:** Calling these on `UP` or `DOWN` returns `this` unchanged rather than throwing.
- **`DataTag` mutability on `getTag`:** When a key is missing, `getTag(key)` returns a fresh unattached `DataTag`—mutating it does not insert it into the parent tag unless you call `putTag(key, subTag)`.
- **Nullable `DataTag` getters:** Unlike numeric/string/boolean getters, `getUuid`, `getBlockPos`, and `getResourceId` return `null` when missing or invalid. Always null-check before using them.

---

**Next:** [Custom Blocks](Custom-Blocks) | [Configuration & Commands](Configuration-and-Commands)
