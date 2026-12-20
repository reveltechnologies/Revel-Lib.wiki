[← Back to Wiki Home](Home)

# Creative Tabs

Create custom creative mode tabs and inject items into existing or vanilla tabs using `CreativeTabSettings` and `CreativeTabEntry`. Revel Lib handles explicit sort ordering, relative `before`/`after` anchoring, stack counts, visibility flags, tab placement, search bars, and custom backgrounds.

## On This Page

- [Quick Start](#quick-start)
- [CreativeTabSettings Reference](#creativetabsettings-reference)
- [CreativeTabEntry Reference](#creativetabentry-reference)
  - [Visibility & AnchorPosition Enums](#visibility--anchorposition-enums)
- [How Ordering & Anchoring Work](#how-ordering--anchoring-work)
- [Adding Entries to Existing or Vanilla Tabs](#adding-entries-to-existing-or-vanilla-tabs)
- [Practical Recipes](#practical-recipes)
- [Common Pitfalls & Tips](#common-pitfalls--tips)

## Quick Start

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.item.CreativeTabEntry;
import com.reveltechnologies.revel_lib.api.item.CreativeTabSettings;

ResourceId tabId = ResourceId.of("mymod", "main_tab");

CreativeTabSettings tab = CreativeTabSettings.builder("itemGroup.mymod.main", ResourceId.of("mymod", "pedestal"))
        .searchBar()
        .tabAfter(ResourceId.minecraft("building_blocks"))
        .addEntry(ResourceId.of("mymod", "pedestal"), 0)
        .addEntry(ResourceId.of("mymod", "magic_wand"), 10)
        .addAfter(ResourceId.of("mymod", "pedestal"), ResourceId.of("mymod", "crystal"))
        .addEntry(CreativeTabEntry.builder(ResourceId.of("mymod", "secret_relic"))
                .order(50)
                .count(1)
                .visibility(CreativeTabEntry.Visibility.PARENT_TAB_ONLY)
                .build())
        .build();

RegistryService.INSTANCE.registerCreativeTab(tabId, tab);
```

## `CreativeTabSettings` Reference

Create a builder with `CreativeTabSettings.builder(String titleKey, ResourceId iconItemId)` (both arguments must be non-null).

| Builder Method | Parameters | Default | Notes |
| --- | --- | --- | --- |
| `backgroundTexture` | `(ResourceId backgroundTexture)` | `null` | Custom creative screen background texture. |
| `searchBar` | `(boolean searchBar)` / `()` | `false` | Enables the tab's search bar. No-arg overload sets `true`. |
| `hideTitle` | `(boolean hideTitle)` | `false` | Hides the title label rendered above the grid. |
| `alignedRight` | `(boolean alignedRight)` | `false` | Aligns the tab icon to the right side of the creative menu. |
| `tabBefore` | `(ResourceId otherTabId)` | `null` | Positions this tab before another tab. |
| `tabAfter` | `(ResourceId otherTabId)` | `null` | Positions this tab after another tab. |
| `addEntry` | `(ResourceId itemId)` | — | Appends `CreativeTabEntry.of(itemId)` (`order = 0`, `count = 1`). |
| `addEntry` | `(ResourceId itemId, int order)` | — | Appends `CreativeTabEntry.ordered(itemId, order)`. |
| `addEntry` | `(CreativeTabEntry entry)` | — | Appends a fully configured entry (non-null required). |
| `addEntries` | `(ResourceId... itemIds)` | — | Appends multiple unordered entries. |
| `addBefore` | `(ResourceId targetItemId, ResourceId itemId)` | — | Anchors `itemId` before `targetItemId`. |
| `addAfter` | `(ResourceId targetItemId, ResourceId itemId)` | — | Anchors `itemId` after `targetItemId`. |
| `entries` | `(List<CreativeTabEntry> entries)` | empty list | Clears existing entries and adds all from the list. |

Accessor methods: `titleKey()`, `iconItemId()`, `backgroundTexture()`, `searchBar()`, `hideTitle()`, `alignedRight()`, `tabBefore()`, `tabAfter()`, `entries()`, and `resolvedEntries()`.

## `CreativeTabEntry` Reference

`CreativeTabEntry` is an immutable record:

```java
public record CreativeTabEntry(
        ResourceId itemId,
        int order,
        int count,
        Visibility visibility,
        ResourceId anchorItemId,
        AnchorPosition anchorPosition
)
```

Validation in the compact constructor:
- `itemId`, `visibility`, and `anchorPosition` must be non-null.
- `count` must be in `[1, 99]`.
- When `anchorPosition != AnchorPosition.NONE`, `anchorItemId` must be non-null.

Static factory methods:

| Factory Method | Resulting Values |
| --- | --- |
| `of(ResourceId itemId)` | `order = 0`, `count = 1`, `visibility = PARENT_AND_SEARCH_TABS`, no anchor. |
| `ordered(ResourceId itemId, int order)` | Explicit `order`, `count = 1`, `visibility = PARENT_AND_SEARCH_TABS`, no anchor. |
| `before(ResourceId anchorItemId, ResourceId itemId)` | `AnchorPosition.BEFORE` relative to `anchorItemId`. |
| `after(ResourceId anchorItemId, ResourceId itemId)` | `AnchorPosition.AFTER` relative to `anchorItemId`. |
| `builder(ResourceId itemId)` | Returns `CreativeTabEntry.Builder`. |

`CreativeTabEntry.Builder` methods: `order(int)` (default `0`), `count(int)` (default `1`), `visibility(Visibility)` (default `PARENT_AND_SEARCH_TABS`), `before(ResourceId targetItemId)`, `after(ResourceId targetItemId)`, `build()`.

### `Visibility` & `AnchorPosition` Enums

| Enum | Constants |
| --- | --- |
| `CreativeTabEntry.Visibility` | `PARENT_AND_SEARCH_TABS`, `PARENT_TAB_ONLY`, `SEARCH_TAB_ONLY` |
| `CreativeTabEntry.AnchorPosition` | `NONE`, `BEFORE`, `AFTER` |

## How Ordering & Anchoring Work

`CreativeTabSettings#resolvedEntries()` computes the final ordered list in two passes:

1. **Unanchored pass**: All entries with `AnchorPosition.NONE` are placed into `base` and sorted by `order` ascending (lower numbers appear first; ties preserve insertion order because Java's `List.sort` is stable).
2. **Anchored pass**: Each entry with `BEFORE` or `AFTER` is scanned in insertion order against `base`:
   - If `anchorItemId` is found in `base`, the entry is inserted immediately before or after it.
   - If `anchorItemId` is **not** found in `base`, the entry is appended to the end of `base`.

## Adding Entries to Existing or Vanilla Tabs

Use `RegistryService.INSTANCE.addToCreativeTab(...)` to insert entries into tabs registered by Minecraft or another mod:

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.item.CreativeTabEntry;

RegistryService.INSTANCE.addToCreativeTab(
        ResourceId.minecraft("tools_and_utilities"),
        CreativeTabEntry.after(ResourceId.minecraft("diamond_pickaxe"), ResourceId.of("mymod", "magic_wand"))
);
```

There are two overloads on `RegistryService`:
- `addToCreativeTab(ResourceId tabId, List<CreativeTabEntry> entries)`
- `addToCreativeTab(ResourceId tabId, CreativeTabEntry... entries)`

Alternatively, setting `.creativeTab(tabId)` directly on `BlockSettings.Builder` or `ItemSettings.Builder` associates a single item or block item with that tab during registration.

## Practical Recipes

### Searchable Tab with Grouped Sections

```java
CreativeTabSettings tab = CreativeTabSettings.builder("itemGroup.mymod.machines", ResourceId.of("mymod", "generator"))
        .searchBar()
        .tabAfter(ResourceId.minecraft("redstone_blocks"))
        // Section 1: Machines (0–99)
        .addEntry(ResourceId.of("mymod", "generator"), 0)
        .addEntry(ResourceId.of("mymod", "crusher"), 10)
        // Section 2: Components (100–199)
        .addEntry(ResourceId.of("mymod", "copper_coil"), 100)
        .addEntry(ResourceId.of("mymod", "circuit_board"), 110)
        .build();
```

### Search-Only Variant Entry

```java
CreativeTabEntry hiddenVariant = CreativeTabEntry.builder(ResourceId.of("mymod", "debug_wrench"))
        .visibility(CreativeTabEntry.Visibility.SEARCH_TAB_ONLY)
        .build();
```

## Common Pitfalls & Tips

- **Chained anchors**: Because `resolvedEntries()` inserts anchored entries sequentially into `base`, anchoring entry B after entry A works only if A is unanchored or was added to `entries` before B.
- **Missing anchor target**: If `anchorItemId` is not present in `base` yet, `resolvedEntries()` silently appends the entry to the end of the tab instead of throwing.
- **Stack counts**: `CreativeTabEntry#count` accepts `1..99`; passing `0` or `> 99` throws `IllegalArgumentException`.

**Previous:** [Custom Items](Custom-Items) | **Next:** [Block Entities & Rendering](Block-Entities-and-Rendering)
