# Inventory Layouts Explained

```java
@Override
protected void onInit(ViewConfigBuilder config) {
    config.title("&bBrowse")
            .layout("         ",
                    " OOOOOOO ",
                    " OOOOOOO ",
                    " OOOOOOO ",
                    "         ",
                    "<   I   >");
}
```

The word "layout" means two different things in this API, and conflating them is the single most common source of confusion. One is the ASCII grid above, declared in `onInit`, which names groups of container slots so you can place components and pagination areas by position instead of by counting. The other is the `Layout` type you hand to a [pagination](Inventory_PaginationExplained), which describes the order in which page items fill a set of slots. This page keeps them straight.

## Why two kinds of layout?

They answer different questions. The config layout answers "where on the screen does this thing go?" by mapping a character to a set of slots. The `Layout` type answers "in what order do the items of this page flow through their slots?" by listing slots in fill order. You can build a paginated view using only one of them, both of them, or neither, and they are designed to compose. The trouble is that both are commonly written as nine-wide character grids, so they look alike on the page while doing unrelated jobs.

## The config layout: naming slots

`ViewConfigBuilder.layout(String... rows)` declares the view's container as a grid of characters, one string per row, each string exactly nine characters wide. A space means "leave this slot empty". Every other character names that slot, and all slots sharing a character form a named group, collected in row-major order (left to right, top to bottom). The grid's height sets the view's row count, so you use `layout(...)` instead of `rows(...)`, not in addition (if you set both, they must agree).

The characters are yours to choose. There are no reserved or magic characters: `<`, `>`, `O`, and `I` in the example above are meaningful only because of how the view's `onFirstRender` uses them. In particular, `<` and `>` carry no built-in meaning; navigation arrows are just ordinary components you place wherever you like.

You consume a config layout in two places. In `onFirstRender`, `layoutSlot(char)` selects every slot of that character as a [component target](Inventory_ComponentsExplained#selecting-a-slot):

```java
render.layoutSlot('<', new ItemStack(Material.ARROW))
        .displayIf(pages::canBack)
        .updateOnStateChange(pages)
        .onClick(pages::back);

render.layoutSlot('I')
        .item(ctx -> indicatorItem(ctx))
        .updateOnStateChange(pages);
```

And in a pagination declaration, `layoutChar(char)` points the page area at a character's slots, which is how the `'O'` block in the example becomes the place pages render. Because the default character is `'O'`, a pagination that never calls `layoutChar` fills the `'O'` slots automatically, which is why the samples lay their page area out as a field of `O`s.

A config layout is validated when the view registers. A row that is not exactly nine characters wide, or a null row, throws a `ViewConfigurationException` at boot naming the offending row, so a misaligned grid fails fast rather than painting crookedly. Asking for `layoutSlot('X')` when `X` is not in the layout, or using `layoutSlot` on a view that declared no layout at all, also throws with a message saying which.

## The Layout type: fill order

`Layout` is a separate, self-contained value that lists slots in the order page items should fill them. You never put it in the config; you hand it to a pagination through `.layout(...)` or `.patterns(...)`. It has two factories.

`Layout.ofSlots(int... slots)` lists raw slot indices explicitly, and the i-th index is where the i-th item of a page goes. This gives you complete control over flow direction, including unusual ones like filling right to left or bottom to top:

```java
private final Pagination<Integer> numbers = paginate(source)
        .layout(Layout.ofSlots(
                34, 33, 32, 31, 30, 29, 28,
                25, 24, 23, 22, 21, 20, 19,
                16, 15, 14, 13, 12, 11, 10))
        .itemRenderer((ctx, item, index, value) -> item.item(render(value)))
        .build();
```

Slot indices must be in range 0 to 53 and must not repeat; an out-of-range or duplicated index throws an `IllegalArgumentException` naming it.

`Layout.ofGrid(String... rows)` describes the fill order as a character grid, each row nine wide, spaces ignored. Here the characters do something specific and easy to trip on: items fill in order of the characters' code points, not in visual reading order. So a grid using `A` through `L` fills in alphabetical order, and a grid using digits then letters fills digits first. Within a single repeated character, the slots fill row-major. This lets you draw a non-linear fill path, like a clockwise ring or a serpentine, by choosing the letter sequence:

```java
Layout.ofGrid(
        "  ABCDE  ",
        "  L   F  ",
        "  KJIHG  ")
```

That grid fills `A` first, then `B`, and so on around the ring to `L`, regardless of where each letter physically sits. If you want a plain left-to-right fill, either use `ofSlots` with the slots in order or use a single repeated character.

## Choosing between them

For most paginated views you will use both: a config layout to carve out where the page area and the navigation arrows live, with the pagination targeting a character through the default `layoutChar('O')`. That is the [Sample Async View](Inventory_PaginationExplained#asynchronous-pages) shape, where `'O'` is the page field, `'<'` and `'>'` are arrows, and `'I'` is a loading indicator.

You will reach for an explicit `Layout` on the pagination when you want a specific fill order that a plain block of identical characters cannot express, or when the view has no config layout at all and just uses `rows(...)`. The [Sample Normal View](Inventory_PaginationExplained#the-three-geometries) fills a six-row view through an `ofSlots` order with no config layout; the [Sample Pattern View](Inventory_PaginationExplained#the-three-geometries) cycles three `ofGrid` patterns over a plain four-row view. Both are valid, and both keep the two concepts cleanly separated: `rows(...)` (or a config layout) decides the container, and the `Layout` decides the flow.
