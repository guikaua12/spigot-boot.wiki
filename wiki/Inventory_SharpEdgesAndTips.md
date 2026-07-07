# Inventory Sharp Edges And Tips

The behaviors below are real, taken from the implementation, and each one has bitten someone or will. Read this page before you ship. Each item states what happens, what it costs you, and what to do instead.

## Views, configuration, and discovery

- **Discovery is scoped to your plugin's main-class package.** A `@RegisterView` class outside that package tree is never registered, and opening it throws [UnknownViewException](Inventory_ViewsExplained#opening-and-navigating). Keep views under your plugin's root package.
- **A view needs an injectable constructor.** A view with no usable constructor fails registration with "No injectable constructor found for view: ...". A no-arg constructor or a constructor of injectable beans both work.
- **Config is validated at boot, not on first open.** Rows outside 1 to 6, a layout row that is not exactly nine characters, or setting neither rows nor layout throws a `ViewConfigurationException` at startup. This is a feature: you find out at deploy, not when a player clicks.
- **`scheduleUpdate(0)` and any negative value silently disable scheduling.** It is not an error. If your scheduled updates are not firing, check that you passed a positive tick count.
- **The update interval is read once, when the session first renders.** There is no live rescheduling. Changing the configured interval affects only sessions opened afterward.
- **Inside `onOpen`, prefer `cancelOpen()` over `close()`.** `cancelOpen()` aborts with zero side effects and leaves the player's current view untouched; `close()` would tear down whatever they already had open. `onOpen` also has no `inventory()`, `update()`, or `updateTitle()`; use `overrideTitle` for the title.
- **Navigation from `onClose` is dropped and logged at SEVERE.** A close handler is teardown; it cannot open another view. `update()` and `updateTitle()` throw there too. Do navigation from a click handler or `onOpen` instead.
- **Known limitation: a view opened while another plugin cancels `InventoryOpenEvent` can leave a ghost session.** The session stays active until the player quits or opens something else. This is a candidate fix for a future release; be aware if you stack plugins that veto inventory opens.

## State

