# Inventory Placeholders And Titles Explained

```java
@Override
protected void onFirstRender(RenderContext render) {
    render.slot(4)
            .item(ctx -> withLore(new ItemStack(Material.GOLD_INGOT),
                    "&7Balance: &e%vault_eco_balance%"))
            .onClick(ctx -> ctx.updateTitle("&6" + ctx.player().getName() + "'s wallet"));
}
```

Two presentation concerns cut across every view: resolving placeholders in the text you show, and changing a title after the inventory is already open. Both are handled by injectable beans with sensible defaults, so the common case needs no setup. PlaceholderAPI tokens in item names and lore resolve automatically when PlaceholderAPI is installed, and `updateTitle` changes the open container's title across server versions without you touching NMS.

## How placeholders are applied

A `PlaceholderApplier` is a one-method bean: `apply(Player, String)` takes the viewer and a string and returns the string with placeholders resolved, plus an `applyAll` convenience for a list such as lore. The engine calls it at three points: on an item's display name and lore when the slot is painted, on the title when the container is created, and on the argument to `updateTitle`. Application happens on a clone of your item, so your original `ItemStack` is never mutated and is safe to reuse.

You do not register the applier. The [auto-configuration](ConfigurationBeansExplained) picks one based on what is on the classpath: if `me.clip.placeholderapi.PlaceholderAPI` is present, it installs a PlaceholderAPI-backed applier; otherwise it installs a no-op applier that returns text unchanged. The PlaceholderAPI applier additionally checks at call time that the plugin is actually enabled, so a server that has the jar but has disabled the plugin degrades gracefully to passing text through rather than throwing.

Placeholder resolution is per view, toggled by `applyPlaceholders(boolean)` on the [config builder](Inventory_ViewsExplained#configuring-the-container), on by default. Turn it off for a view whose text is fully static if you want to skip the work, though the cost is negligible when the no-op applier is active.

## Overriding the applier

Because the default applier is wired with `@ConditionalOnMissingBean`, you replace it by simply declaring your own `PlaceholderApplier` bean. That is the hook for a custom token syntax, a different placeholder engine, or a test double:

```java
@Configuration
public class GuiPlaceholders {

    @Bean
    public PlaceholderApplier placeholderApplier() {
        return (player, text) -> text == null ? null : text.replace("{player}", player.getName());
    }
}
```

With that bean present, the framework uses yours everywhere it would have used the default, including in titles. Declaring beans and `@ConditionalOnMissingBean` are core features, explained in [Configuration Beans](ConfigurationBeansExplained).

## Updating titles live

`ViewContext.updateTitle(String)` changes the title of the inventory the player currently has open, without closing and reopening it. It applies placeholders first and then translates legacy `&` color codes, in that order, because a placeholder's expansion may itself contain color codes that you want translated. Reordering navigation, a settled page load, or any handler can call it:

```java
.onClick(ctx -> {
    pages.advance(ctx);
    ctx.updateTitle("&ePage " + pages.currentPage(ctx));
})
```

Changing an inventory's title after it is open is not part of the stable Bukkit API on older server versions, which is the entire reason the next section exists. On 1.20 and newer it is a plain Bukkit call; below that it needs version-specific code.

## Version support for titles

The actual title change is performed by a `TitleUpdater` bean, another one-method type (`update(Player, String)`) wired by default to the correct implementation for the running server. The selection is made once, by minor version. On Minecraft 1.20 and above, it uses the public Bukkit API (`InventoryView#setTitle`), which works on any such release. Below 1.20, it detects the CraftBukkit package revision and dispatches to a matching NMS module.

The module ships title updaters for these revisions:

| Minecraft release | CraftBukkit revision | Mechanism |
|---|---|---|
| 1.20 and newer | any | Bukkit `InventoryView#setTitle` |
| 1.19.4 | `v1_19_R3` | bundled NMS updater |
| 1.18.2 | `v1_18_R2` | bundled NMS updater |
| 1.17.1 | `v1_17_R1` | bundled NMS updater |
| 1.16.5 | `v1_16_R3` | bundled NMS updater |
| 1.12.2 | `v1_12_R1` | bundled NMS updater |
| 1.8.8 | `v1_8_R3` | bundled NMS updater |

The dispatch is static rather than reflective, so a shaded, minimized build keeps the one class it needs and the JVM links only that branch. A server reporting a versioned CraftBukkit revision below 1.20 that the module does not ship (a matched `vX_Y_RZ` suffix with no case in the switch) throws an `IllegalStateException`, with a message listing the supported versions and telling you to register a custom `TitleUpdater` bean. A server whose revision cannot be detected (no versioned package suffix, so the suffix comes back null) does not throw; the selector falls back to the public Bukkit API path (`InventoryView#setTitle`), exactly as on 1.20 and newer.

The exception is thrown eagerly, not on the first title update. The default `TitleUpdater` bean factory calls `InventoryApiNMS.getTitleUpdater()` when the bean is constructed, which is during context initialization at plugin startup, as the `ViewEngine` component is wired with the bean. So on an unsupported pre-1.20 server the plugin fails to enable, even if no view ever changes a title.

That exception is also the escape hatch. If you run a version outside the supported set, or you have your own title-setting code, declare a `TitleUpdater` bean and the default selector steps aside:

```java
@Configuration
public class CustomTitles {

    @Bean
    public TitleUpdater titleUpdater() {
        return (player, title) -> player.getOpenInventory().setTitle(title);
    }
}
```

*Note:* if your view never calls `updateTitle` and you only ever set the title once in `onInit`, the title updater is never invoked, because the initial title is baked into the container at creation time. The version selector only matters for live title changes, so a view with a fixed title runs fine on any server regardless of the supported-revision list.
