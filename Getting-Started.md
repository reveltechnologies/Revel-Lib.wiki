# Getting Started

## 1. Gradle Setup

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
    implementation "com.reveltechnologies.revel_lib:common-api:1.0.0.3"
}
```

## 2. Entrypoint (`RevelLibMod`)

Implement `RevelLibMod` in your common module:

```java
package com.example.mymod;

import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.RevelLibMod;

public class MyMod implements RevelLibMod {
    public static final String MOD_ID = "mymod";

    @Override
    public void onInitialize() {
        RegistryService registry = RegistryService.INSTANCE;
        // Register sounds, particles, blocks, items, block entities, screens, and creative tabs
    }
}
```

Register your implementation in `src/main/resources/META-INF/services/com.reveltechnologies.revel_lib.api.RevelLibMod`:

```text
com.example.mymod.MyMod
```

## 3. Core Types

| Type | Description |
| :--- | :--- |
| `ResourceId` | `namespace:path` identifier (`ResourceId.of("mymod", "stone")`, `ResourceId.minecraft("flame")`, `ResourceId.parse("mymod:stone")`). |
| `BlockPos` | Immutable 3D integer coordinates (`x, y, z`) with `.offset(dx, dy, dz)` and `.relative(Direction, distance)`. |
| `Vec3` | Immutable 3D double vector with `.blockCenter(pos)`, `.fromDirection(dir)`, `.fromAngles(pitch, yaw)`, `.add(...)`, `.scale(...)`, `.normalize()`, `.distanceTo(...)`. |
| `Direction` | `DOWN`, `UP`, `NORTH`, `SOUTH`, `WEST`, `EAST` with `stepX/Y/Z()` and `.opposite()`. |
| `InteractionResult` | `SUCCESS`, `CONSUME`, `PASS`, `FAIL` with `.consumesAction()`. |