- **State factories are legal only in field initializers or the constructor.** Calling `mutableState`, `lazyState`, `initialState`, `sharedState`, or a `paginate*` factory inside a handler throws, because the token table freezes when the view registers. Declare tokens as fields.
- **`mutableState(value)` shares one initial instance across every viewer.** If that initial is mutable, like a list or a map, every session mutates the same object. Use `mutableState(ctx -> new ArrayList<>())` for any mutable initial so each session gets its own.
- **A per-context `set` repaints only at the end of an engine entry point.** Inside a click or update handler this is automatic. From your own scheduler task holding a [contextOf](Inventory_ViewsExplained#touching-a-session-from-outside-a-handler) context, a bare `set` will not repaint until the next entry point; follow it with `ctx.update()` on the main thread, or model the value as `sharedState`.
- **`SharedState.update`'s function must be side-effect free; `MutableState.update`'s may have side effects.** Shared update is a compare-and-set loop that can run the function more than once under contention. Do any side effect after the update, not inside it.
- **`SharedState` is not a `State`.** It has no per-context dimension, so you read it with `get()` and not `get(context)`. It is still watchable by components.
- **`updateOnStateChange` accepts only framework tokens.** Passing a `StateToken` you implemented yourself throws. Watch only tokens produced by the `View` state and pagination factories.
- **A pure `lazyState` never triggers a repaint on its own.** It is read-only and nothing ever marks it dirty, so watching one with `updateOnStateChange` has no effect. Use it for memoized per-session constants, not for values that change.

## Components and clicks

- **Two components cannot share a slot.** The second declaration throws "slot ... is already bound to another component". There is no last-writer-wins; overlaps are a fail-fast error.
- **A component with no item source fails at first render.** Call `item(ItemStack)` or `item(Function)`; a component that declares only an `onClick` and no item is rejected.
- **Every click is cancelled by default, including in the player's own inventory.** Bottom-inventory clicks never reach a component and are delivered only to the view-level [onClick](Inventory_ComponentsExplained#how-clicks-are-routed) with `isPlayerInventory()` true. A component's `cancelOnClick(false)` only affects the view's own container, never the bottom inventory.
- **A safety floor force-cancels item-movement actions even if your handler un-cancels.** Collect-to-cursor, shift-moving an item out of the bottom inventory, and hotbar swaps that target the top container are always cancelled. You cannot accidentally open a dupe by calling `setCancelled(false)`.
- **A double-click does not reach an untyped `onClick`.** Minecraft synthesizes a second collect-to-cursor event; without this rule a single user double-click would fire your handler twice. Register `onClick(ClickType.DOUBLE_CLICK, ...)` explicitly if you want to handle it.
- **A throwing item function or `displayIf` freezes the slot at its previous content; it does not clear it.** A `displayIf` that returns false clears the slot. So a hidden component blanks, but a buggy one keeps showing the last good item, and the failure is logged.
- **Two paginations cannot share a slot.** A target or frame slot already claimed by another pagination throws "slot ... is bound to two paginations" when the view opens. Give each pagination its own slot region.

## Layouts

- **Config layout rows must be exactly nine characters.** A short or long row throws at boot naming its index. Pad with spaces to nine.
- **`Layout.ofGrid` fills by character code point, not by reading order.** Items flow in the order the characters sort (`0`-`9`, then `A`-`Z`, then `a`-`z`), with same-character slots row-major. For a plain left-to-right fill, use a single repeated character or `Layout.ofSlots` with the slots already in order.
- **`Layout.ofSlots` rejects out-of-range and duplicate indices but allows an empty list.** Indices must be 0 to 53 and unique. Passing no slots is not an error, so a typo that drops all your slots fails later rather than at the factory.
- **A pagination with no layout and no config `'O'` slots fails at registration.** The default fill target is the layout character `'O'`, so a `paginate(...).build()` either needs a `.layout(...)`, a `.layoutChar(...)`, or a config layout containing `'O'`.

## Pagination

- **`switchTo` clamps an out-of-range page rather than throwing.** A page below one becomes page one, and a page past the end becomes the last page once the total is known.
- **Until the first asynchronous load settles, totals are unknown.** `totalPages` reports one and `canAdvance` reports false. Render navigation from a component that watches the pagination token, so the arrows appear when the first page arrives, rather than reading the count once at first render.
- **`PageRequest.getOffset()` and `getPageSize()` are authoritative; `getPage()` is informational.** Fetch by offset and size. Deriving the offset from the page number is wrong for scroll geometry, where the offset advances by one per page.
- **`PageResult` items must not exceed the page size, and `totalElements` must be non-negative.** An oversized page is truncated with a warning; a negative total throws. Return exactly the page you were asked for.
- **The async-only options are rejected on a non-async source, and `cacheMaxPages` requires `cacheTtl`.** `loadingItem`, `onError`, `requestTimeout`, `cacheTtl`, and `cacheMaxPages` only build on a `paginateAsync` source, and a max-pages cap with no TTL throws at build, even though the cap defaults to 128.
- **Without a `loadingItem`, loading slots show the fallback item or clear.** There is no built-in spinner. Provide a `loadingItem` if you want a distinct loading frame.
- **A null future or null result is a failed load; a hung future loads forever unless you set `requestTimeout`.** Always set a `requestTimeout` on a source that can stall, or a stuck request leaves the page spinning until the player navigates away.
- **`refresh` invalidates the entire async cache.** The cache is keyed by offset and page size, and refresh clears all of it before reloading the current page. For lazy sources, `refresh` re-invokes your source function.
- **`paginate(list)` copies the list once and shares an immutable source across viewers.** Later mutations of your list are never seen. For data that changes, use `paginate(ctx -> currentList())` and call `refresh(ctx)`.
- **`paginate(list)` reads its list in the field initializer, before injected fields are assigned.** Java runs field initializers ahead of the constructor body, so passing an injected collaborator's data to the eager factory reads a still-null field. Source data from an injected service must use `paginate(ctx -> service.items())` or `paginateAsync(...)`, whose source runs per viewer at open time.
- **`emptyStateItem` and the slotted `loadingItem(fn, slots)` need at least one slot.** There is no fill-all form: an empty slot array or a negative slot throws `IllegalArgumentException` at build, and a null item or array throws `NullPointerException`. To fill the whole layout instead, use `fallbackItem` or `loadingItem(fn)`.
- **`emptyStateItem` triggers on the current page, not the whole source.** It paints only when the settled page has zero elements, so a partially filled last page shows no empty-state item, and on a fully empty page it suppresses the `fallbackItem` fill. It works on eager and async sources alike.
- **The slotted `loadingItem(fn, slots)` is async-only and beats the empty-state frame.** It builds only on a `paginateAsync` source and throws `ViewConfigurationException` otherwise. While a load is in flight the loading frame wins, because a page in flight is not yet known to be empty.
- **Empty-state and loading frame items are inert.** They are painted into the inventory, not registered as components, so a click on them follows the view's default policy rather than a handler. Put any clickable affordance on a separate component slot outside the pagination.
- **Frame slots are absolute and may lie outside the layout, but must not collide.** A slot past the view's rows, a slot already bound to a component ("slot ... is bound to both a component and a pagination frame item"), or one owned by another pagination throws when the view opens. A frame slot that coincides with the pagination's own layout slots is allowed and is the usual centered-message case.

## Placeholders, titles, and threading

- **The placeholder applier is chosen by classpath presence of PlaceholderAPI.** With PlaceholderAPI absent, placeholders pass through unchanged. The PlaceholderAPI applier passes a null player straight through to PlaceholderAPI, so guard the player yourself if a code path can resolve placeholders with no player.
- **Live title updates below 1.20 need a matching NMS module version, and the updater is resolved eagerly at boot, not on first `updateTitle`.** The default `titleUpdater()` bean factory returns `InventoryApiNMS.getTitleUpdater()::update`, a bound method reference whose receiver is evaluated the moment the factory runs. `ViewEngine` is a `@Component` with a required `TitleUpdater` constructor parameter, so DI must produce that bean during context startup. On an unsupported pre-1.20 revision `getTitleUpdater()` throws `IllegalStateException` (listing the supported versions: 1.8.8, 1.12.2, 1.16.5, 1.17.1, 1.18.2, 1.19.4) while the engine is being constructed, so the plugin fails to enable at boot regardless of whether any view ever calls `updateTitle`. A view that only sets its title in `onInit` does avoid the runtime title-update code path, but it does not make the plugin start on an unsupported version, because the throw happens before any view opens. To support other versions, register a custom [TitleUpdater](Inventory_PlaceholdersAndTitlesExplained#version-support-for-titles) bean, which (via `@ConditionalOnMissingBean`) replaces the default and skips the failing NMS resolution.
- **All handlers run on the main thread, and state and navigation writes are main-thread only.** This is never a constraint inside a handler. The only thread-safe write path is `sharedState`, whose writes from any thread are marshalled to the main thread and coalesced per view per tick.
- **In serverless unit tests, the main-thread assertion is a no-op.** When there is no Bukkit server, off-main misuse is not caught, so a test passing does not prove your threading is correct on a live server. Verify threading with an integration test under MockBukkit or a real server.
