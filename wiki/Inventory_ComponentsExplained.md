# Inventory Components Explained

```java
@Override
protected void onFirstRender(RenderContext render) {
    render.slot(11, new ItemStack(Material.LIME_WOOL))
            .onClick(ctx -> ctx.player().sendMessage("Accepted"));

    render.slot(15, new ItemStack(Material.RED_WOOL))
            .onClick(ctx -> ctx.close());

    render.slot(13)
            .item(ctx -> new ItemStack(ctx.player().isOp() ? Material.NETHER_STAR : Material.PAPER))
            .cancelOnClick(true);
}
```

A component is one slot's worth of behavior: an item to show and, optionally, what to do when it is clicked, when it should be visible, and when it should repaint. You declare components inside `onFirstRender` by selecting a slot on the `RenderContext` and chaining methods onto the [ItemComponentBuilder](#the-builder) it returns. The declaration order is the paint order, and the whole set is frozen into the session at the end of the first render.

## Why declare components instead of setting items?

The blunt approach to a GUI is to call `inventory.setItem(slot, stack)` and then, somewhere else entirely, write an `InventoryClickEvent` handler that switches on the slot number to decide what a click means. The item and its behavior live in two different places, kept in sync by hand, and the click handler has to re-derive everything it cancelled or allowed.

