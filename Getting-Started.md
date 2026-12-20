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

## 4. Running a Loader Client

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

## 5. Building the Common Mod JAR

To build `<mod_id>-<version>-common.jar` into `build/libs/`:

```bash
./gradlew buildCommon
```

Aliases: `./gradlew buildcommon`, `./gradlew commonJar`.
