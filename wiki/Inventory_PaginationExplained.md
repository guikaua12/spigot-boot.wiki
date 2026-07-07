# Inventory Pagination Explained

```java
@RegisterView
public final class BlocksView extends View {

    private final Pagination<Material> blocks = paginate(Arrays.asList(Material.values()))
            .layout(Layout.ofSlots(10, 11, 12, 13, 14, 15, 16,
                                   19, 20, 21, 22, 23, 24, 25))
            .itemRenderer((ctx, item, index, material) -> item.item(new ItemStack(material)))
            .fallbackItem(ctx -> new ItemStack(Material.GRAY_STAINED_GLASS_PANE))
            .build();

    @Override
    protected void onInit(ViewConfigBuilder config) {
        config.title("&2Blocks").rows(4);
    }

    @Override
    protected void onFirstRender(RenderContext render) {
        render.slot(30, new ItemStack(Material.ARROW))
                .displayIf(blocks::canBack)
                .updateOnStateChange(blocks)
                .onClick(blocks::back);
        render.slot(32, new ItemStack(Material.ARROW))
                .displayIf(blocks::canAdvance)
                .updateOnStateChange(blocks)
                .onClick(blocks::advance);
    }
}
```

Pagination slices a list across pages and renders one page at a time into a set of slots, with navigation that updates itself. You declare it once as a field, the same way you declare [state](Inventory_StateExplained), and it behaves like state: each viewer has their own current page, their own loading status, and their own error, all stored per session. The declaration above pages every material through fourteen slots with previous and next arrows that hide at the ends, and it is the whole feature, not a sketch of it.

## Why declarative pagination?

Paging a list by hand means tracking a current page per player, recomputing the sublist, clearing the slots the last page used but this one does not, redrawing the arrows, disabling them at the boundaries, and doing all of it again on every navigation. Asynchronous data makes it worse: now you have a loading state, a possible error, stale responses arriving after the player has moved on, and a cache to manage.

