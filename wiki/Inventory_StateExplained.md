# Inventory State Explained

```java
@RegisterView
public final class CounterView extends View {

    private final MutableState<Integer> clicks = mutableState(0);

    @Override
    protected void onInit(ViewConfigBuilder config) {
        config.title("&aClicks").rows(1);
    }

    @Override
    protected void onFirstRender(RenderContext render) {
        render.slot(4)
                .item(ctx -> new ItemStack(Material.DIAMOND, Math.max(1, clicks.get(ctx))))
                .updateOnStateChange(clicks)
                .onClick(ctx -> clicks.update(ctx, n -> n + 1));
    }
}
```

State is how a view holds per-player values without per-player fields. A view is a singleton: one instance serves every viewer at once, so a plain field like `private int clicks` would be shared by everyone, which is never what you want. A state token is a per-context cell: each open session gets its own value, the framework stores and drops it with the session, and components that watch the token repaint themselves when it changes. The counter above works correctly for a thousand simultaneous players because `clicks` is a token, not a field.

## Why reactive state instead of manual repainting?

The blunt way to keep a GUI fresh is a tick loop: schedule a repeating task, and every tick rebuild every item whether or not anything changed. It is wasteful when nothing moves and laggy when it runs too often, and the per-player data ends up in a stringly-typed map you cast out by hand.

