[← Back to Wiki Home](Home)

# Configuration & Commands

Revel Lib provides a loader-agnostic configuration system (`ConfigService`, `ConfigSpec`, `ConfigSide`, `ConfigValue`) and a Brigadier-style command tree API (`CommandSpec`, `CommandArgType`, `CommandContext`). Define configs and commands once in your common module and each platform adapter maps them to native loader equivalents.

## On This Page

- [Quick Start](#quick-start)
- [Configuration API](#configuration-api)
- [Commands API](#commands-api)
- [Practical Patterns](#practical-patterns)
- [Common Pitfalls and Tips](#common-pitfalls-and-tips)

## Quick Start

Define a `ConfigSpec`, register it with `ConfigService.INSTANCE` (or `RegistryService.INSTANCE.registerConfig`), and register a command tree with `RegistryService.INSTANCE.registerCommand`:

```java
package com.example.mymod;

import com.reveltechnologies.revel_lib.api.RegistryService;
import com.reveltechnologies.revel_lib.api.RevelLibMod;
import com.reveltechnologies.revel_lib.api.command.CommandArgType;
import com.reveltechnologies.revel_lib.api.command.CommandSpec;
import com.reveltechnologies.revel_lib.api.config.ConfigService;
import com.reveltechnologies.revel_lib.api.config.ConfigSide;
import com.reveltechnologies.revel_lib.api.config.ConfigSpec;
import com.reveltechnologies.revel_lib.api.config.ConfigValue;

public class MyMod implements RevelLibMod {
    public static final String MOD_ID = "mymod";

    public static ConfigValue<Boolean> ENABLE_GREETING;
    public static ConfigValue<Integer> MAX_BONUS;

    @Override
    public void onInitialize() {
        ConfigSpec.Builder config = ConfigSpec.builder(ConfigSide.COMMON)
                .push("general")
                .comment("Show a greeting when running /mymod greet.")
                ;
        ENABLE_GREETING = config.defineBoolean("enableGreeting", true);
        MAX_BONUS = config.comment("Maximum bonus amount.").defineInt("maxBonus", 10, 1, 100);
        config.pop();

        ConfigService.INSTANCE.register(MOD_ID, config.build(), () -> {
            // React to config reload
        });

        RegistryService.INSTANCE.registerCommand(
                CommandSpec.literal("mymod")
                        .then(CommandSpec.literal("greet")
                                .requiresPermission(0)
                                .then(CommandSpec.argument("target", CommandArgType.STRING)
                                        .executes(ctx -> {
                                            if (!ENABLE_GREETING.get()) {
                                                ctx.sendFailure("Greetings are disabled in config.");
                                                return 0;
                                            }
                                            ctx.sendSuccess("Hello, " + ctx.getString("target") + "!");
                                            return 1;
                                        })))
                        .build()
        );
    }
}
```

## Configuration API

Package: `com.reveltechnologies.revel_lib.api.config`

### `ConfigSide`

Specifies which side/scope a `ConfigSpec` targets.

| Constant | Description |
| :--- | :--- |
| `COMMON` | Shared configuration loaded on both client and server. |
| `CLIENT` | Client-only configuration (rendering, UI, client preferences). |
| `SERVER` | Server-side / world configuration. |

### `ConfigService`

`ConfigService.INSTANCE` is loaded via `ServiceLoader.load(ConfigService.class).findFirst()`. If no platform implementation is present, it falls back to `ConfigService.InMemoryConfigService`, which keeps reload listeners in a `ConcurrentHashMap<String, CopyOnWriteArrayList<Runnable>>` and invokes them on `reload(modId)` without reading or writing disk files.

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `register(String modId, ConfigSpec spec)` | `void` | Registers a `ConfigSpec` for `modId`. |
| `register(String modId, ConfigSpec spec, Runnable onReload)` | `void` | Default method: calls `register(modId, spec)` and, if `onReload != null`, registers it via `addReloadListener(modId, onReload)`. |
| `addReloadListener(String modId, Runnable listener)` | `void` | Default no-op unless implemented by the platform adapter (or `InMemoryConfigService`). |
| `reload(String modId)` | `void` | Default no-op unless implemented by the platform adapter (or `InMemoryConfigService`). Triggers reload and notifies listeners for `modId`. |

> **Tip:** `RegistryService.INSTANCE.registerConfig(modId, spec)` is a shorthand that delegates directly to `ConfigService.INSTANCE.register(modId, spec)`. Use `ConfigService.INSTANCE.register(modId, spec, onReload)` when you also want to attach a reload callback.

### `ConfigSpec`

Immutable holder containing a `ConfigSide` and an unmodifiable list of `ConfigSpec.Entry` records.

#### Nested Records

| Record | Components | Notes |
| :--- | :--- | :--- |
| `ConfigSpec.Range<N extends Number & Comparable<N>>` | `(N min, N max)` | Rejects `null` bounds; throws `IllegalArgumentException("min must be <= max")` if `min.compareTo(max) > 0`. |
| `ConfigSpec.Entry` | `(ConfigValue<?> value, Range<?> range)` | `range` is non-null for numeric `defineInt`, `defineLong`, and `defineDouble` entries; `null` for others. |

#### Methods

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `side()` | `ConfigSide` | Returns the spec's target side. |
| `entries()` | `List<Entry>` | Unmodifiable list of defined entries in declaration order. |
| `ConfigSpec.builder(ConfigSide side)` | `ConfigSpec.Builder` | Creates a new builder for the given `ConfigSide`. |

#### `ConfigSpec.Builder`

You can also instantiate directly via `new ConfigSpec.Builder(ConfigSide side)`.

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `push(String section)` | `Builder` | Pushes a section name onto the path stack (nested sections join with `.`). Rejects `null`. |
| `pop()` | `Builder` | Pops the most recent section if the stack is non-empty (no-op if empty). |
| `comment(String comment)` | `Builder` | Sets a pending comment consumed by the next `define*` call only. |
| `defineBoolean(String key, boolean defaultValue)` | `ConfigValue<Boolean>` | Defines a boolean entry (`range == null`). |
| `defineInt(String key, int defaultValue, int min, int max)` | `ConfigValue<Integer>` | Defines an integer entry with `Range<Integer>(min, max)`. |
| `defineLong(String key, long defaultValue, long min, long max)` | `ConfigValue<Long>` | Defines a long entry with `Range<Long>(min, max)`. |
| `defineDouble(String key, double defaultValue, double min, double max)` | `ConfigValue<Double>` | Defines a double entry with `Range<Double>(min, max)`. |
| `defineString(String key, String defaultValue)` | `ConfigValue<String>` | Defines a string entry (`range == null`). Rejects `null`. |
| `defineStringList(String key, List<String> defaultValue)` | `ConfigValue<List<String>>` | Defines a string list entry copied via `List.copyOf` (`range == null`). Rejects `null` list or elements. |
| `defineEnum(String key, E defaultValue)` | `ConfigValue<E>` | Defines an enum entry for `E extends Enum<E>` (`range == null`). Rejects `null`. |
| `build()` | `ConfigSpec` | Builds the immutable `ConfigSpec`. |

### `ConfigValue<T>`

`ConfigValue<T>` is a final, thread-safe value holder (`volatile T value`) that implements `java.util.function.Supplier<T>`.

Constructor: `new ConfigValue<>(String path, T defaultValue, String comment)` (`path` and `defaultValue` are required non-null; `comment` may be `null`).

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `path()` | `String` | Full dot-separated key path (e.g., `"general.maxBonus"`). |
| `defaultValue()` | `T` | Immutable default value supplied at definition time. |
| `comment()` | `String` | Optional comment attached at definition time, or `null`. |
| `get()` | `T` | Returns the current `volatile` value. |
| `set(T value)` | `void` | Updates the current value. Rejects `null`. |
| `reset()` | `void` | Restores `value` to `defaultValue`. |

## Commands API

Package: `com.reveltechnologies.revel_lib.api.command`

Register root commands with `RegistryService.INSTANCE.registerCommand(CommandSpec)`.

### `CommandArgType`

Enum of supported argument types for `CommandSpec.argument(name, argType)`:

| Constant | Getter on `CommandContext` | Typical Input |
| :--- | :--- | :--- |
| `STRING` | `getString(name)` | Single word or quoted string |
| `GREEDY_STRING` | `getString(name)` | All remaining input to end of line |
| `INT` | `getInt(name)` | 32-bit integer |
| `LONG` | `getLong(name)` | 64-bit integer |
| `DOUBLE` | `getDouble(name)` | Floating-point number |
| `BOOLEAN` | `getBoolean(name)` | `true` / `false` |
| `PLAYER` | `getPlayer(name)` | Player selector / name |
| `BLOCK_POS` | `getBlockPos(name)` | Block coordinates (`x y z`) |
| `RESOURCE_ID` | `getResourceId(name)` | `namespace:path` identifier |

### `CommandSpec`

Immutable command tree node representing either a literal subcommand or a typed argument.

#### Static Factories & Accessors

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `CommandSpec.literal(String name)` | `CommandSpec.Builder` | Starts a literal node (`argType == null`, `isArgument() == false`). Rejects `null` or blank `name`. |
| `CommandSpec.argument(String name, CommandArgType argType)` | `CommandSpec.Builder` | Starts an argument node (`isArgument() == true`). Rejects `null` or blank `name` and `null` `argType`. |
| `name()` | `String` | Literal keyword or argument key name. |
| `isArgument()` | `boolean` | `true` if `argType != null`. |
| `argType()` | `CommandArgType` | Argument type, or `null` for literal nodes. |
| `permissionLevel()` | `int` | Required permission level in `[0, 4]` (defaults to `0`). |
| `executor()` | `ToIntFunction<CommandContext>` | Executor callback returning command result code, or `null` if non-executable. |
| `children()` | `List<CommandSpec>` | Unmodifiable list of child nodes (`List.copyOf`). |

#### `CommandSpec.Builder`

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `requiresPermission(int level)` | `Builder` | Sets permission level. Must be in `[0, 4]` or throws `IllegalArgumentException`. Default is `0`. |
| `then(CommandSpec child)` | `Builder` | Adds a built child node. Rejects `null`. |
| `then(Builder childBuilder)` | `Builder` | Convenience overload that calls `childBuilder.build()`. Rejects `null`. |
| `executes(ToIntFunction<CommandContext> executor)` | `Builder` | Sets the node's executor returning an `int` status (commonly `1` for success, `0` for failure). Rejects `null`. |
| `build()` | `CommandSpec` | Builds the immutable `CommandSpec`. |

### `CommandContext`

Passed to `executes(ToIntFunction<CommandContext>)` callbacks with the world, optional sender, parsed arguments, and feedback consumers.

Constructor:

```java
new CommandContext(
    WorldAccess world,
    PlayerAccess sender,
    Map<String, Object> arguments,
    Consumer<String> feedbackConsumer,
    Consumer<String> errorConsumer
)
```

(`arguments` is copied via `Map.copyOf`, or `Map.of()` if `null`. Null consumers safely default to no-ops.)

| Method | Return Type | Behavior / Fallback When Missing or Wrong Type |
| :--- | :--- | :--- |
| `world()` | `WorldAccess` | Returns the command's `WorldAccess` (may be `null` depending on caller). |
| `sender()` | `Optional<PlayerAccess>` | `Optional.ofNullable(sender)` (empty for console/command blocks). |
| `getString(String name)` | `String` | `v.toString()` if non-null, otherwise `""`. |
| `getInt(String name)` | `int` | `n.intValue()` for any `Number`, otherwise `0`. |
| `getLong(String name)` | `long` | `n.longValue()` for any `Number`, otherwise `0L`. |
| `getDouble(String name)` | `double` | `n.doubleValue()` for any `Number`, otherwise `0.0`. |
| `getBoolean(String name)` | `boolean` | `true` only if value is `Boolean.TRUE`, otherwise `false`. |
| `getPlayer(String name)` | `PlayerAccess` | Value if `instanceof PlayerAccess`, otherwise `null`. |
| `getBlockPos(String name)` | `BlockPos` | Value if `instanceof BlockPos`, otherwise `null`. |
| `getResourceId(String name)` | `ResourceId` | Value if `instanceof ResourceId`, parses if `instanceof String`, otherwise `null`. |
| `sendSuccess(String message)` | `void` | Forwards non-null `message` to `feedbackConsumer`. |
| `sendFailure(String message)` | `void` | Forwards non-null `message` to `errorConsumer`. |

## Practical Patterns

### Nested Sections, Enum Values, and Reload Listener

```java
import com.reveltechnologies.revel_lib.api.config.ConfigService;
import com.reveltechnologies.revel_lib.api.config.ConfigSide;
import com.reveltechnologies.revel_lib.api.config.ConfigSpec;
import com.reveltechnologies.revel_lib.api.config.ConfigValue;

import java.util.List;

public final class ModConfig {
    public enum LogMode { QUIET, NORMAL, VERBOSE }

    public static final ConfigValue<LogMode> LOG_MODE;
    public static final ConfigValue<Double> DROP_MULTIPLIER;
    public static final ConfigValue<List<String>> ALLOWED_WORLDS;
    public static final ConfigSpec SPEC;

    static {
        ConfigSpec.Builder b = ConfigSpec.builder(ConfigSide.COMMON);

        b.push("logging");
        LOG_MODE = b.comment("Controls diagnostic verbosity.")
                .defineEnum("mode", LogMode.NORMAL);
        b.pop();

        b.push("gameplay").push("drops");
        DROP_MULTIPLIER = b.comment("Multiplier applied to custom drops.")
                .defineDouble("multiplier", 1.0, 0.0, 10.0);
        ALLOWED_WORLDS = b.defineStringList("allowedWorlds", List.of("minecraft:overworld"));
        b.pop().pop();

        SPEC = b.build();
    }

    public static void register(String modId) {
        ConfigService.INSTANCE.register(modId, SPEC, () -> {
            // Recompute derived caches here whenever the config reloads
        });
    }
}
```

### Multi-Branch Admin Command with `BLOCK_POS` and `RESOURCE_ID`

```java
import com.reveltechnologies.revel_lib.api.BlockPos;
import com.reveltechnologies.revel_lib.api.ResourceId;
import com.reveltechnologies.revel_lib.api.command.CommandArgType;
import com.reveltechnologies.revel_lib.api.command.CommandSpec;

CommandSpec adminCmd = CommandSpec.literal("mymod")
        .requiresPermission(2)
        .then(CommandSpec.literal("mark")
                .then(CommandSpec.argument("pos", CommandArgType.BLOCK_POS)
                        .then(CommandSpec.argument("id", CommandArgType.RESOURCE_ID)
                                .executes(ctx -> {
                                    BlockPos pos = ctx.getBlockPos("pos");
                                    ResourceId id = ctx.getResourceId("id");
                                    if (pos == null || id == null) {
                                        ctx.sendFailure("Invalid position or identifier.");
                                        return 0;
                                    }
                                    String actor = ctx.sender()
                                            .map(p -> p.name())
                                            .orElse("server");
                                    ctx.sendSuccess(actor + " marked " + pos + " as " + id);
                                    return 1;
                                }))))
        .then(CommandSpec.literal("note")
                .then(CommandSpec.argument("message", CommandArgType.GREEDY_STRING)
                        .executes(ctx -> {
                            ctx.sendSuccess("Recorded: " + ctx.getString("message"));
                            return 1;
                        })))
        .build();
```

## Common Pitfalls and Tips

- **Comments are consumed once:** Calling `builder.comment("...")` attaches that comment to only the very next `define*` call; subsequent definitions will have `comment() == null` unless `comment(...)` is called again.
- **Keep `ConfigSpec` balanced:** Every `push(section)` should have a matching `pop()`. Extra `pop()` calls are safely ignored, but missing `pop()` calls nest later keys under the previous section (e.g., `logging.multiplier`).
- **Config `min`/`max` validation:** `ConfigSpec.Range` throws `IllegalArgumentException` if `min > max`. Double-check your bounds for `defineInt`, `defineLong`, and `defineDouble`.
- **Do not assume a player sender:** Commands executed from the server console or command blocks have an empty `ctx.sender()`. Always handle `Optional<PlayerAccess>` safely.
- **`GREEDY_STRING` placement:** Because a greedy string consumes the rest of the command line, place `CommandArgType.GREEDY_STRING` as a leaf argument with no sibling arguments after it.
- **Nullable object getters on `CommandContext`:** `getPlayer`, `getBlockPos`, and `getResourceId` return `null` if missing or of the wrong type.
- **Permission range:** `requiresPermission(level)` only accepts values from `0` to `4` inclusive and throws `IllegalArgumentException` otherwise.

---

**Previous:** [Getting Started](Getting-Started) | **Next:** [Events](Events)