We move all of that behind a token. You describe the source, the slots, and how to render one element, and the engine owns the page math, the slot clearing, the loading and error state, the stale-response handling, and the repainting. Navigation is a method call (`advance`, `back`, `switchTo`) and the arrows are ordinary [components](Inventory_ComponentsExplained) that watch the token, so they repaint reactively with no tick loop. The same declaration covers a fixed in-memory list and a database query that takes a second to return; only the [source factory](#the-four-sources) changes.

## Declaring a pagination

A pagination is built by one of four `View` factories that each return a `PaginationBuilder`, which you finish with `build()`. Like state factories, these run in a field initializer or the constructor and throw if you call them after the view registers.

The builder has a required core and optional extras. `itemRenderer(...)` is required and turns one element into one item; omitting it fails the `build()` with a message naming the view. The fill area is set by `layout(Layout)` for an explicit [fill order](Inventory_LayoutsExplained#the-layout-type-fill-order), or by `layoutChar(char)` to target a character in the view's [config layout](Inventory_LayoutsExplained#the-config-layout-naming-slots), which defaults to `'O'` when you set neither. `fallbackItem(Function<ViewContext, ItemStack>)` supplies the item painted into page slots that have no element (the tail of the last page); without it those slots are cleared. When you instead want a single item shown only on a page that settled with no elements at all, rather than this fill of every page's empty tail, reach for [`emptyStateItem`](#empty-state-and-loading-frames).

`itemRenderer` receives, in order, the context, a fresh [ItemComponentBuilder](Inventory_ComponentsExplained#the-builder) for the slot, the element's zero-based index within the current page, and the element itself:

```java
.itemRenderer((ctx, item, index, value) -> item.item(new ItemStack(Material.EMERALD, value)))
```

The builder it hands you is a full component builder, so a page item can have its own `onClick`, its own `displayIf`, and its own state subscriptions, exactly like a static component. The one rule is that the renderer must set an item with `item(...)`; a renderer that sets nothing leaves the slot showing its previous content, or the fallback on first paint.

## The reactive navigation idiom

A `Pagination` is itself a watchable [state token](Inventory_StateExplained#making-components-react), which is what makes self-updating arrows a three-line declaration. You gate visibility on `canBack` or `canAdvance`, subscribe with `updateOnStateChange(pagination)`, and act on click with `back` or `advance`:

```java
render.slot(30, new ItemStack(Material.ARROW))
        .displayIf(members::canBack)
        .updateOnStateChange(members)
        .onClick(members::back);
```

Every `Pagination` method takes the context, so `members::canBack` fits the `Predicate<ViewContext>` that `displayIf` requires. `members::back` goes to `onClick`, whose parameter is `Consumer<SlotClickContext>`, not `Consumer<ViewContext>`; the method reference still compiles because `SlotClickContext extends ViewContext`, so `back(ViewContext)` accepts the `SlotClickContext` the handler is handed. When the page changes, the token changes, the arrows repaint, and the disabled arrow at a boundary simply vanishes because its `displayIf` now returns false. If you place arrows on [config-layout characters](Inventory_LayoutsExplained), use `layoutSlot('<')` and `layoutSlot('>')` instead of raw slots; the rest is identical.

The full navigation surface, all taking a context, is: `currentPage` (one-based), `totalPages` (always at least one), `totalElements`, `canBack` and `canAdvance`, `back`, `advance`, and `switchTo(page)` for a direct jump. `switchTo` clamps rather than rejects: a page below one becomes one, and a page past the end becomes the last page once the total is known. The navigation methods are main-thread only, which a click handler always satisfies.

## The three geometries

The same source and renderer can flow through three different page shapes, chosen on the builder.

The default is normal pagination: contiguous chunks, each page holding as many elements as the layout has slots, the way a list of search results pages. Page two is the slots-worth of elements after page one.

`scroll()` makes it a sliding window that advances one element per page, so consecutive pages overlap by all but one element. This suits a ticker or a fine-grained scroll through a sequence rather than discrete pages.

`patterns(Layout... patterns)` cycles a list of fill patterns: page one uses the first pattern, page two the second, wrapping around, with each pattern free to use a different number of slots in a different shape. The engine clears the previous pattern's slots that the next one does not reuse, so different-sized patterns leave no residue. `patterns(...)` cannot be combined with `layout`, `layoutChar`, or `scroll`, and each pattern must contain at least one slot; the builder enforces both at `build()`.

## The four sources

Where the elements come from is the one thing that differs between an in-memory list and a live query, and it is chosen by which factory you call.

`paginate(List<T>)` is the eager case: the list is copied once, when the factory runs, into a single immutable source shared by every viewer. Later mutations of your original list are never seen. This is right for fixed data known at view construction, like an enum's values or a static catalog.

*Note:* the eager factory reads your list immediately, in the field initializer, which in Java runs before your constructor assigns any injected fields. So a list that comes from an injected collaborator cannot be passed to `paginate(List)` in a field initializer; the field would still be null. Use `paginate(ctx -> service.items())` or `paginateAsync(...)` instead, whose source is read later, per viewer, at open time, by which point injection has completed.

`paginate(Function<ViewContext, List<T>>)` is the lazy case: the function runs once per viewer at pagination initialization, on the main thread, producing that viewer's list. It is the right choice when the elements differ per player, and it is refreshable: calling `refresh(context)` re-invokes the function and swaps in the new list, which is how you build a "reload" button over data that can change.

`paginateAsync(AsyncPageSupplier<T>)` is the asynchronous case, covered [below](#asynchronous-pages). Each viewer gets a fresh async source, so request ids, caches, loading state, and errors are never shared between players.

`paginateSource(Function<ViewContext, PageSource<T>>)` is the escape hatch: you supply a custom [PageSource](#writing-a-custom-source) per viewer. Reach for it only when the three built-in flavors do not fit.

## Asynchronous pages

When a page comes from a database or a web service, you do not want to block the main thread waiting for it. `paginateAsync` takes an `AsyncPageSupplier`, a function from a page request to a `CompletableFuture` of a result, and the engine handles everything around it: it shows a loading item while the future is pending, applies the result when it arrives, ignores responses for pages the player has already navigated away from, and surfaces failures through your error callback.

```java
private final Pagination<Integer> numbers = paginateAsync(MembersView::loadPage)
        .itemRenderer((ctx, item, index, value) -> item.item(new ItemStack(Material.EMERALD, value)))
        .loadingItem(ctx -> new ItemStack(Material.CLOCK))
        .onError((request, error) -> LOGGER.warning("page " + request.getPage() + " failed: " + error))
        .requestTimeout(Duration.ofSeconds(10))
        .cacheTtl(Duration.ofSeconds(15))
        .build();
```

The supplier receives a `PageRequest` and must honor its `getOffset()` and `getPageSize()`, which are the authoritative bounds: fetch `pageSize` elements starting at `offset`. The `getPage()` value is informational only; deriving the offset from the page number is wrong for scroll geometry, where the offset advances by one per page. The supplier returns a `PageResult.of(items, totalElements)`, where `totalElements` is the size of the whole backing set so the engine can compute the page count, and `items` is at most one page worth (an oversized list is truncated with a warning):

```java
private static CompletableFuture<PageResult<Integer>> loadPage(PageRequest request) {
    return CompletableFuture.supplyAsync(() -> {
        List<Integer> items = query(request.getOffset(), request.getPageSize());
        return PageResult.of(items, TOTAL_ELEMENTS);
    });
}
```

The async-only builder options are `loadingItem(Function)`, which fills every page slot while a load is pending, or its [slotted overload](#empty-state-and-loading-frames) which paints the loading item into chosen slots only; `onError(PaginationErrorCallback)`, which runs on the settle thread (the main thread under the default dispatcher) when a load fails for any reason, including a timeout; `requestTimeout(Duration)`, after which a pending request is failed with a `TimeoutException` and the future cancelled; `cacheTtl(Duration)`, which caches settled pages for that long; and `cacheMaxPages(int)`, which bounds the cache as an LRU and defaults to 128. All five are rejected on a non-async source at `build()`, and `cacheMaxPages` requires `cacheTtl`, since a cache with no expiry has nothing to bound.

The reactive idiom extends to loading state. Because the pagination token changes when a load settles, a component that reads `isLoading(ctx)` and watches the token flips between a spinner and the real content on its own:

```java
render.layoutSlot('I')
        .item(ctx -> new ItemStack(numbers.isLoading(ctx) ? Material.CLOCK : Material.PAPER,
                Math.max(1, numbers.currentPage(ctx))))
        .updateOnStateChange(numbers);
```

You can also read `lastError(ctx)`, which holds the most recent failure or null and is cleared when a new request dispatches, and call `refresh(ctx)` to invalidate the cache and reload the current page.

*Note:* until the first async load settles, totals are unknown, so `totalPages` reports one and `canAdvance` reports false. Render your arrows from a watched component, as above, rather than reading the count once at first render, so they appear when the first page arrives.

## Caching, timeouts, and stale responses

The async source is careful about correctness under fast navigation. Each request gets a monotonically increasing id, and only the latest request's response is applied; a slow page two that returns after the player jumped to page five is discarded. A cache hit or an immediate failure settles synchronously, while a genuinely async completion is marshalled to the main thread by a settle dispatcher, so your renderer and error callback always run on the main thread under the default `BukkitSettleDispatcher`. The cache is keyed by offset and page size rather than by page number, which keeps it correct for scroll geometry where the same page number can mean different offsets.

The request timeout uses a single shared daemon scheduler for the whole module. The [module's disable hook](Inventory_ViewsExplained#discovery-and-registration) shuts it down when your plugin unloads, so it does not outlive the plugin or pin its classloader, and it is recreated lazily the next time a timeout-bearing request runs. You never manage it.

## Empty-state and loading frames

```java
private final Pagination<String> results = paginateAsync(this::search)
        .layoutChar('O')
        .itemRenderer((ctx, item, index, value) -> item.item(new ItemStack(Material.PAPER)))
        .loadingItem(ctx -> new ItemStack(Material.CLOCK), 22)
        .emptyStateItem(ctx -> new ItemStack(Material.BARRIER), 22)
        .build();
```

The plain `fallbackItem` and `loadingItem(Function)` fill *every* uncovered slot of the layout, which is right for a dense grid of results but wrong for the common minimalist case: one centered "no results" barrier, or a single spinner in the middle of the chest while a query runs. The slotted forms above paint into exactly the slots you name and leave the rest of the layout empty, so slot 22 alone carries the message and the other thirteen stay blank.

`emptyStateItem(Function, int... slots)` paints its item only when the current page settled with zero elements, and only into `slots`; a page that holds any element renders no empty-state item at all. That trigger is deliberately different from `fallbackItem`, which fills the empty tail of *every* page including a half-full last page, so the two are separate methods rather than one overloaded name. When you set both and a page comes back empty, the empty-state item takes its slots and the `fallbackItem` fill is suppressed for that paint, so you never get a lone barrier ringed by filler panes. `emptyStateItem` works on eager and async sources alike, the same as `fallbackItem`.

`loadingItem(Function, int... slots)` is the slotted overload of [`loadingItem(Function)`](#asynchronous-pages): the same trigger, shown while an async load is in flight, restricting only where the item paints. Like the unslotted form it is async-only, so calling it on a `paginate`, `paginate(Function)`, or `paginateSource` builder fails the `build()` with a `ViewConfigurationException`. The unslotted `loadingItem(fn)` keeps its fill-every-slot behavior untouched; Java overload resolution picks the slotted method only when you pass an explicit slot list, so existing `loadingItem(fn)` calls are unaffected.

Neither method has a no-slots form, because a slot list is the entire point of them. Passing an empty `slots` array, or any negative slot, throws `IllegalArgumentException`; a null item or null array throws `NullPointerException`. The item function is evaluated once per slot at paint time, so every slot receives its own fresh `ItemStack` and you never alias one mutable stack across several slots.

The slots are absolute container slots, the same coordinate space as [`Layout.ofSlots`](Inventory_LayoutsExplained#the-layout-type-fill-order) and component slots, and they may point anywhere the view's rows reach, including outside the pagination's own fill layout: a footer message in slot 49 of a six-row chest whose pagination fills the rows above is fine. A slot beyond the view's bounds throws a `ViewConfigurationException` when the view opens. So does a frame slot that lands on a [static component](Inventory_ComponentsExplained) or on another pagination's slots, both covered under [sharp edges](Inventory_SharpEdgesAndTips#pagination); a frame slot that coincides with the pagination's own layout slots, the slot-22 case above, is the normal use and always allowed.

When more than one frame could apply, the binding picks exactly one mode per repaint, in this order: a loading frame with slots first, then an empty-state frame with slots, then the ordinary page fill. Loading wins over empty because a page still in flight is not yet known to be empty, so you never flash a "no results" barrier mid-load. A single slot may back both features for one pagination, as slot 22 does above: it shows the spinner while loading, the barrier once the load settles with nothing, and a normal element or a cleared slot otherwise, with no validation error because the two modes never overlap in time.

Frame items are decorative and inert, exactly like [`fallbackItem`](#declaring-a-pagination). They are painted straight into the inventory and never registered as element components, so a click on the barrier or the spinner resolves no component and falls through to the view's default [click policy](Inventory_ComponentsExplained#how-clicks-are-routed) rather than an element handler, even when the frame slot sits outside the layout. If the empty case needs a clickable affordance, a "search again" button when nothing matched, declare an ordinary [component](Inventory_ComponentsExplained) on a slot outside the pagination and gate its visibility on a [watched](Inventory_StateExplained#making-components-react) read of the token; the frame paints the message and the component carries the click.

## Writing a custom source

If none of the three built-ins fit, `paginateSource` lets you implement `PageSource<T>` yourself. The contract is small but strict: `request(PageRequest, onSettle)` must call the `onSettle` callback at most once with exactly one of a result or an error (and may legitimately never call it, for a request that gets superseded), it may settle synchronously or on any thread, and `isLoading()` must report false once the latest request has settled. You also implement `totalElements()`, `totalsKnown()`, `lastError()`, `elements()`, and an optional `invalidate()`. Most plugins never need this; the eager, lazy, and async factories cover the ordinary cases, and the async source in particular already solves the hard parts of off-thread loading for you.
