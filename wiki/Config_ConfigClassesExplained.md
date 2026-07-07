# Config_ConfigClassesExplained

```java
@Config(value = "config.yml", name = "main")
@Getter
public class MainConfig {
    @Comment("Prefix shown before every plugin message")
    private String messagePrefix = "&8[&aSurvival&8]&r ";

    @Comment("Seconds a player stays in combat after taking damage")
    private int combatTagDuration = 15;

    @Comment("How often, in seconds, online player data is saved to disk")
    private int autoSaveInterval = 300;
}
```

```java
@Service
public class CombatTagService {
    private final MainConfig config;

    public CombatTagService(MainConfig config) {
        this.config = config;
    }

    public int tagDurationSeconds() {
        return config.getCombatTagDuration();
    }
}
```

That is the whole loop. You write a plain class, annotate it with `@Config`, and inject it anywhere by its type. The framework finds it on startup, creates `config.yml` in your plugin's data folder if it is missing, binds the YAML into your fields, and registers the result as a bean. You never call `getConfig()`, never parse a string, and never wire anything in `onEnable()`.

## Why?

A Bukkit plugin's configuration usually starts simple and rots. `getConfig().getInt("max-players", 100)` works, but the key is a magic string, the default is repeated everywhere the value is read, and a typo fails silently at runtime. When you add `reloadConfig()`, every object that cached a value is now stale, so you either re-read on every access or chase down stale copies. There is no type beyond what `FileConfiguration` hands back.

We built config classes so your configuration is a real object with real types. The YAML key, the Java type, and the default value live in one place: the field. Injecting the class instead of reading keys means the compiler checks your access, your IDE autocompletes it, and a renamed field is a refactor, not a bug hunt. And because the injected value is a live proxy (covered under Details), a reload updates every holder at once with no stale copies.

This module is the Spigot side of a two module design. The platform agnostic `config` module owns the annotations, the binder, the node tree, and the type serializer contracts. The `config-spigot` module supplies the YAML loader, the Bukkit type serializers, and the glue that registers your config classes as beans. You depend on `config-spigot`; it pulls `config` in transitively.

## How?

### Add the dependency

`spigot-boot-config-spigot` is auto discovered. Add it and the config module activates itself, no manual module registration:

```xml
<dependency>
    <groupId>tech.guilhermekaua.spigot-boot</groupId>
    <artifactId>spigot-boot-config-spigot</artifactId>
    <version>${spigotBootVersion}</version>
</dependency>
```

Use the same version as the rest of your Spigot Boot dependencies. On startup `ConfigModule` runs early, before your own components are instantiated, so your configs exist as beans by the time anything asks for them. `ConfigModule` is platform neutral (the same module serves Spigot and Bungee) and lives in the `config` module, so `config-spigot` simply supplies the YAML loader and Bukkit type serializers that it builds on.

### Write a config class

A config class is a plain class annotated with `@Config`. The annotation's main element is the file path, relative to the plugin data folder:

```java
@Config("messages.yml")
@Getter
public class Messages {
    private String prefix = "&7[MyPlugin]&r ";
    private String noPermission = "&cYou cannot do that.";
}
```

The `@Config` elements you will reach for:

- `value()`: the file path relative to the data folder, for example `"config.yml"` or `"configs/database.yml"`. If you leave it empty, the file name defaults to the class's simple name lowercased plus `.yml`.
- `name()`: a short name for programmatic lookup by path, covered in [Reloading Explained](Config_ReloadingExplained#reading-values-by-path). Defaults to the simple name lowercased.
- `naming()`: the strategy that converts field names to YAML keys, `NamingStrategy.SNAKE_CASE` by default. See [Binding and Naming Explained](Config_BindingAndNamingExplained).
- `generateDefaults()`: whether to write a default file when none exists, `true` by default.
- `resource()`: a path to a bundled default file inside your jar, used when generating defaults.

Field initializers are your defaults. When a key is missing from the file, the field keeps the value you assigned in code, so `private int combatTagDuration = 15` means 15 is the default with no extra annotation. The full rules for how values land in fields are in [Binding and Naming Explained](Config_BindingAndNamingExplained).

### Inject it

Once registered, a config class is an ordinary bean. Inject it by its type through a constructor, exactly like any `@Service` or repository:

```java
@Component
public class JoinListener implements Listener {
    private final Messages messages;

    public JoinListener(Messages messages) {
        this.messages = messages;
    }

    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage(messages.getPrefix() + "Welcome!");
    }
}
```

If a config class carries `@Qualifier` or `@Primary`, those are honored at registration, so you can disambiguate two configs of related types the same way you would any other bean.

### Generated files and comments

When `generateDefaults()` is on (the default) and the file does not exist, the framework writes one for you. If you set `resource()` to a file bundled in your jar, that file is copied verbatim. Otherwise the framework builds the file from a default instance of your class, so the generated YAML mirrors your field initializers.

`@Comment` lines are written above the matching key in generated and saved files:

```java
@Config(value = "config.yml", name = "main")
@Getter
public class MainConfig {
    @Comment({"Prefix shown before every plugin message", "Supports & color codes"})
    private String messagePrefix = "&8[&aSurvival&8]&r ";
}
```

Comments survive only through the framework's own YAML writer, which runs for config classes. They are attached to map keys, so a comment on a field whose value sits inside a list is not rendered.

## Details

### The proxy: why an injected config is always fresh

The bean you inject is not your raw config instance. It is a subclass proxy created by `ConfigProxy`, and it holds a `ConfigRef` to the current bound instance rather than a fixed object. Every method call on the proxy reads the live instance and forwards the call to it:

```java
// conceptually, every getter call does this
T currentConfig = configRef.get();
return method.invoke(currentConfig, args);
```

This is the heart of hot reload. When you reload a config, the framework binds a fresh instance and swaps it behind the `ConfigRef`. The very next getter call on any holder sees the new value. Nobody holds a stale object, because nobody holds the object at all: they hold the proxy. You get this for free by injecting the class; you do not need `ConfigRef` unless you want to listen for reloads, which is covered in [Reloading Explained](Config_ReloadingExplained).

Two rules follow directly from how the proxy works, and breaking either gives you stale or default values with no error.

First, all fields must be private. The proxy intercepts method calls, not field reads. Reading a public field reads the proxy subclass's own field, which is never populated, so you get the type's default. The framework enforces this: a non private field makes registration fail with a clear message telling you the field must be private for reload safety. Access every value through a getter.

Second, the config class needs a no argument constructor. The proxy is built by subclassing your class and calling its no arg constructor. If your only constructor takes arguments, registration fails asking you to add a default constructor. A class with no declared constructors satisfies this automatically.

### When registration happens

`ConfigModule` runs during module initialization at `@Order(-500)`, after the platform core module (`@Order(-1000)`, which registers the plugin) but before your default ordered components. It hands off to `ConfigRegistry.registerConfigs`, which scans your plugin's base package for `@Config` classes, validates each one, registers it with the config manager, builds its proxy, and registers that proxy as a bean. Single configs are processed first, then folder configs (see [Folder Configs Explained](Config_FolderConfigsExplained)), and only then are all configs bound in one pass. Binding is deferred to that final pass because configs can reference each other, and the framework needs every config's raw data on hand before it can resolve those links in the right order. See [References Explained](Config_ReferencesExplained) for how that ordering is computed.

Because binding happens during startup, a config class is fully populated by the time your components are constructed. You can read config values in a constructor or an `@OnEnable` callback without worrying about ordering.
