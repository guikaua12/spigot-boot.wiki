# Utilities Explained

```java
ItemStack icon = new ItemBuilder(Material.DIAMOND_SWORD)
    .setName("&bVorpal Blade")
    .setLore("&7A legendary weapon.", "&7Right-click to strike.")
    .setGlow(true)
    .wrap();
```

Alongside the dependency-injection container and the platform adapter, `spigot-boot-core-spigot` ships a handful of Bukkit-specific helpers for the chores that every plugin ends up re-implementing: building items, translating colour codes, resolving sounds across versions, scheduling work on the right thread, and holding a short chat conversation with a player. This page walks through each one. They all live in the `spigot-boot-core-spigot` artifact, so if you already depend on it for the container (see [Getting Started](Home)) you have them; there is nothing extra to add.

## Why?

None of these solve a hard problem on their own. What they solve is the accumulation of small, version-sensitive, easy-to-get-slightly-wrong Bukkit code that otherwise gets copied from plugin to plugin. Skull creation changed API between 1.8 and 1.12. Hex colours only render natively from 1.16. `Sound` stopped being an enum in 1.21.3. Folia split the single main thread into regions. Each of these helpers absorbs one of those inconsistencies so your plugin code stays short and correct on every server the framework supports.

With one exception noted at the end, these are plain helper classes: they are not beans, the container does not manage them, and you construct or call them directly wherever you need them.

## Building items with ItemBuilder

`ItemBuilder` is a fluent wrapper around `ItemStack` and its `ItemMeta`. You start from a material, an existing stack, a skull URL, or a coloured leather piece, chain mutations, and call `wrap()` to get the finished `ItemStack` back.

```java
ItemStack head = new ItemBuilder("http://textures.minecraft.net/texture/abc123")
    .setName("&eDaily Reward")
    .addLore("&7Click to claim.")
    .wrap();
```

The constructors cover the common starting points: `new ItemBuilder(Material)`, `new ItemBuilder(Material, int data)` for legacy pre-flattening data values, `new ItemBuilder(ItemStack)` to keep editing an existing item, `new ItemBuilder(String url)` for a textured player head (backed by NBTEditor), and `new ItemBuilder(Material, Color)` for dyed leather armour.

