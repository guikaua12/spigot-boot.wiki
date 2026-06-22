# Config_BindingAndNamingExplained

```java
@Config("database.yml")
@Getter
public class DatabaseConfig {
    private String host = "localhost";

    @ConfigProperty("port")
    private int sqlPort = 3306;

    private List<String> allowedSchemas = new ArrayList<>();

    private PoolConfig pool = new PoolConfig();
}
```

```yaml
host: localhost
port: 3306
allowed_schemas:
  - public
  - audit
pool:
  max_size: 10
```

Binding is the process that turns the YAML on the left into the populated object on the right. This page covers the rules that decide which key feeds which field, how to rename or hide a field, what happens when a key is missing, and how nested objects and collections are handled.

## Why?

The default Bukkit mapping is "whatever string you pass to `getString`". That puts the burden on you to remember every key's exact spelling and to keep the YAML and the code in sync by hand. We wanted the field to be the single source of truth, so the binder derives the key from the field name through a predictable naming strategy, and lets you override that derivation only where you actually need to.

The other half of the motivation is graceful degradation. Configuration is edited by humans, often partial, sometimes wrong. The binder is built to bind what it can: a missing key falls back to your default, a single broken field is reported without sinking the rest of the object, and an explicit override is always available for the cases where the convention does not fit.

## How?

### Naming strategies

By default, a field name is converted to its YAML key with `NamingStrategy.SNAKE_CASE`: `maxHomes` becomes `max_homes`, `teleportCooldown` becomes `teleport_cooldown`. This is the strategy that reads most naturally in YAML, which is why it is the default for both `@Config` and `@FolderConfig`.

There are four strategies, selected per config through `@Config(naming = ...)`:

- `SNAKE_CASE`: `maxHomes` to `max_homes`. The default.
- `KEBAB_CASE`: `maxHomes` to `max-homes`.
- `LOWER_CAMEL`: lowercases the first letter only, so `MaxHomes` to `maxHomes` and `maxHomes` stays `maxHomes`.
- `IDENTITY`: the field name is used verbatim, no conversion.

Pick one strategy per config and let it carry every field. Reach for a per field override only when one key has to break the pattern.

### Renaming and hiding a field with @ConfigProperty

`@ConfigProperty` overrides how one field maps to YAML. Its `value()` sets the key explicitly, bypassing the naming strategy:

```java
@ConfigProperty("db-host")
private String host = "localhost";
```

Now `host` binds from and writes to the key `db-host` regardless of the active naming strategy. The `hidden()` element keeps a field out of generated default files while still reading it if a user adds it by hand:

```java
@ConfigProperty(hidden = true)
private boolean debugMode = false;
```

`debugMode` is read from the file when present but is never written into the generated default, which keeps internal switches out of the file most users see.

### Defaults and missing keys

Your field initializer is the default. When a key is absent, the field keeps the value it was assigned in code, because the binder treats a present initializer as the implicit default. So this needs no annotation:

```java
private int maxHomes = 3;
```

For a value you would rather express as a string and have parsed, `@Default` supplies one that is applied when the key is missing:

```java
@Default("60")
private int teleportWarmupSeconds;
```

`@Default` parses into `String`, `boolean` (or `Boolean`), and three numeric families: `int`/`Integer`, `long`/`Long`, and `double`/`Double`. It does not parse `float`, `short`, `byte`, `BigInteger`/`BigDecimal`, or any other type; for those the parse returns null and the default is silently not applied, so use a field initializer for anything richer than these scalars.

A missing key never throws. The binder navigates to a virtual node, sees there is nothing there, and falls back to your default. This is why a half written config file still produces a usable object.

### Nested objects

A field whose type is your own class is bound recursively. The binder descends into the matching YAML section and binds it as if it were a top level config:

```java
@Getter
public class PoolConfig {
    private int maxSize = 10;
    private long idleTimeoutMs = 60000;
}
```

```yaml
pool:
  max_size: 10
  idle_timeout_ms: 60000
```

Nested classes follow the same field rules as the outer class. Give them a field initializer at the point of use (`private PoolConfig pool = new PoolConfig()`) so a missing section still yields a fully defaulted object rather than null.

### Lists, sets, and maps

`List`, `Set`, and `Map` fields are handled natively. For lists and sets, the element type is read from the generic signature and each entry is bound through it, so a `List<String>` yields strings and a `List<PoolConfig>` yields bound objects. Null entries are dropped rather than carried into the collection.

A `Map<String, T>` binds each child key under the field to an entry, using the YAML key as the map key and binding each value through `T`. The value type can be a scalar or one of your own classes:

```java
private Map<String, Reward> rewards = new HashMap<>();
```

```yaml
rewards:
  daily:
    amount: 100
  weekly:
    amount: 500
```

This produces a map with entries `daily` and `weekly`, each bound to a `Reward`. As with lists, a null value is dropped rather than stored. If you need the map key available inside the value object, that is what folder configs provide through `@NodeKey`: see [Folder Configs Explained](Config_FolderConfigsExplained#declare-the-item-class).

### Validation

The binder integrates with the core validation system. Annotate fields with the core constraints and they are checked right after binding:

```java
@Range(min = 0, max = 10)
private int maxHomes = 3;
```

If validation fails, the config fails to load with the collected errors rather than silently accepting an out of range value. The constraint annotations and how to write your own are documented in the core wiki under [Validation Explained](ValidationExplained).

## Details

### Which fields are bound

The binder walks the declared fields of the config class itself. It does not climb into superclasses, so a field inherited from a base class is not bound. Keep every config field on the config class. Fields marked `static` or `transient` are skipped, which is the clean way to keep a derived or cached field out of binding without hiding it behind an annotation.

### Errors do not sink the whole object

Binding accumulates errors rather than failing on the first one. If one field cannot be converted, the binder records the error, leaves that field at its default, and moves on to the rest. After binding, if any errors were collected the load reports them together. This is deliberate: a single mistyped number in a long file should tell you exactly which key is wrong, not abort the entire config and leave you guessing.

### Constructor binding

If a config class has no no argument constructor but does have exactly one constructor that takes arguments, the binder can bind through that constructor, resolving each parameter the way it resolves a field. In practice you will rarely use this for `@Config` classes, because the reload proxy already requires a no argument constructor (see [Config Classes Explained](Config_ConfigClassesExplained#the-proxy-why-an-injected-config-is-always-fresh)). Constructor binding is most useful for nested value objects that are not themselves proxied.
