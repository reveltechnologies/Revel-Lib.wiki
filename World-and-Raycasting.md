# World & Raycasting

`WorldAccess` provides a loader-agnostic view of the world for block entities, block/item behaviors, and screens.

## World Queries

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `isClientSide()` | `boolean` | `true` on client, `false` on logical server. |
| `getGameTime()` | `long` | Total world ticks elapsed. |
| `getDayTime()` | `long` | Time of day in ticks (`0`–`24000`). |
| `isDay()` / `isNight()` | `boolean` | Current day/night state. |
| `isRaining()` / `isThundering()` | `boolean` | Current weather state. |
| `getSunAngle()` | `float` | Sun angle in degrees. |
| `canSeeSky(pos)` | `boolean` | Whether the position has direct sky access. |
| `getSkyLight(pos)` / `getBlockLight(pos)` | `int` | Light levels (`0`–`15`). |
| `getRedstoneSignal(pos)` / `getRedstoneSignal(pos, side)` | `int` | Incoming redstone power (`0`–`15`), total or from a specific `Direction`. |
| `getBlockId(pos)` | `ResourceId` | Block ID at `pos`. |
| `getBlockState(pos)` | `BlockStateSnapshot` | Snapshot of custom block state properties at `pos`. |
| `isAir(pos)` / `isBlockSolid(pos)` / `isBlockOpaque(pos)` | `boolean` | Block state checks at `pos`. |
| `getBlockEntity(pos)` | `Optional<BlockEntityInstance>` | Block entity at `pos` if present. |
| `getCapability(pos, capId, side)` | `Optional<T>` | Queries a sided capability on the block entity at `pos`. |
| `findConnectedBlocks(start, filter, maxNodes)` | `Set<BlockPos>` | BFS traversal of connected blocks matching `filter`. |

## World Mutations & Effects

- `setBlock(pos, blockId)` — Replaces the block at `pos`.
- `setBlockStateProperty(pos, property, value)` — Updates a single `BlockStateProperty` on the block at `pos`.
- `markDirty(pos)` — Marks the block entity for saving.
- `syncBlockEntity(pos)` — Triggers a `writeSyncData` / `readSyncData` sync to tracking clients.
- `playSound(pos, soundId, volume, pitch)` — Plays a sound at `pos`.
- `spawnParticle(particleId, x, y, z, vx, vy, vz)` — Spawns a particle in the world.

## Generic Raycasting & Clear-Path Checks

Use `RayFilter` to control what blocks stop a ray:
- `RayFilter.SOLID` — Stops on any solid collision shape.
- `RayFilter.OPAQUE` — Stops on light-blocking blocks (ignores glass, air, etc.).
- `RayFilter.NON_AIR` — Stops on any non-air block.
- `RayFilter.FLUIDS` — Stops on fluids as well as solid blocks.

```java
// Check if the path straight up from a block has no solid blocks (up to 320 blocks)
boolean skyClear = world.isDirectionClear(pos, Direction.UP, 320, RayFilter.SOLID);

// Check if a specific pitch/yaw angle forward from a block is unobstructed
boolean angleClear = world.isAngleClear(pos, -45.0f, 0.0f, 64.0, RayFilter.OPAQUE);

// Full raycast returning RayHitResult (hit, blockPos, blockId, hitFace, hitLocation, distance)
RayHitResult hit = world.raycastFromBlock(pos, -45.0f, 0.0f, 64.0, RayFilter.SOLID);
if (hit.hit()) {
    ResourceId hitBlock = hit.blockId();
}
```