`setName`, `addLore`, and the `setLore` overloads run their text through [ColorUtil](UtilitiesExplained#colour-translation-with-colorutil), so `&`-codes and `#rrggbb` hex are translated for you. When your text is already formatted, for example the output of `ChatMarkup.legacy(...)`, use `setRawName` and `setRawLore` instead to set it verbatim with no second translation pass. `placeholder(placeholder, value)` does a literal string replace across both the display name and every lore line, which is handy for filling a template item.

For icons whose model is driven by resource packs, the builder exposes the whole custom-model-data family: `setCustomModelData(Integer)` uses the component-backed float list on newer servers and falls back to the 1.14+ integer API, `setCustomModelDataFloats`, `setCustomModelDataFlags`, `setCustomModelDataStrings`, and `setCustomModelDataColors` set individual component channels, `setItemModel(String)` sets a direct item-model key such as `my_pack:bronze_sword`, and `setLegacyModelData(Integer)` writes the old durability-based variant. Each of these is a no-op on servers that lack the corresponding API, so the same builder code renders acceptably everywhere.

When a material name comes from config and might be spelled in modern or legacy form, `ItemBuilder.ofMaterial(String...)` tries each candidate through `TypeUtil.getMaterialFromLegacy(...)` and falls back to `Material.STONE` rather than throwing, so a menu never fails to render because one icon name was wrong.

The `ItemBuilder` fluent style is the same one the inventory API expects for its icons; see [Components](Inventory_ComponentsExplained) for how views consume the items you build here.

## Player heads with ItemUtils

`ItemUtils` produces player-head `ItemStack`s without you touching `SkullMeta` reflection or the 1.8-versus-1.13 material rename.

```java
ItemStack head = ItemUtils.getHeadByUuid(player.getUniqueId());
```

`getHeadByName(String)` builds a head owned by a player name, and `getHeadByUuid(UUID)` builds one owned by a UUID. Both resolve the head material across versions (`SKULL_ITEM` on 1.8, `PLAYER_HEAD` on 1.13+). `getHeadByUuid` sets the owner through `SkullMeta#setOwningPlayer` where it exists (1.12.1+) and falls back to the name-based `setOwner` on 1.8, so a UUID gives you a correctly-skinned head on every supported server. When you want a textured, non-player head from a texture URL instead, reach for the `new ItemBuilder(String url)` constructor above.

## Colour translation with ColorUtil

`ColorUtil` is the colour engine that `ItemBuilder` uses internally, and you can call it directly on any string.

```java
player.sendMessage(ColorUtil.colored("&aSaved! &7(#55ff55 confirmed)"));
```

`colored(String)` translates `&`-prefixed colour and style codes into section codes and rewrites `#rrggbb` hex tokens for the running server, using the native `§x…` wire sequence on 1.16+ and downsampling to the nearest legacy colour below that. `colored(String, boolean nativeHex)` lets you force the hex capability explicitly, which is useful in tests or when rendering for a specific target version. `colored(String...)` and `colored(List<String>)` translate a whole batch of lines, which is why passing raw `&`-coded lore to `ItemBuilder.setLore` just works.

For the raw colour values, `getColorByHex(String)` returns a `java.awt.Color` and `getBukkitColorByHex(String)` returns an `org.bukkit.Color`, handy for tinting leather armour or potions from a hex string in config.

## Rich chat markup with ChatMarkup

`ColorUtil` covers colours and styles. When you need clickable and hoverable text, reach for `ChatMarkup`, a small dependency-free markup language in the `text` package that renders consistently from 1.8.8 upward without pulling in Adventure or MiniMessage.

```java
BaseComponent[] message = ChatMarkup.parse(
    "&aClick &e[click=run:/spawn]here[/click] &ato teleport.");
player.spigot().sendMessage(message);
```

`ChatMarkup.parse(String)` produces a `BaseComponent[]` for players, with discrete component runs carrying colours, the `k l m n o r` style codes, `#rrggbb` hex, and `[click=run|suggest|url:value]…[/click]` and `[hover=text]…[/hover]` tags. `ChatMarkup.legacy(String)` produces a plain section-code string for item meta or console, resolving colours and hex to codes and stripping the interactive tags while keeping their inner text. Both route hex through `HexSupport`, whose `HexSupport.NATIVE_HEX` constant is resolved once at class load by probing for the 1.16-only `ChatColor.of(String)` method, so the same template renders as true 24-bit colour on modern servers and the nearest legacy colour on old ones. The [temporary chat conversations](UtilitiesExplained#temporary-chat-conversations-with-chatutils) helper below uses `ChatMarkup.parse` to render its opening prompt.

## Cross-version sounds with SoundCompat

`Sound` is an enum up to MC 1.21.2 and a registry interface from 1.21.3 on, so a direct `Sound.valueOf(...)` no longer compiles safely against both. `SoundCompat` resolves a sound from a config string without that compile-time assumption.

```java
Sound sound = SoundCompat.resolve("ENTITY_PLAYER_LEVELUP");
if (sound != null) {
    player.playSound(player.getLocation(), sound, 1.0f, 1.0f);
}
```

`resolve(String)` accepts an enum-constant name such as `ENTITY_PLAYER_LEVELUP` on enum-`Sound` servers and a namespaced key such as `minecraft:entity.player.levelup` on registry-`Sound` servers, returning `null` for an unknown value rather than throwing. `toKey(Sound)` serialises a sound back to a stable config string: the enum name on enum builds, or the namespaced key otherwise. On registry-`Sound` servers, prefer supplying namespaced keys in config, since bare enum-constant names only resolve on the older enum builds.

## Scheduling on the right thread

Folia replaced the single main thread with per-region threads, so `Bukkit.getScheduler().runTask(...)` is no longer the whole story. `PlatformScheduler` is a Folia-aware scheduling abstraction, and unlike the other helpers on this page it is a managed bean: inject it wherever you need to schedule work.

```java
@Service
public class RewardService {

    private final PlatformScheduler scheduler;

    public RewardService(PlatformScheduler scheduler) {
        this.scheduler = scheduler;
    }

    public void grantSoon(Player player) {
        scheduler.runOnEntityLater(player, () -> player.getInventory().addItem(reward()), null, 20L);
    }
}
```

The framework contributes the right implementation for the running server: a region-aware scheduler when the Folia API is present, and a legacy Bukkit-backed one otherwise, where every variant maps to the single main thread. `runOnEntity`, `runOnEntityLater`, and `runOnEntityAtFixedRate` bind work to an entity's region; `runAtRegion` and `runAtRegionLater` bind to a location's region; `runGlobal` and `runGlobalLater` run on the global region. `ownsRegion(entity)` and `ownsRegion(location)` tell you whether the current thread may safely touch that entity or location right now. Times are in server ticks. Because the binding is guarded by `@ConditionalOnMissingBean`, a plugin can register its own `PlatformScheduler` to override it; see [Conditions Explained](ConditionsExplained) and [Configuration Beans Explained](ConfigurationBeansExplained) for how that resolves.

`Utils` layers a few conveniences on top for the common cases. `Utils.sync(scheduler, entity, runnable)` and `Utils.syncLater(scheduler, entity, runnable, delayTicks)` are shorthands for entity-region scheduling, `Utils.playSound(scheduler, player, name)` resolves a name through `SoundCompat` and plays it on the player's region thread, and `Utils.millisToTicks(millis)` converts a duration to ticks. `Utils` also holds `getItemFromConfig(ConfigurationSection)` for reading an item straight from config into an `ItemBuilder`, `tryElsePrint(Runnable)` for swallow-and-log execution, and a set of small collection helpers such as `shuffleList`, `removeDuplicates`, and `find`.

## Temporary chat conversations with ChatUtils

`ChatUtils` starts a short back-and-forth with a single player: you ask a question, the player types an answer in chat, and your callback receives it. It removes the entire boilerplate of registering a chat listener, tracking which players are mid-prompt, cancelling the event so the reply is not broadcast, and hopping off the async chat thread before you touch the world.

```java
ChatUtils.with(player)
    .firstPrompt("#ffaa00Enter an amount, &7or type &ccancel")
    .timeout(30, TimeUnit.SECONDS)
    .onTimeout(p -> p.sendMessage("§cTimed out."))
    .onChat(ctx -> {
        String message = ctx.getMessage();
        if (message.equalsIgnoreCase("cancel")) {
            ctx.end();
            return;
        }
        try {
            int amount = Integer.parseInt(message);
            ctx.getPlayer().sendMessage("Got " + amount);
            ctx.end();
        } catch (NumberFormatException e) {
            ctx.getPlayer().sendMessage("Invalid number, keep trying.");
        }
    });
```

You obtain a builder from `ChatUtils.with(player)`, configure it, and finish with `onChat(...)`, which starts the conversation and returns nothing. The callback receives a `ChatContext` for each message the player sends: `getPlayer()` and `getMessage()` read the input, and `end()` closes the conversation. A callback that does not call `end()` stays active, so the player's next message runs it again. That is the whole re-prompt pattern: in the example above, an unparseable number leaves the conversation open and the player simply tries once more, while a valid number or `cancel` ends it.

While a conversation is active the player's chat is intercepted and never reaches public chat, which is exactly what you want for a private prompt. The reply is captured on Bukkit's async chat thread, but your callback runs on the main or region thread by default, through the same [PlatformScheduler](UtilitiesExplained#scheduling-on-the-right-thread) described above, so it is safe to touch the world, the player's inventory, or other entities from inside it. If your callback only touches thread-safe API and you want the lowest latency, add `.async()` to run it inline on the chat thread instead. We recommend leaving the default on unless you have a specific reason.

`firstPrompt(String)` is optional and is treated as [ChatMarkup](UtilitiesExplained#rich-chat-markup-with-chatmarkup) source, so hex, colour codes, and click or hover tags in your prompt render the moment the conversation starts. `timeout(duration, unit)` sets an inactivity window that resets on every message the player sends, so a player who keeps typing is never kicked out mid-flow; when it elapses, `onTimeout(Consumer<Player>)` fires and the conversation ends. `onEnd(BiConsumer<Player, EndReason>)` runs whenever the conversation finishes for any reason, which is the right place to re-open a menu or re-enable UI. The `EndReason` tells you why: `ENDED` when the callback called `end()`, `TIMEOUT` on inactivity, `DISCONNECT` when the player left, `PLUGIN_DISABLE` when the plugin is shutting down, and `REPLACED` when a new prompt started for a player already in one. A conversation also ends by itself when the player disconnects, so you never leak state for a player who logged off mid-prompt.

`ChatUtils` is the one helper on this page that is not purely static plumbing. It is a thin facade over an internal component that the framework installs when the context becomes ready and tears down on disable, ending every open conversation with `PLUGIN_DISABLE`. Calling `ChatUtils.with(...)` before the context is ready throws `IllegalStateException`, which in practice never happens because you call it from plugin logic that runs well after startup; see [Lifecycle Explained](LifecycleExplained) for the phases involved. It currently listens on `AsyncPlayerChatEvent`, which is present on every Spigot and Paper build the framework targets.

## These are helpers, not beans

With the sole exception of `PlatformScheduler`, which is an injected bean, everything on this page is a plain helper you use directly. `ItemBuilder` is instantiated with `new`; `ItemUtils`, `ColorUtil`, `SoundCompat`, `ChatMarkup`, `HexSupport`, and `ChatUtils` expose static methods. The container does not scan, wire, or manage them, so you can call them from anywhere, including code that runs outside the container entirely. They live next to the adapter layer covered in [Spigot Integration Explained](SpigotIntegrationExplained), which is where the plugin-injection and listener-auto-registration machinery that the rest of your plugin relies on is documented.
