# Inventory Views Explained

```java
@RegisterView
public final class ProfileView extends View {

    @Override
    protected void onInit(ViewConfigBuilder config) {
        config.title("&9Your profile").rows(3);
    }

    @Override
    protected void onOpen(OpenContext open) {
        if (open.player().hasPermission("profile.view")) {
            return;
        }
        open.player().sendMessage("You cannot open that.");
        open.cancelOpen();
    }

    @Override
    protected void onFirstRender(RenderContext render) {
        render.slot(13, new ItemStack(Material.PLAYER_HEAD))
                .onClick(ctx -> ctx.close());
    }

    @Override
    protected void onClose(CloseContext close) {
        if (close.reason() == CloseReason.PLAYER) {
            close.player().sendMessage("Come back soon.");
        }
    }
}
```

A view is a single class that owns one inventory's behavior across its whole life. You never construct it, never store the open inventory yourself, and never register a Bukkit listener for it. You extend `View`, annotate it with `@RegisterView`, and override the lifecycle handlers you care about. The engine instantiates the class once as a dependency-injected singleton, discovers it at boot, and from then on drives every open, click, update, and close through your handlers.

## Why a lifecycle of typed contexts?

A Bukkit inventory GUI is really a small state machine: it opens, it paints, it reacts to clicks, it refreshes, and it closes. The classic way to write one is a pile of `if` statements inside a giant `InventoryClickEvent` listener, sharing mutable fields, guarding against the player's own inventory, and hoping you cancelled the right events. That code is hard to read and easy to get wrong, and a single missed `setCancelled(true)` is a dupe bug.

We split that state machine into named phases and give each phase its own context object, so the method signature tells you exactly what you are allowed to do. Inside `onOpen` there is no container yet, so `OpenContext` does not offer you `inventory()`; it offers you `cancelOpen()` and title overrides instead. Inside `onClose` the session is tearing down, so `CloseContext` will not let you call `update()`. You cannot accidentally paint into a container that does not exist, because the type system does not expose the method. This is the same idea as the [method handler](MethodHandlersExplained) contexts in core, applied to the inventory lifecycle.

Every handler runs on the main server thread, invoked by the engine. You never have to think about thread-safety inside a view's handlers, with the single exception of [shared state](Inventory_StateExplained#shared-state-across-viewers), which is explicitly built for cross-thread writes.

## The lifecycle handlers

A view has six handlers, all `protected`, all with empty defaults, so you override only what you need.