We avoid both halves of that. The data lives in typed tokens with real generic types, declared as final fields and resolved per session, so there is no casting and no shared-mutable-field bug. And the repainting is reactive: you write to a token, you name which components depend on it with [updateOnStateChange](#making-components-react), and the engine repaints exactly those components exactly once, at the end of the current tick's work. Nothing polls, nothing rebuilds slots that did not change, and a value that changes ten times in one click still triggers a single repaint.

## Declaring tokens

State factories live on `View` and are `protected final`. You call them in a field initializer or the constructor, never later. This is enforced: the token table freezes when the view registers, and a factory called after that (inside a handler, say) throws an `IllegalStateException` telling you state factories are only legal in field initializers or the constructor. The rule exists because tokens are assigned stable storage slots at registration; creating one mid-flight would have nowhere to live.

There are four kinds of token, each for a different lifetime and source.

`mutableState` is the workhorse: a per-context value you read and write. It comes in two forms. `mutableState(T initialValue)` seeds every context with one shared initial object, which must be immutable, because every session sees the same instance until it writes its own. `mutableState(Function<ViewContext, T> initialValue)` computes a fresh initial per context on first read, which is what you want whenever the initial is mutable:

```java
private final MutableState<List<String>> notes = mutableState(ctx -> new ArrayList<>());
```

If you wrote `mutableState(new ArrayList<>())` instead, every viewer would share and mutate the same list. The function form gives each session its own.

`lazyState(Function<ViewContext, T>)` is a read-only value computed once per context, on the main thread, on first read, and cached for the rest of the session. Use it for a derived value that is expensive to compute and does not change for a given open, like the player's rank looked up from a database when the view opens. It has no setter; it is a memoized per-session constant.

`initialState(String key, Class<T> type)` is a mutable token seeded from the [ViewArguments](#binding-arguments-with-initialstate) the opener passed. `sharedState(T)` is the odd one out, a single value shared by every viewer of the view, covered [below](#shared-state-across-viewers).

## Reading and writing

A per-context token is always accessed with the context in hand. You read with `get(context)` and write with `set(context, value)` or, for a read-modify-write, `update(context, function)`:

```java
String current = item.get(ctx);
item.set(ctx, Material.EMERALD.name());
clicks.update(ctx, n -> n + 1);
```

`update` is the safe way to increment or append, because it reads and writes atomically against the session's storage in one call. Its function runs exactly once on the current value, so side effects inside it are fine. Only `set` and `update` are main-thread only (they call `ThreadUtils.assertMainThread` and throw an `IllegalStateException` off the main server thread); `get` is callable from any thread, though the value it returns is only coherent on the main thread. Inside a handler this distinction never matters, since handlers already run on the main thread.

## Making components react

Writing a token marks it dirty; it does not by itself repaint anything. A component repaints because you told it to watch the token with `updateOnStateChange`:

```java
render.slot(4)
        .item(ctx -> renderBalance(ctx))
        .updateOnStateChange(balance);
```

Now whenever `balance` changes, this component's item function runs again and the slot updates. The dependency is explicit rather than tracked automatically, which means you can see, in the declaration, exactly what makes a slot refresh. A component can watch several tokens by passing them all, and a [pagination](Inventory_PaginationExplained) token is itself a watchable token, which is why navigation arrows pass the pagination to `updateOnStateChange`.

The repaint is scoped and coalesced. When a handler returns, the engine drains every token that was marked dirty during it and repaints only the components watching those tokens, each at most once, no matter how many times the value changed. A component that watches nothing never repaints from state at all; it paints once at first render and stays.

## Binding arguments with initialState

When one view opens another with [arguments](Inventory_ViewsExplained#passing-arguments), the target reads them through an `initialState` token. The token names a key and a type, and the engine seeds it from the matching argument at open time, type-checking the value at the open site so a wrong type fails loudly:

```java
@RegisterView
public final class ConfirmView extends View {

    private final MutableState<String> item = initialState("item", String.class);

    @Override
    protected void onFirstRender(RenderContext render) {
        render.slot(4).item(ctx -> new ItemStack(Material.valueOf(item.get(ctx))));
        render.slot(8, new ItemStack(Material.LIME_WOOL))
                .onClick(ctx -> {
                    ctx.player().sendMessage("Purchased " + item.get(ctx));
                    ctx.close();
                });
    }
}
```

Because it is a `MutableState`, you can also write to it after open; an argument that was absent simply reads null until you set it. It is a typed, per-session cell with the key and type declared once at the top of the class instead of restated and cast at every read.

## Shared state across viewers

Some values are not per-player at all. A leaderboard's top three, a global event countdown, the number of items left in a limited sale: every viewer should see the same value, and it changes from outside any one session, often from another thread. `sharedState(T)` is built for exactly this:

```java
private final SharedState<List<String>> topThree =
        sharedState(Arrays.asList("-", "-", "-"));
```

A shared token has no per-context dimension, so its methods take no context: `get()`, `set(value)`, and `update(function)`. It is one atomic cell per view singleton, writable from any thread. When you write it, the framework marshals the repaint onto the main thread and applies it to every open session of that view at once, so a background task that recomputes the leaderboard can call `topThree.set(...)` directly and every open leaderboard refreshes:

```java
render.slot(3 + i)
        .item(ctx -> rankItem(rank))
        .updateOnStateChange(topThree);
```

Two cautions specific to shared state. Its `update` function may run more than once under contention, because it is a compare-and-set loop, so it must be free of side effects (do the side effect after, not inside). And because the write may come from any thread, prefer `update` over a `get` then `set` when you are computing a new value from the old one.

## When a write does not repaint

The reactive guarantee is precise: a `set` repaints at the end of the engine entry point that contained it, which means a click handler, an `onUpdate` pass, or a settled page load. If you grab a context with [contextOf](Inventory_ViewsExplained#touching-a-session-from-outside-a-handler) from your own scheduler task and call `set` on a per-context token, nothing drains the dirty set, because you are not inside an engine entry point; the slot will not refresh until the next click or scheduled update happens to run. The fix is to follow the write with an explicit `ctx.update()` on the main thread, which forces a repaint, or to model the value as `sharedState`, whose write schedules its own main-thread flush. For per-player values driven by external events, `contextOf(player)` plus `set` plus `update` is the reliable pattern; for view-wide values, shared state does it for you.

Finally, a guard against runaway feedback: if a repaint writes state that triggers another repaint that writes more state, the engine caps the cascade at eight passes and then drops the remaining dirty tokens with a warning. You will only ever hit this with an accidental loop (a component whose item function writes the very token it watches), and the warning names the view so you can find it.
