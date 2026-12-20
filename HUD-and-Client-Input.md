[← Back to Wiki Home](Home)

# HUD & Client Input

Revel Lib lets you register look-based HUD overlays (info lines, progress bars, block wireframe highlights, and ambient/trigger audio) and client key mappings without writing loader-specific client event hooks.

## On This Page

- [Quick Start](#quick-start)
- [HUD Overlays (`HudOverlayProvider`, `HudLookContext`, `HudOverlaySpec`)](#hud-overlays-hudoverlayprovider-hudlookcontext-hudoverlayspec)
  - [`HudOverlayProvider`](#hudoverlayprovider)
  - [`HudLookContext`](#hudlookcontext)
  - [`HudOverlaySpec`](#hudoverlayspec)
  - [Nested Spec Records](#nested-spec-records)
- [Client Utilities (`ClientService`)](#client-utilities-clientservice)
- [Key Mappings (`KeyMappingSpec` & `KeyCodes`)](#key-mappings-keymappingspec--keycodes)
- [Practical Recipes](#practical-recipes)
- [Common Pitfalls & Tips](#common-pitfalls--tips)

## Quick Start

Register a look-based HUD overlay with `RegistryService.INSTANCE.registerHudOverlay(...)` and a keybind with `RegistryService.INSTANCE.registerKeyMapping(...)`.

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.client.ClientService;
import com.reveltechnologies.revel_lib.api.client.KeyCodes;
import com.reveltechnologies.revel_lib.api.client.KeyMappingSpec;
import com.reveltechnologies.revel_lib.api.hud.HudOverlaySpec;

import java.util.Optional;

RegistryService.INSTANCE.registerHudOverlay(
        ResourceId.of("mymod", "scanner_hud"),
        ctx -> {
            if (ctx.mainHand().isEmpty()) {
                return Optional.empty();
            }
            return Optional.of(HudOverlaySpec.builder("Scanner")
                    .accentColor(0x66E0FF)
                    .addLine("Block: " + ctx.lookedPos().x() + ", " + ctx.lookedPos().y() + ", " + ctx.lookedPos().z(), 0xFFFFFF)
                    .addBar("Signal", 0.75f, 0x33CC66)
                    .addHighlight(ctx.lookedPos(), 0x66E0FF, 0.5f, false)
                    .build());
        }
);

RegistryService.INSTANCE.registerKeyMapping(KeyMappingSpec.of(
        ResourceId.of("mymod", "toggle_scanner"),
        "key.mymod.toggle_scanner",
        "key.categories.mymod",
        KeyCodes.KEY_R,
        () -> ClientService.INSTANCE.displayOverlayMessage("Scanner toggled!")
));
```

## HUD Overlays (`HudOverlayProvider`, `HudLookContext`, `HudOverlaySpec`)

Package: `com.reveltechnologies.revel_lib.api.hud`

### `HudOverlayProvider`

Functional interface registered via `RegistryService.INSTANCE.registerHudOverlay(ResourceId, HudOverlayProvider)` or `registerHudOverlay(String modId, String name, HudOverlayProvider)`.

```java
@FunctionalInterface
public interface HudOverlayProvider {
    Optional<HudOverlaySpec> evaluate(HudLookContext context);
}
```

Return `Optional.empty()` when the overlay should not be rendered for the current target or equipment.

### `HudLookContext`

Record passed into `HudOverlayProvider.evaluate(...)` describing the block the player is looking at and their equipped items.

| Component / Method | Type | Notes |
| --- | --- | --- |
| `world` | `WorldAccess` | Non-null world instance. |
| `lookedPos` | `BlockPos` | Non-null block position under the crosshair. |
| `lookedFace` | `Direction` | Face being targeted (may be `null`). |
| `mainHand` | `ItemStackData` | `null` is normalized to `ItemStackData.EMPTY`. |
| `offHand` | `ItemStackData` | `null` is normalized to `ItemStackData.EMPTY`. |
| `equipment` | `Map<EquipmentSlot, ItemStackData>` | `null` is normalized to `Map.of()`; defensively copied via `Map.copyOf(...)`. |
| `equipment(EquipmentSlot slot)` | `ItemStackData` | Returns the stack in `slot` or `ItemStackData.EMPTY` if absent. |

### `HudOverlaySpec`

Immutable overlay descriptor built via `HudOverlaySpec.builder(String title)`.

| Accessor | Return Type | Default | Description |
| --- | --- | --- | --- |
| `title()` | `String` | *(required)* | Overlay header text (non-null). |
| `accentColorRgb()` | `int` | `0x66E0FF` | Accent RGB color (masked `& 0xFFFFFF`). |
| `lines()` | `List<HudLine>` | `List.of()` | Ordered text lines. |
| `bars()` | `List<HudBar>` | `List.of()` | Ordered progress bars. |
| `highlights()` | `List<WireframeHighlight>` | `List.of()` | World-space block wireframe highlights. |
| `ambientSoundId()` | `ResourceId` | `null` | Optional ambient sound while overlay is active. |
| `ambientVolume()` | `float` | `0.12f` | Ambient sound volume. |
| `ambientPitch()` | `float` | `1.0f` | Ambient sound pitch. |
| `triggerSoundId()` | `ResourceId` | `null` | Optional one-shot sound when `triggerActive()` is `true`. |
| `triggerVolume()` | `float` | `0.35f` | Trigger sound volume. |
| `triggerPitch()` | `float` | `1.0f` | Trigger sound pitch. |
| `triggerActive()` | `boolean` | `false` | Whether the trigger sound should fire. |

**`HudOverlaySpec.Builder` methods:**

| Method | Description |
| --- | --- |
| `new Builder(String title)` / `HudOverlaySpec.builder(String title)` | Creates a builder with non-null `title`. |
| `accentColor(int colorRgb)` | Sets accent color (`colorRgb & 0xFFFFFF`). |
| `addLine(String text, int colorRgb)` | Appends a `HudLine`. |
| `addBar(String label, float ratio, int fillColorRgb)` | Appends a `HudBar` (`ratio` clamped to `[0.0f, 1.0f]`). |
| `addHighlight(BlockPos pos, int colorRgb, float alpha, boolean throughWalls)` | Appends a `WireframeHighlight` (`alpha` clamped to `[0.0f, 1.0f]`). |
| `ambientSound(ResourceId soundId, float volume, float pitch)` | Configures the ambient sound. |
| `triggerSound(ResourceId soundId, float volume, float pitch)` | Configures the trigger sound. |
| `triggerActive(boolean triggerActive)` | Sets whether the trigger sound is active. |
| `build()` | Returns an immutable `HudOverlaySpec`. |

### Nested Spec Records

| Record | Components | Validation |
| --- | --- | --- |
| `HudOverlaySpec.HudLine` | `(String text, int colorRgb)` | `text` non-null; `colorRgb & 0xFFFFFF`. |
| `HudOverlaySpec.HudBar` | `(String label, float ratio, int fillColorRgb)` | `label` non-null; `ratio` clamped to `[0.0f, 1.0f]`; `fillColorRgb & 0xFFFFFF`. |
| `HudOverlaySpec.WireframeHighlight` | `(BlockPos pos, int colorRgb, float alpha, boolean throughWalls)` | `pos` non-null; `colorRgb & 0xFFFFFF`; `alpha` clamped to `[0.0f, 1.0f]`. |

## Client Utilities (`ClientService`)

Package: `com.reveltechnologies.revel_lib.api.client.ClientService`

`ClientService.INSTANCE` is loaded via `ServiceLoader`. On dedicated servers or unimplemented adapters, its default methods return safe no-op values (`false`, `Optional.empty()`, or do nothing).

| Method | Return Type | Default Behavior | Description |
| --- | --- | --- | --- |
| `isKeyDown(ResourceId keyMappingId)` | `boolean` | `false` | Returns `true` while the registered key mapping is held down. |
| `isScreenOpen()` | `boolean` | `false` | Returns `true` if any GUI screen is currently open. |
| `displayOverlayMessage(String text)` | `void` | no-op | Shows a short action-bar overlay message above the hotbar. |
| `localPlayer()` | `Optional<PlayerAccess>` | `Optional.empty()` | Returns the client's local player if available. |

## Key Mappings (`KeyMappingSpec` & `KeyCodes`)

Package: `com.reveltechnologies.revel_lib.api.client`

### `KeyMappingSpec`

Record registered with `RegistryService.INSTANCE.registerKeyMapping(KeyMappingSpec)`.

| Component | Type | Validation / Notes |
| --- | --- | --- |
| `id` | `ResourceId` | Non-null unique mapping ID. |
| `translationKey` | `String` | Non-null translation key for the Controls screen label. |
| `categoryKey` | `String` | Non-null translation key for the Controls screen category. |
| `defaultKeyCode` | `int` | GLFW key code (see `KeyCodes`). |
| `onPress` | `Runnable` | `null` is normalized to a no-op `() -> {}`. |

**Factory method:**

- `KeyMappingSpec.of(ResourceId id, String translationKey, String categoryKey, int defaultKeyCode, Runnable onPress)`

### `KeyCodes`

Final constants class containing standard GLFW key codes:

| Constant | Value | Constant | Value |
| --- | --- | --- | --- |
| `KEY_UNKNOWN` | `-1` | `KEY_SPACE` | `32` |
| `KEY_A` – `KEY_Z` | `65` – `90` | `KEY_ESCAPE` | `256` |
| `KEY_ENTER` | `257` | `KEY_TAB` | `258` |
| `KEY_BACKSPACE` | `259` | `KEY_LEFT_SHIFT` | `340` |
| `KEY_LEFT_CONTROL` | `341` | `KEY_LEFT_ALT` | `342` |
| `KEY_RIGHT_SHIFT` | `344` | `KEY_RIGHT_CONTROL` | `345` |
| `KEY_RIGHT_ALT` | `346` | | |

## Practical Recipes

### Helmet-Gated Diagnostic HUD with Audio Cue

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.hud.HudOverlaySpec;
import com.reveltechnologies.revel_lib.api.item.EquipmentSlot;
import com.reveltechnologies.revel_lib.api.item.ItemStackData;

import java.util.Optional;

ResourceId gogglesId = ResourceId.of("mymod", "tech_goggles");
ResourceId humSound = ResourceId.of("mymod", "scanner_hum");
ResourceId alertSound = ResourceId.of("mymod", "scanner_alert");

RegistryService.INSTANCE.registerHudOverlay(ResourceId.of("mymod", "goggles_hud"), ctx -> {
    ItemStackData helmet = ctx.equipment(EquipmentSlot.HEAD);
    if (helmet.isEmpty() || !gogglesId.equals(helmet.itemId())) {
        return Optional.empty();
    }

    boolean critical = true; // Replace with real block/world check
    return Optional.of(HudOverlaySpec.builder("Diagnostics")
            .accentColor(critical ? 0xFF4444 : 0x66E0FF)
            .addLine("Target face: " + ctx.lookedFace(), 0xDDDDDD)
            .addBar("Integrity", critical ? 0.15f : 0.90f, critical ? 0xFF4444 : 0x33CC66)
            .addHighlight(ctx.lookedPos(), critical ? 0xFF4444 : 0x66E0FF, 0.6f, true)
            .ambientSound(humSound, 0.08f, 1.0f)
            .triggerSound(alertSound, 0.4f, 1.2f)
            .triggerActive(critical)
            .build());
});
```

### Guarding a Keybind Action Against Open Screens

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.client.ClientService;
import com.reveltechnologies.revel_lib.api.client.KeyCodes;
import com.reveltechnologies.revel_lib.api.client.KeyMappingSpec;

ResourceId dashKey = ResourceId.of("mymod", "dash");

RegistryService.INSTANCE.registerKeyMapping(KeyMappingSpec.of(
        dashKey,
        "key.mymod.dash",
        "key.categories.mymod",
        KeyCodes.KEY_V,
        () -> {
            if (ClientService.INSTANCE.isScreenOpen()) {
                return;
            }
            if (ClientService.INSTANCE.localPlayer().isPresent()) {
                ClientService.INSTANCE.displayOverlayMessage("Dash!");
            }
        }
));
```

## Common Pitfalls & Tips

- **Check `ctx.lookedFace()` for `null`:** `HudLookContext` requires non-null `world` and `lookedPos`, but `lookedFace` can be `null`.
- **Use `ctx.equipment(slot)` instead of map lookups:** It safely returns `ItemStackData.EMPTY` when nothing is equipped in that slot.
- **Avoid heavy work in `HudOverlayProvider.evaluate`:** It runs while rendering the player's HUD; return `Optional.empty()` early when the player isn't holding or wearing the required item.
- **Keep `ClientService` calls safe on dedicated servers:** `ClientService.INSTANCE` defaults to no-op/empty responses if no client adapter is bound, but gameplay mutations should still be triggered via [UI & Screens](UI-and-Screens) networking (`NetworkService`).

---

**Previous:** [UI & Screens](UI-and-Screens) | **Next:** [Sounds & Particles](Sounds-and-Particles)
