# Creative Tabs

Use `CreativeTabSettings.builder(...)` and `CreativeTabEntry` to create custom creative mode tabs with full control over item ordering, relative anchoring (`before`/`after`), tab placement, search bars, and custom backgrounds.

## Creating a Custom Tab

```java
ResourceId tabId = ResourceId.of("mymod", "main_tab");

CreativeTabSettings tab = CreativeTabSettings.builder("itemGroup.mymod.main", ResourceId.of("mymod", "pedestal"))
        .searchBar()
        .tabAfter(ResourceId.minecraft("building_blocks"))
        // Explicit sort order (lower numbers appear first)
        .addEntry(ResourceId.of("mymod", "magic_wand"), 10)
        .addEntry(ResourceId.of("mymod", "pedestal"), 0)
        // Relative anchoring
        .addAfter(ResourceId.of("mymod", "pedestal"), ResourceId.of("mymod", "crystal"))
        // Full per-entry options (count, visibility, order)
        .addEntry(CreativeTabEntry.builder(ResourceId.of("mymod", "secret_relic"))
                .order(50)
                .count(1)
                .visibility(CreativeTabEntry.Visibility.PARENT_TAB_ONLY)
                .build())
        .build();

RegistryService.INSTANCE.registerCreativeTab(tabId, tab);
```

## Adding Items to Existing (or Vanilla) Tabs

```java
RegistryService.INSTANCE.addToCreativeTab(
        ResourceId.minecraft("tools_and_utilities"),
        CreativeTabEntry.after(ResourceId.minecraft("diamond_pickaxe"), ResourceId.of("mymod", "magic_wand"))
);
```
