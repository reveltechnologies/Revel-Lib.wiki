# Capabilities, Wires & Block Graphs

Revel Lib stays domain-agnostic by providing generic primitives that any mod can use to build energy, fluid, mana, heat, or signal networks:

## Sided Capabilities

Any `BlockEntityInstance` can expose custom interfaces via `getCapability(ResourceId capabilityId, Direction side)`, and any block or entity can query neighbors via `world.getCapability(pos, capabilityId, side)`.

## Connectable Wires & Pipes

Use `BlockConnectionSpec` on `BlockSettings` to create surface wires (like redstone dust that can climb blocks) or 3D pipes that dynamically connect to matching neighbor blocks:

```java
BlockSettings wire = BlockSettings.builder()
        .instabreak()
        .noCollision()
        .renderLayer(BlockRenderLayer.CUTOUT)
        .connection(BlockConnectionSpec.builder(BlockConnectionSpec.Form.SURFACE_WIRE)
                .climbBlocks(true)
                .connectsTo(id -> id.namespace().equals("mymod"))
                .build())
        .build();
```

## Traversing Connected Networks

Call `world.findConnectedBlocks(startPos, blockId -> ..., maxNodes)` to discover all connected wires, pipes, or machines in a graph and aggregate whatever custom data your mod tracks.
