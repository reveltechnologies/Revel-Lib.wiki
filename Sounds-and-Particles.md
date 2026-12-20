[← Back to Wiki Home](Home)

# Sounds & Particles

Revel Lib provides compact, immutable specs in `com.reveltechnologies.revel_lib.api.media` for registering custom sound events and particles, describing particle spawn behavior, and configuring 3D beam effects.

## On This Page

- [Quick Start](#quick-start)
- [Sounds (`SoundEventSettings`)](#sounds-soundeventsettings)
- [Particles (`ParticleSettings`)](#particles-particlesettings)
- [Particle Spawning (`ParticleSpawnSpec`)](#particle-spawning-particlespawnspec)
- [Beam Effects (`BeamEffectSpec`)](#beam-effects-beameffectspec)
- [Practical Recipes](#practical-recipes)
- [Common Pitfalls & Tips](#common-pitfalls--tips)

## Quick Start

Register sounds and particles via `RegistryService.INSTANCE`:

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.media.ParticleSettings;
import com.reveltechnologies.revel_lib.api.media.SoundEventSettings;

SoundEventSettings sound = SoundEventSettings.builder()
        .subtitleKey("subtitles.mymod.wand_cast")
        .addSoundFile(ResourceId.of("mymod", "wand_cast"))
        .build();

RegistryService.INSTANCE.registerSound(ResourceId.of("mymod", "wand_cast"), sound);

ParticleSettings particle = ParticleSettings.builder()
        .addTexture(ResourceId.of("mymod", "sparkle"))
        .lifetimeTicks(30)
        .gravity(-0.02f)
        .size(0.15f)
        .tintRgb(0x66CCFF)
        .build();

RegistryService.INSTANCE.registerParticle(ResourceId.of("mymod", "sparkle"), particle);
```

## Sounds (`SoundEventSettings`)

Package: `com.reveltechnologies.revel_lib.api.media.SoundEventSettings`

Register with `RegistryService.INSTANCE.registerSound(ResourceId, SoundEventSettings)`, `registerSound(String modId, String name, SoundEventSettings)`, or `registerSound(String modId, String name)` (which uses `SoundEventSettings.defaults()`).

| Accessor | Return Type | Default | Description |
| --- | --- | --- | --- |
| `subtitleKey()` | `String` | `null` | Translation key for closed-caption subtitles. |
| `fixedRange()` | `Float` | `null` | Optional fixed broadcast range (when set, must be `> 0f`). |
| `stream()` | `boolean` | `false` | Whether to stream audio from disk (recommended for music/long tracks). |
| `attenuationDistance()` | `int` | `16` | Distance over which the sound attenuates (must be `> 0`). |
| `soundFiles()` | `List<ResourceId>` | `List.of()` | Immutable list of sound asset IDs. |

**Factory & Builder methods:**

| Method | Description |
| --- | --- |
| `SoundEventSettings.defaults()` | Returns default settings (`attenuationDistance = 16`, `stream = false`, no subtitle/files/fixedRange). |
| `SoundEventSettings.builder()` | Returns a new `Builder`. |
| `subtitleKey(String subtitleKey)` | Sets the subtitle translation key. |
| `fixedRange(float range)` | Sets fixed range; throws `IllegalArgumentException` if `range <= 0f`. |
| `stream(boolean stream)` | Enables or disables streaming. |
| `attenuationDistance(int distance)` | Sets attenuation distance; throws `IllegalArgumentException` if `distance <= 0`. |
| `addSoundFile(ResourceId soundFile)` | Appends a non-null sound file reference. |
| `soundFiles(List<ResourceId> soundFiles)` | Replaces the sound file list (clears existing entries; ignores `null` list). |
| `build()` | Builds an immutable `SoundEventSettings`. |

## Particles (`ParticleSettings`)

Package: `com.reveltechnologies.revel_lib.api.media.ParticleSettings`

Register with `RegistryService.INSTANCE.registerParticle(ResourceId, ParticleSettings)` or `registerParticle(String modId, String name, ParticleSettings)`.

| Accessor | Return Type | Default | Description |
| --- | --- | --- | --- |
| `overrideLimiter()` | `boolean` | `false` | If `true`, bypasses client particle count limits. |
| `textures()` | `List<ResourceId>` | `List.of()` | Immutable list of texture frame IDs. |
| `lifetimeTicks()` | `int` | `20` | Particle lifetime in ticks (must be `> 0`). |
| `gravity()` | `float` | `0.0f` | Vertical gravity acceleration (negative floats upward). |
| `size()` | `float` | `0.1f` | Render scale (must be `> 0f`). |
| `alpha()` | `float` | `1.0f` | Opacity, clamped to `[0.0f, 1.0f]`. |
| `friction()` | `float` | `0.98f` | Per-tick velocity damping multiplier. |
| `hasPhysics()` | `boolean` | `true` | Whether the particle collides with blocks. |
| `tintRgb()` | `int` | `0xFFFFFF` | RGB tint color, masked with `0xFFFFFF`. |

**Factory & Builder methods:**

| Method | Description |
| --- | --- |
| `ParticleSettings.defaults()` | Returns default settings. |
| `ParticleSettings.builder()` | Returns a new `Builder`. |
| `overrideLimiter(boolean overrideLimiter)` | Controls particle limiter override. |
| `addTexture(ResourceId texture)` | Appends a non-null texture ID. |
| `textures(List<ResourceId> textures)` | Replaces the texture list (clears existing entries; ignores `null` list). |
| `lifetimeTicks(int lifetimeTicks)` | Throws `IllegalArgumentException` if `lifetimeTicks <= 0`. |
| `gravity(float gravity)` | Sets gravity acceleration. |
| `size(float size)` | Throws `IllegalArgumentException` if `size <= 0f`. |
| `alpha(float alpha)` | Clamps to `[0.0f, 1.0f]`. |
| `friction(float friction)` | Sets velocity friction multiplier. |
| `hasPhysics(boolean hasPhysics)` | Enables or disables collision physics. |
| `tintRgb(int rgb)` | Masks color with `0xFFFFFF`. |
| `build()` | Builds an immutable `ParticleSettings`. |

## Particle Spawning (`ParticleSpawnSpec`)

Package: `com.reveltechnologies.revel_lib.api.media.ParticleSpawnSpec`

Record describing how and where a particle should be spawned (for example, ambient block effects).

| Component | Type | Default (Builder) | Validation |
| --- | --- | --- | --- |
| `particleId` | `ResourceId` | *(required)* | Non-null. |
| `chance` | `float` | `1.0f` | Must be in `[0.0f, 1.0f]`. |
| `count` | `int` | `1` | Must be `> 0`. |
| `offsetX`, `offsetY`, `offsetZ` | `double` | `0.5`, `0.5`, `0.5` | Spawn offset. |
| `velocityX`, `velocityY`, `velocityZ` | `double` | `0.0`, `0.0`, `0.0` | Initial velocity. |

**Factory & Builder methods:**

- `ParticleSpawnSpec.of(ResourceId particleId)` — `chance = 1.0f`, `count = 1`, `offset = (0.5, 0.5, 0.5)`, `velocity = (0.0, 0.0, 0.0)`.
- `ParticleSpawnSpec.ambient(ResourceId particleId, float chance, double offsetX, double offsetY, double offsetZ)` — `count = 1`, `velocity = (0.0, 0.02, 0.0)`.
- `ParticleSpawnSpec.builder(ResourceId particleId)` — chainable `chance(float)`, `count(int)`, `offset(double x, double y, double z)`, `velocity(double vx, double vy, double vz)`, `build()`.

## Beam Effects (`BeamEffectSpec`)

Package: `com.reveltechnologies.revel_lib.api.media.BeamEffectSpec`

Record describing a stylized beam effect between two points in the world.

### `BeamEffectSpec.Style`

Enum constants:
- `STRAIGHT`
- `JAGGED`
- `WAVE`
- `HELIX`
- `PARTICLES`

### Record Components & Defaults

| Component | Type | Default (Builder) | Validation |
| --- | --- | --- | --- |
| `style` | `Style` | *(required)* | Non-null. |
| `colorRgb` | `int` | `0xFFFFFF` | Masked with `0xFFFFFF`. |
| `width` | `float` | `0.04f` | Must be `> 0.0f`. |
| `durationTicks` | `int` | `6` | Must be `>= 1`. |
| `amplitude` | `float` | `0.0f` | Must be `>= 0.0f`. |
| `trailParticle` | `ResourceId` | `null` | Optional trailing particle ID. |

**Builder methods (`BeamEffectSpec.builder(Style style)`):**
`colorRgb(int)`, `width(float)`, `durationTicks(int)`, `amplitude(float)`, `trailParticle(ResourceId)`, `build()`.

## Practical Recipes

### Streaming Ambient Sound & Animated Rising Particle

```java
import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.media.ParticleSettings;
import com.reveltechnologies.revel_lib.api.media.ParticleSpawnSpec;
import com.reveltechnologies.revel_lib.api.media.SoundEventSettings;

SoundEventSettings hum = SoundEventSettings.builder()
        .subtitleKey("subtitles.mymod.reactor_hum")
        .attenuationDistance(24)
        .stream(true)
        .addSoundFile(ResourceId.of("mymod", "reactor_hum"))
        .build();
RegistryService.INSTANCE.registerSound(ResourceId.of("mymod", "reactor_hum"), hum);

ParticleSettings ember = ParticleSettings.builder()
        .addTexture(ResourceId.of("mymod", "ember_0"))
        .addTexture(ResourceId.of("mymod", "ember_1"))
        .lifetimeTicks(40)
        .gravity(-0.04f)
        .size(0.12f)
        .alpha(0.85f)
        .friction(0.95f)
        .hasPhysics(false)
        .tintRgb(0xFF8833)
        .overrideLimiter(false)
        .build();
ResourceId emberId = RegistryService.INSTANCE.registerParticle(ResourceId.of("mymod", "ember"), ember);

ParticleSpawnSpec ambientEmber = ParticleSpawnSpec.ambient(emberId, 0.25f, 0.5, 1.0, 0.5);
```

### Lightning-Style Jagged Beam with Particle Trail

```java
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.media.BeamEffectSpec;

BeamEffectSpec arc = BeamEffectSpec.builder(BeamEffectSpec.Style.JAGGED)
        .colorRgb(0x66EEFF)
        .width(0.06f)
        .durationTicks(8)
        .amplitude(0.2f)
        .trailParticle(ResourceId.of("mymod", "sparkle"))
        .build();
```

## Common Pitfalls & Tips

- **Use `stream(true)` for long audio:** Music discs and looping ambience should stream from disk rather than loading fully into memory.
- **Negative `gravity` floats upward:** A value like `-0.02f` makes sparks or smoke rise naturally.
- **Strict bounds on `ParticleSpawnSpec` and `BeamEffectSpec`:** `chance` must be in `[0, 1]`, `count > 0`, `width > 0`, `durationTicks >= 1`, and `amplitude >= 0`.
- **RGB tinting only:** Both `ParticleSettings.tintRgb(...)` and `BeamEffectSpec.colorRgb(...)` strip alpha via `& 0xFFFFFF`. Use `ParticleSettings.alpha(float)` for particle transparency.

---

**Previous:** [HUD & Client Input](HUD-and-Client-Input) | **Next:** [Unified Assets](Unified-Assets)
