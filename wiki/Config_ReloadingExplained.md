# Config_ReloadingExplained

```java
@Service
public class ConfigReloadService {
    private final ConfigManager configManager;

    public ConfigReloadService(ConfigManager configManager) {
        this.configManager = configManager;
    }

    public void reloadEverything() {
        configManager.reloadAll();
    }

    public void reloadOne() {
        configManager.reload(MainConfig.class);
    }
}
```

Reloading rebinds a config from disk and updates every holder of it at once. Because injected configs are live proxies, you do not refresh anything yourself: after a reload, the next getter call on any injected config returns the new value. This page covers how to trigger a reload, how to react to one, and how to read values by path when a typed class is more than you need.

## Why?

The Bukkit reload story is `reloadConfig()` plus a prayer that nothing cached the old values. The whole point of the proxy described in [Config Classes Explained](Config_ConfigClassesExplained#the-proxy-why-an-injected-config-is-always-fresh) is to make reload trustworthy: there is one current instance behind each config, a reload swaps it, and every reader sees the swap because every reader goes through the proxy. So the reload API can be small. You ask the manager to reload, and correctness takes care of itself.

## How?

### Triggering a reload

Inject the `ConfigManager` and call one of its reload methods. `reloadAll()` rebinds every registered config and folder config, and is what an admin `/reload` command should call. `reload(Class)` rebinds one config and, because of references, anything that depends on it (see [References Explained](Config_ReferencesExplained#reload-propagation)):

```java
configManager.reload(MainConfig.class);
configManager.reloadAll();
```

For a single item inside a folder config, `reloadFolderConfigItem(Class, itemId)` rebinds just that item. Reloads read the current file from disk, so the flow for an admin command is simply to let them edit the YAML and then call the matching reload method.

### Reacting to a reload

Injecting the config class is enough to always read fresh values, but sometimes you need to run code when a value changes: re register a scheduled task, rebuild a cache, re send a scoreboard. For that, inject a `ConfigRef<T>` instead of, or alongside, the config itself and register a listener:

```java
@Service
public class AutoSaveTask {
    public AutoSaveTask(ConfigRef<MainConfig> configRef) {
        configRef.addListener(config -> reschedule(config.getAutoSaveInterval()));
    }

    private void reschedule(int intervalSeconds) {
        ...
    }
}
```

`ConfigRef<T>` is a `Supplier<T>`: `get()` returns the current instance, `addListener(Consumer<T>)` registers a callback that fires with the new instance on every reload, and `removeListener` detaches it. Use `ConfigRef` when you need the reload event; use the plain injected class when you only need the current value.

Folder configs have their own listener type, `FolderConfigChangeListener`, which reports per item adds, modifications, and removals. It is covered in [Folder Configs Explained](Config_FolderConfigsExplained#reacting-to-changes).

### Saving and generating defaults

The manager can write a config back to disk. `save(Class)` serializes the current instance to its file, including any `@Comment` lines. `generateDefaults(Class)` writes a default file from a fresh instance of the class, which is useful for a command that restores a config to its shipped defaults:

```java
configManager.save(MainConfig.class);
configManager.generateDefaults(MainConfig.class);
```

### Reading values by path

Not everything deserves a config class. For a one off read, the manager exposes typed path getters that take a `configName:path` string and a default:

```java
String prefix = configManager.getString("main:message_prefix", "&7[Plugin] ");
int combatTag = configManager.getInt("main:combat_tag_duration", 15);
boolean economyEnabled = configManager.getBoolean("economy:enabled", true);
List<String> disabledWorlds = configManager.getStringList("worlds:disabled");
```

There are getters for `String`, `int`, `long`, `boolean`, `double`, and string lists, plus a generic `get(path, Type.class)`. The path's first segment is the config's `name()`. If you omit the config name and only one config is registered, that config is used; if more than one is registered, an omitted name is ambiguous and throws, listing the available names. Reach for these for incidental reads, and prefer a typed config class for anything you touch often.

## Details

### What a reload actually swaps

A reload binds a fresh instance and updates the `ConfigRef` behind the config's proxy, then notifies the ref's listeners. Nothing mutates the old instance, so a reference you captured by calling `ConfigRef.get()` and stashing the result is a snapshot of that moment, not a live view. If you stash, stash the `ConfigRef`, not the value it returns. The injected proxy is always live, which is why injecting the class is the recommended default.

### Injecting the manager

The config manager is itself a bean. Inject it as `ConfigManager` for the platform agnostic surface, which is everything most plugins need. The concrete `DefaultConfigManager` is also injectable and adds methods that are not on the interface, such as `getConfigNode(String)` for looking a config node up by name, but reaching for the concrete type ties your code to the implementation, so prefer the interface unless you need the extras. That implementation is platform neutral (the core config module registers it as a bean), not Spigot specific; the config-spigot module only contributes Bukkit type serializers.

### Reload safety rests on the field rules

Reload only updates readers that go through the proxy, which is method calls on a config whose fields are all private. A public field read bypasses the proxy and returns a stale or default value, which is why the all fields private rule from [Config Classes Explained](Config_ConfigClassesExplained#the-proxy-why-an-injected-config-is-always-fresh) is enforced at registration. If a reload does not seem to take effect for one value, the first thing to check is that the value is read through a getter.
