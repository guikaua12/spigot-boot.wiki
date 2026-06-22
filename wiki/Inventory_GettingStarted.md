# Inventory GettingStarted

The inventory API turns a custom chest GUI into a discovered, dependency-injected `View` class. You declare what the inventory looks like once, in typed lifecycle handlers, and the engine takes care of opening containers, routing clicks, cancelling item theft, repainting on state changes, and tearing the session down when the player walks away. This page gets you from an empty plugin to a working clickable menu.

## Install

The consumer artifact is `spigot-boot-inventory-api`. Add it alongside the core platform dependency you already have from bootstrapping spigot-boot:

```xml
<dependency>
    <groupId>tech.guilhermekaua.spigot-boot</groupId>
    <artifactId>spigot-boot-inventory-api</artifactId>
    <version>3.2.0</version>
</dependency>
```

That single dependency activates the whole module. It ships a `META-INF/spigot-boot/modules/` marker that core's module discovery picks up, so there is no registration call and no configuration: adding the jar is the activation. If you want a compile-time discovery index, also add the annotation processor that you use for the rest of spigot-boot. The index does not replace the runtime classpath scan; `ViewDiscoveryService` always runs the scan and merely folds the index entries in on top of it when an index is present, so the index supplements discovery rather than turning the scan off:

```xml
<dependency>
    <groupId>tech.guilhermekaua.spigot-boot</groupId>
    <artifactId>spigot-boot-annotation-processor-spigot</artifactId>
    <version>3.2.0</version>
    <scope>provided</scope>
    <optional>true</optional>
</dependency>
```

The platform runtime (`spigot-boot-core-spigot`), the Paper API, and how the framework starts inside `onEnable` are core concerns, covered by [Spigot Integration](SpigotIntegrationExplained). The inventory module needs nothing beyond the standard spigot-boot bootstrap: a `SpigotBootPlugin` wrapping your `JavaPlugin` and a `SpigotBoot.initialize(...)` call. Once that is in place, every `View` under your plugin's main-class package registers automatically.

## Your first view

A view is a class that extends `View` and carries `@RegisterView`. Override `onInit` to configure the container and `onFirstRender` to declare its contents:

```java
@RegisterView
public final class HelloView extends View {

    @Override
    protected void onInit(ViewConfigBuilder config) {
        config.title("&aHello").rows(3);
    }

    @Override
    protected void onFirstRender(RenderContext render) {
        render.slot(13, new ItemStack(Material.DIAMOND))
                .onClick(ctx -> ctx.player().sendMessage("You clicked the diamond!"));
    }
}
```

`onInit` runs once, at boot, when the view is registered. It receives a [ViewConfigBuilder](Inventory_ViewsExplained#configuring-the-container) where you set the title (legacy `&` color codes are translated for you) and the number of rows. `onFirstRender` runs once per open, after the container exists, and is the only place you declare components. `render.slot(13, item)` places a static item in raw slot 13 (the centre of a three-row chest) and returns an [ItemComponentBuilder](Inventory_ComponentsExplained) you chain `onClick` onto. The handler receives a [SlotClickContext](Inventory_ComponentsExplained#the-click-context) carrying the player, the click type, and the clicked item. The click is cancelled by default, so the diamond stays put: no item theft, no special-casing.

## Opening the view

Views are opened through `ViewService`, a `@Service` bean you inject wherever you need it: a command, an event listener, another service. Ask for it by constructor and call `open`:

```java
@Component
public final class MenuOpener {

    private final ViewService views;

    public MenuOpener(ViewService views) {
        this.views = views;
    }

    public void openMenu(Player player) {
        views.open(player, HelloView.class);
    }
}
```

`open` looks the view up by class, builds a fresh session for the player, runs the lifecycle, and shows the container. If the class is not a registered view, it throws [UnknownViewException](Inventory_ViewsExplained#opening-and-navigating) rather than returning a null you might forget to check. Constructor injection and the `@Component` annotation are core dependency-injection features, explained in [Dependency Injection](DependencyInjectionExplained) and [Components](ComponentsExplained).

That is the whole loop: declare a view, inject the service, call `open`. Everything else in this section is about doing more inside that loop.

## Where to go next

The four ideas that make this API worth using each have their own page. Read them roughly in this order:

- [Views Explained](Inventory_ViewsExplained) is the backbone: the full lifecycle (`onOpen`, `onUpdate`, `onClick`, `onClose` in addition to the two you just saw), how discovery and configuration work, opening with [arguments](Inventory_ViewsExplained#passing-arguments), and navigating between views.
- [Components Explained](Inventory_ComponentsExplained) covers everything you can attach to a slot: dynamic items, conditional visibility, per-click-type handlers, and the cancellation model that keeps GUIs safe.
- [State Explained](Inventory_StateExplained) is the reactive core. Instead of polling on a timer, you store per-player or per-view values in state tokens and let components repaint themselves when those values change.
- [Layouts Explained](Inventory_LayoutsExplained) disambiguates the two different "layout" tools the API gives you, which is the single most common source of confusion.
- [Pagination Explained](Inventory_PaginationExplained) builds paged item lists, including asynchronously loaded ones, without writing a single tick loop.
- [Placeholders and Titles](Inventory_PlaceholdersAndTitlesExplained) wires in PlaceholderAPI and live title updates across server versions.
- [Sharp Edges and Tips](Inventory_SharpEdgesAndTips) collects the gotchas worth reading before you ship.
