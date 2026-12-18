# Getting Started

Implement `RevelLibMod` in your common module and register your content through `RegistryService.INSTANCE`:

```java
package com.example.mymod;

import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.RevelLibMod;

public class MyMod implements RevelLibMod {
    public static final String MOD_ID = "mymod";

    @Override
    public void onInitialize() {
        RegistryService registry = RegistryService.INSTANCE;
        // Register sounds, particles, blocks, items, and creative tabs here
    }
}
```

Register your `RevelLibMod` implementation in `META-INF/services/com.reveltechnologies.revel_lib.api.RevelLibMod`.