- `onInit(ViewConfigBuilder config)` runs once per class, at registration, before any player ever opens it. This is where you set the title, the row count, and other [container configuration](#configuring-the-container). It is the only handler that does not receive a player, because there is no player yet.
- `onOpen(OpenContext context)` runs once per open, before the container is created. Use it to veto the open with `cancelOpen()`, to override the title or row count for this open only, or to read [arguments](#passing-arguments) before anything is built. It has zero rendering power on purpose.
- `onFirstRender(RenderContext context)` runs once per open, after the container exists and before the first paint. This is the only handler that may declare components, which is the subject of [Components Explained](Inventory_ComponentsExplained).
- `onUpdate(UpdateContext context)` runs on every update pass. Inspect `context.trigger()` to learn why the pass happened: a scheduled tick, a state change, an explicit `update()`, or a settled page load. Most views never need this, because [state](Inventory_StateExplained) repaints components for you.
- `onClick(SlotClickContext context)` is the view-level click fallback. It runs after a clicked component's own handler for top-container clicks, and it receives every click in the player's own inventory (where `context.isPlayerInventory()` is true). See [the click model](Inventory_ComponentsExplained#how-clicks-are-routed).
- `onClose(CloseContext context)` runs when the session tears down, carrying the `CloseReason`. Throwing here is caught and logged, and teardown always completes, so you can do cleanup work without fear of leaking a session.

## Discovery and registration

You do not register views. At boot, the module scans your plugin's main-class package (the package of the class you pass to `SpigotBoot`) and everything beneath it for classes carrying `@RegisterView`. When the [annotation processor](Inventory_GettingStarted#install) is on the build path, the same classes are found from a compile-time index instead of a runtime classpath scan, which is faster and avoids reflection at startup. Either way, the discovery category is the same, and the result is identical.

Each discovered class is instantiated once through the dependency manager, exactly like any other bean, so a view may declare collaborators in its constructor:

```java
@RegisterView
public final class ShopView extends View {

    private final EconomyService economy;

    public ShopView(EconomyService economy) {
        this.economy = economy;
    }
    // ...
}
```

The view needs an injectable constructor; if it has none, registration fails for that class with an `IllegalStateException` reading "No injectable constructor found for view: ...". After construction the view is itself registered as a bean, so you can inject a view instance elsewhere (its qualifier and primary status are honored), though in practice you reference views by class through `ViewService`.

Two failure modes are worth knowing. A class annotated `@RegisterView` that does not actually extend `View` is logged at `SEVERE` and skipped, never registered. And if one view throws during registration, the failure is logged at `SEVERE` for that class and the boot continues with the rest; one broken view does not take your whole plugin down. The boot finishes with an `INFO` line counting how many views registered.

## Configuring the container

`onInit` receives a `ViewConfigBuilder`. It is a small, fluent surface:

- `title(String)` sets the inventory title. Legacy `&` color codes are translated when the container is created, and [placeholders](Inventory_PlaceholdersAndTitlesExplained) are applied first if enabled. The title is the one required field.
- `rows(int)` sets the height, from 1 to 6 inclusive. The container size is always `rows * 9`; there is no separate size setter, because Bukkit chests are always nine columns wide.
- `layout(String... rows)` declares an ASCII layout whose characters name groups of slots, which [Layouts Explained](Inventory_LayoutsExplained) covers in full. A view sets either `rows` or `layout`, and if it sets both they must agree on height.
- `cancelOnClick(boolean)` and `cancelOnDrag(boolean)` set the default click and drag cancellation policy, both `true` by default. See [the cancellation model](Inventory_ComponentsExplained#cancellation-the-three-layer-model).
- `scheduleUpdate(long intervalTicks)` schedules a repeating `onUpdate` pass every N ticks. The default is `0`, which means no scheduled updates, and any value at or below zero is treated as disabled rather than an error.
- `applyPlaceholders(boolean)` toggles placeholder application for this view, on by default.

Validation runs when the config is built, right after `onInit` returns, and a bad config throws a `ViewConfigurationException` at boot with a precise message: rows outside 1 to 6 report "rows must be between 1 and 6, but was N", a layout row that is not exactly nine characters reports its index and actual width, and a view that sets neither rows nor layout is rejected. Because this happens at registration, a misconfigured view fails fast at startup, not on the first player who opens it.

*Note:* the config is frozen after `onInit`. It is immutable configuration shared by every open of the view. To vary the title or height per open, use the overrides below; to vary the contents per player, use [state](Inventory_StateExplained).

## Per-open overrides

`OpenContext` lets a single open deviate from the frozen config without mutating it. `overrideTitle(String)` and `overrideRows(int)` apply only to the session being opened; the next player gets the registered defaults again. This is how you build "the same view, but titled with the target player's name" without a separate view class.

`cancelOpen()` aborts the open entirely, with zero side effects. The container is never created, no session is registered, and crucially the player's currently open view, if any, is left untouched. That last guarantee is why you should prefer `cancelOpen()` over `close()` inside `onOpen`: cancelling means "never mind, leave things as they were", whereas closing would tear down whatever the player already had open. If `onOpen` itself throws, the engine treats it exactly like a cancel and logs the failure, so a buggy `onOpen` can never leave a half-built session behind.

## Opening and navigating

`ViewService` is the public entry point, a `@Service` bean you inject anywhere. Its surface is deliberately small:

- `open(Player, Class<? extends View>)` opens a view with no arguments.
- `open(Player, Class<? extends View>, ViewArguments)` opens a view with arguments.
- `close(Player)` closes whatever view the player has open, a no-op if they have none, with `CloseReason.API`.
- `contextOf(Player)` returns an `Optional<ViewContext>` for the player's live session, for the rare case where you need to touch a session from outside a handler.

If you open a class that is not a registered view, `open` throws `UnknownViewException` reading "view ... is not registered". We chose a thrown exception over returning `null`, because a typo in a view class is a programming error you want to hear about loudly, not a null you silently forget to check. `open`, `close`, and the navigation methods below are all main-thread only and throw `IllegalStateException` off the main thread.

From inside a handler you usually navigate without touching `ViewService` at all. Every context exposes `openView(Class)` and `openView(Class, ViewArguments)`, which close the current session with `CloseReason.REPLACED` and open the target. Components offer the even more direct `openOnClick(...)`, covered in [Components Explained](Inventory_ComponentsExplained#navigating-between-views). When you navigate from inside a click handler, the open is deferred to the end of the tick so it cannot tear down the session whose click is still being processed.

## Passing arguments

Navigation often needs to carry a value: which player's profile, which shop item, which page. `ViewArguments` is the typed, immutable carrier. Build it with the `of` factories for one or two pairs, or the builder for more:

```java
views.open(player, ConfirmView.class, ViewArguments.of("item", Material.DIAMOND.name()));
```

```java
ViewArguments args = ViewArguments.builder()
        .put("item", Material.DIAMOND.name())
        .put("price", 64)
        .build();
```

On the receiving side, the target view reads arguments through an [`initialState`](Inventory_StateExplained#binding-arguments-with-initialstate) token, which is type-checked at the open site, or directly from `context.arguments()` with `get(key, type)`, `require(key, type)`, or `has(key)`. A mismatched type or a missing required key throws an `IllegalArgumentException` naming the key, so wiring mistakes surface immediately rather than as a confusing class cast later.

## The contexts in detail

Every context extends a common `ViewContext` that exposes the player (`player()`, `playerId()`), the view instance (`view()`), the effective config (`config()`, with overrides applied), the plugin, the arguments, the live `inventory()`, and the session liveness (`isActive()`). It also carries the actions every phase shares: `update()` to force a full repaint, `close()` to end the session, `updateTitle(String)` to change the title in place, and the `openView(...)` navigation methods. State is not read or written through the context directly; it flows through [state tokens](Inventory_StateExplained), which resolve their per-session storage from the context you hand them.

Each phase then adds exactly what that phase needs and removes what it must not allow:

- `OpenContext` adds `overrideTitle`, `overrideRows`, `cancelOpen`, and `isOpenCancelled`, and forbids `inventory()`, `update()`, and `updateTitle()` because there is no container yet (use `overrideTitle` instead of `updateTitle` here).
- `RenderContext` adds the `slot(...)` and `layoutSlot(...)` component declarations from [Components Explained](Inventory_ComponentsExplained).
- `UpdateContext` adds `trigger()` so you can branch on why the update happened.
- `CloseContext` adds `reason()`, and turns `update()` and `updateTitle()` into errors and `close()` into a no-op, since the session is already tearing down.
- `SlotClickContext` adds the click details (`slot()`, `clickType()`, `item()`, `isPlayerInventory()`) and the cancellation controls (`setCancelled`, `isCancelled`, `rawEvent()`), described in [Components Explained](Inventory_ComponentsExplained#the-click-context).

The `CloseReason` enum tells `onClose` why the view ended: `PLAYER` (the player pressed escape), `API` (your code called `close()` or `ViewService.close`), `REPLACED` (you opened another view for the same player), `DISCONNECT` (the player quit), `PLUGIN_DISABLE` (your plugin is shutting down), and `OPEN_FAILED` (rendering threw before the container was ever shown). The `UpdateTrigger` enum tells `onUpdate` the cause of a pass: `SCHEDULED`, `STATE_CHANGE`, `EXPLICIT`, or `PAGINATION_SETTLE`.

## Scheduled updates, and why you rarely need them

`scheduleUpdate(20)` runs an update pass once a second for the life of every open session, firing `onUpdate` with `UpdateTrigger.SCHEDULED` and repainting components. It is the right tool for a clock that ticks on its own with no triggering event, like a countdown. It is the wrong tool for anything that changes in response to something, like a balance that updates when the player earns money. For that, write to a [state token](Inventory_StateExplained) and let the component repaint reactively; you avoid a timer that runs whether or not anything changed.

The interval is read once, when the session first renders. Changing a view's configured interval later does not reschedule a session already running, and there is no live rescheduling API. If you need a different cadence per open, set it through configuration before the session starts.

## Touching a session from outside a handler

Most code never needs this, but occasionally an external event (a scoreboard update, a chat command, a webhook) must poke a specific player's open view. `contextOf(player)` hands you the live `ViewContext` if the player has one open:

```java
views.contextOf(player).ifPresent(ViewContext::update);
```

The context you get is bound to that player's current session. If the player has since closed the view, the `Optional` is empty, and if you hold a context past the session's life and use a [state token](Inventory_StateExplained) with it, the token guard throws `StaleContextException` rather than reading freed storage. A context is a handle to one specific open, not to the view in general, and the framework enforces that boundary for you.
