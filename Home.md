# Revel Lib Documentation

**Revel Lib** is a cross-loader Minecraft library mod providing a unified, domain-agnostic Java API (`common-api`) that runs across **Forge**, **NeoForge**, and **Fabric** without loader-specific code in your common module.

## Documentation Index

- [Getting Started](Getting-Started) — Dependency setup, `RevelLibMod`, `RegistryService`, and core types (`ResourceId`, `BlockPos`, `Vec3`, `Direction`, `InteractionResult`).
- [Custom Blocks](Custom-Blocks) — `BlockSettings`, custom hitboxes (`BlockShape`, `VoxelBox`), models/textures (`BlockModelSpec`), render layers, sound groups, mining tools/tiers, block state properties, and lifecycle hooks.
- [Custom Items](Custom-Items) — `ItemSettings`, durability, rarity, food & status effects, fuel, models, sounds, particles, tooltips, and usage hooks.
- [Creative Tabs](Creative-Tabs) — `CreativeTabSettings`, `CreativeTabEntry`, explicit sort order, `before`/`after` anchoring, visibility, and adding to vanilla tabs.
- [Sounds & Particles](Sounds-and-Particles) — `SoundEventSettings`, `ParticleSettings`, and `ParticleSpawnSpec`.
- [Block Entities & Dynamic Rendering](Block-Entities-and-Rendering) — `BlockEntityInstance`, `BlockEntityTypeSettings`, `DataTag` persistence, and `BlockEntityRenderer` (`PartTransform`, `RenderCommand`).
- [Capabilities, Wires & Block Graphs](Capabilities-and-Wires) — Sided capabilities, `BlockConnectionSpec` (`SURFACE_WIRE` / `PIPE_3D`), and `findConnectedBlocks`.
- [World & Raycasting](World-and-Raycasting) — `WorldAccess` (time, weather, sun angle, light, redstone), `Vec3`, `RayFilter`, `RayHitResult`, `isAngleClear`, and `isDirectionClear`.
- [UI, Screens & Networking](UI-and-Screens) — `ScreenHandler`, `ScreenSettings`, all `UiWidget` types, `NetworkService`, and `PacketHandler`.
- [Unified Assets & Auto-Resources](Unified-Assets) — Single-folder `assets/<modid>/revel/` Blockbench models & PNGs (`BlockbenchModelSpec`), `BlockModelSpec.surfaceWire()`, declarative `BlockLootSpec`, and `AutoResourceGenerator`.
