# Sounds & Particles

## Custom Sounds

```java
SoundEventSettings sound = SoundEventSettings.builder()
        .subtitleKey("subtitles.mymod.wand_cast")
        .addSoundFile(ResourceId.of("mymod", "wand_cast"))
        .build();

RegistryService.INSTANCE.registerSound(ResourceId.of("mymod", "wand_cast"), sound);
```

## Custom Particles

```java
ParticleSettings particle = ParticleSettings.builder()
        .addTexture(ResourceId.of("mymod", "sparkle"))
        .lifetimeTicks(30)
        .gravity(-0.02f)
        .size(0.15f)
        .tintRgb(0x66CCFF)
        .build();

RegistryService.INSTANCE.registerParticle(ResourceId.of("mymod", "sparkle"), particle);
```