A component keeps an item and its behavior together. The slot, the item, the click handler, the visibility rule, and the repaint triggers are one fluent declaration. The engine owns the wiring: it paints the item, routes the matching click to your handler, evaluates visibility on every paint, and cancels the event according to the [policy](#cancellation-the-three-layer-model) you set. You describe what the slot is; you never write the plumbing that connects a raw click event back to it.

## Selecting a slot

`RenderContext` gives you four ways to pick where a component lives:

- `slot(int slot)` selects a raw slot index, zero-based, where 0 is the top-left and the maximum is `rows * 9 - 1`. An index outside the container throws a `ViewConfigurationException` naming the offending slot and the valid range, at render time.
- `slot(int row, int column)` selects by one-based row and column, which reads more naturally for grid positions; it computes the raw slot for you.
- `slot(int slot, ItemStack item)` is shorthand for `slot(slot).item(item)`, the common case of a static item you then add a handler to.
- `layoutSlot(char character)` and `layoutSlot(char character, ItemStack item)` select every slot that the view's [ASCII layout](Inventory_LayoutsExplained) assigns to that character. This is how you place a component by its position in a layout string rather than by counting slots. Using `layoutSlot` on a view with no layout, or with a character absent from the layout, throws a `ViewConfigurationException` telling you which.

## The builder

Every slot selector returns an `ItemComponentBuilder`. Its methods all return the builder, so you chain them.

The item comes from exactly one of two sources. `item(ItemStack)` sets a fixed item. `item(Function<ViewContext, ItemStack>)` sets a function recomputed on every repaint, which is how an item reflects current state: the function receives the live context and returns whatever item the current state implies. The two are mutually exclusive, and the last call wins, so a component is either static or dynamic, never both. A component with no item source at all is a mistake, and the engine rejects it at first render with a `ViewConfigurationException` reading "component for slots ... declares no item source; call item(ItemStack) or item(Function)".

`displayIf(Predicate<ViewContext>)` gates visibility. When the predicate returns false, the slot is cleared and receives no clicks; when it returns true, the component paints and behaves normally. Visibility is re-evaluated on every paint, so a `displayIf` driven by [state](Inventory_StateExplained) makes a component appear and disappear as that state changes. This is the idiom behind navigation arrows that hide at the ends of a list:

```java
render.slot(27, new ItemStack(Material.ARROW))
        .displayIf(numbers::canBack)
        .updateOnStateChange(numbers)
        .onClick(numbers::back);
```

`updateOnStateChange(StateToken... tokens)` subscribes the component to one or more state tokens so it repaints when any of them changes. It is the explicit link between a value and the slots that depend on it, and it is covered fully in [State Explained](Inventory_StateExplained#making-components-react). Passing a token that did not come from a `View` state factory throws an `IllegalArgumentException`, because only framework tokens are watchable.

For clicks, `onClick(Consumer<SlotClickContext>)` registers a handler that runs for any click type, and `onClick(ClickType, Consumer<SlotClickContext>)` registers a handler for one specific click type that takes precedence over the general one. A left-click that buys and a right-click that previews is two typed handlers on the same component:

```java
render.slot(22)
        .item(ctx -> offerItem(ctx))
        .onClick(ClickType.LEFT, ctx -> buy(ctx))
        .onClick(ClickType.RIGHT, ctx -> preview(ctx));
```

## Navigating between views

Two builder methods turn a click into navigation, and both defer their action to the end of the tick so they never disturb the click currently being processed.

`closeOnClick()` closes the view after the click, with `CloseReason.API`. `openOnClick(Class<? extends View>)` and `openOnClick(Class, ViewArguments)` open another view, carrying [arguments](Inventory_ViewsExplained#passing-arguments) when you pass them. A shop that opens a confirmation screen for the clicked item is one line per offer:

```java
render.slot(2, new ItemStack(Material.DIAMOND))
        .openOnClick(ConfirmView.class, ViewArguments.of("item", Material.DIAMOND.name()));
```

These are the declarative form of calling `ctx.openView(...)` or `ctx.close()` inside an `onClick` handler; use whichever reads better. The declarative form keeps a navigation-only button down to a single chain with no lambda.

## The click context

A click handler receives a `SlotClickContext`, which is a full [ViewContext](Inventory_ViewsExplained#the-contexts-in-detail) (so it has `player()`, `close()`, `openView(...)`, [state](Inventory_StateExplained) access, and the rest) plus the click specifics:

- `slot()` is the raw slot that was clicked.
- `clickType()` is the Bukkit `ClickType`.
- `item()` is the item currently in the clicked slot, possibly null.
- `isPlayerInventory()` is true when the click landed in the player's own inventory rather than the view's container.
- `setCancelled(boolean)` and `isCancelled()` read and write the cancellation decision, and `rawEvent()` exposes the underlying `InventoryClickEvent` if you need something the context does not surface.

## How clicks are routed

When a player clicks while a view is open, the engine decides where the click goes before any of your code runs. For a click in the view's own container, it finds the component at that slot, if any, and dispatches in a fixed order: the component's matching click handler first, then the view-level `onClick` fallback, then any deferred actions like `closeOnClick`. A click on an empty slot has no component, so only the view-level `onClick` sees it.

Clicks in the player's own inventory are different. They are always cancelled and they never reach a component; they are delivered only to the view-level `onClick`, with `isPlayerInventory()` true. This is deliberate: while a view is open, the player's inventory is part of the same screen, and letting shift-clicks or hotbar swaps move items between the two is the classic source of dupes. If you genuinely want a bottom-inventory interaction, handle it in `onClick` and opt out of cancellation explicitly.

One subtlety: a double-click never falls through to an untyped `onClick` handler or to the view-level `onClick`, unless you registered a handler for `ClickType.DOUBLE_CLICK` specifically. Minecraft synthesizes a double-click as a second event that collects matching items to the cursor, and without this rule a single user double-click would run your action twice. If you want to react to double-clicks, register the typed handler and you opt in deliberately.

## Cancellation: the three-layer model

Whether a click is cancelled is decided in three layers, each able to override the one before.

The base layer is the view config: `cancelOnClick`, true by default, so every click starts cancelled. A component can override that for its own slots with `cancelOnClick(boolean)`, for example a component representing an item the player is meant to pick up out of the GUI. Finally, your handler can flip the decision at runtime with `ctx.setCancelled(boolean)`, which has the last word among these layers.

Above all three sits a safety floor the engine enforces regardless of what your handler decides. A shift-click that moves an item out of the bottom inventory, a collect-to-cursor double-click, and a hotbar swap that targets the top container are force-cancelled even if you called `setCancelled(false)`, because each is an item-movement action that would let the player exfiltrate or inject items through the open GUI. You can allow ordinary clicks through; you cannot accidentally open a dupe.

## Placeholders and repaint behavior

When a component paints, the engine works on a clone of your item, never your original, and if [placeholders](Inventory_PlaceholdersAndTitlesExplained) are enabled for the view it resolves them in the display name and lore at that moment. Because it clones, the `ItemStack` you handed `item(...)` is never mutated, so reusing one stack across slots or opens is safe.

Two component-level rules are worth internalizing. First, two components may not target the same slot; the second declaration throws a `ViewConfigurationException` reading "slot ... is already bound to another component", so overlaps are a fail-fast error rather than a silent last-writer-wins. Second, a hidden component (its `displayIf` returned false) clears its slot, but a component whose item function or visibility predicate throws keeps the slot's previous content instead, and the failure is logged. A bug in your rendering code freezes a slot rather than blanking the GUI, which is usually the less alarming failure for a player to see.
