# Config_FolderConfigsExplained

```java
@FolderConfig(folder = "kits/")
@Getter
public class Kit {
    @NodeKey
    private String id;
    private String displayName = "Unnamed Kit";
    private int cooldownSeconds = 60;
    private List<Material> items = new ArrayList<>();
}
```

```java
@Service
public class KitService {
    private final FolderConfigRef<Kit> kits;

    public KitService(FolderConfigRef<Kit> kits) {
        this.kits = kits;
    }

    public Kit kit(String id) {
        return kits.get().find(id);
    }

    public Collection<Kit> all() {
        return kits.get().values();
    }
}
```

A folder config turns a directory of YAML files into a live collection of objects, one object per file. Drop `warrior.yml` and `archer.yml` into `plugins/MyPlugin/kits/` and you get two `Kit` instances, keyed by file name. This is the right tool whenever the set of things is open ended and server owners add to it by creating files: kits, arenas, shops, ranks, quests.

## Why?

A single `@Config` class is perfect for one fixed document. It is the wrong shape for "an arbitrary number of similar things", which in a single file becomes a `Map<String, Something>` that you index by string and that has no per item file to hand to a server owner. Folder configs give each item its own file, its own defaults, and its own reload, while your code sees a clean typed collection.

The collection you get is a snapshot: an immutable view of every item as of the last load. Reads are lock free, because a reload builds a new snapshot and swaps it in atomically rather than mutating the one you are holding. You never see a half reloaded collection, and you can iterate it on any thread without copying.

## How?

### Declare the item class

Annotate the per item class with `@FolderConfig` and point `folder()` at a directory under your data folder. Each file in that folder is bound into one instance using the same binding rules as a normal config (see [Binding and Naming Explained](Config_BindingAndNamingExplained)). The only required element is `folder()`:

```java
@FolderConfig(folder = "arenas/")
@Getter
public class Arena {
    @NodeKey
    private String id;
    private Location spawn;
    private int maxPlayers = 16;
}
```

The item id is the file name without its extension, so `arena_dust2.yml` produces an item with id `arena_dust2`. To receive that id inside the object, either mark a field with `@NodeKey`, as above, or name the field explicitly with `@FolderConfig(idField = "id")`. Files ending in `.yml` or `.yaml` are loaded; anything else is ignored.

The other elements you will use:

- `name()`: the folder config's name, used for injection and lookup. Defaults to the last segment of the folder path, so `folder = "kits/"` is named `kits`.
- `idField()`: the field that receives the item id, when you prefer not to use `@NodeKey`.
- `orderBy()`: the field to order items by. The default, `"filename"`, orders alphabetically by file name.
- `enabledField()`: a boolean field that, when set, filters which items appear in `enabled()`.
- `excludePrefix()`: files whose name starts with this prefix are skipped. The default is `"_"`.
- `resource()`: a folder inside your jar to seed defaults from.
- `naming()`: the naming strategy for fields, `SNAKE_CASE` by default.

### Inject the collection

Inject a `FolderConfigRef<T>` and call `get()` to obtain the current snapshot:

```java
FolderConfigSnapshot<Kit> snapshot = kits.get();
Kit warrior = snapshot.get("warrior");          // throws if absent
Kit maybe = snapshot.find("archer");            // null if absent
Collection<Kit> all = snapshot.values();        // every item, in order
Set<String> ids = snapshot.ids();               // every id
Collection<Kit> live = snapshot.enabled();      // enabled items only
```

`get(id)` throws if the id is unknown, so reach for `find(id)` when an item might not exist. `values()` returns items in the configured order; `enabled()` returns the same items as `values()` unless you set an `enabledField()`, in which case it returns only the items whose boolean field is true.

Call `get()` each time you read, rather than caching the snapshot, so you always see the latest reload. The `FolderConfigRef` itself never changes identity; only the snapshot behind it does.

### Disambiguating with @FolderConfigName

`@FolderConfig` is repeatable, so one item class can back several folders. When more than one folder config shares an item type, an injection of `FolderConfigRef<T>` is ambiguous, and you select which one with `@FolderConfigName`:

```java
public BoosterService(
        @FolderConfigName("admin_boosters") FolderConfigRef<Booster> adminBoosters,
        @FolderConfigName("user_boosters") FolderConfigRef<Booster> userBoosters) {
    ...
}
```

When only one folder config exists for the item type, the name is inferred and `@FolderConfigName` is optional.

### Editing at runtime

A folder config is writable. Call `edit()` on the ref to get an editor that persists changes to disk and updates the snapshot in one step:

```java
FolderConfigEditor<Kit> editor = kits.edit();
EditResult<Kit> result = editor.create("rogue", newKit);
if (result.isFailure()) {
    getLogger().warning(result.getErrorMessage());
}
```

The editor has four operations. `create(id, value)` writes a new file and fails if one already exists. `save(id, value)` writes, creating or overwriting. `update(id, mutator)` hands your function a copy of the current item and saves what you return. `delete(id)` removes the file. Each returns an `EditResult` that tells you whether it succeeded and carries either the resulting value or an error message. Every edit writes the file first, reads it back to produce the stored object, rebuilds the snapshot, and fires a change event, so the in memory collection and the disk are never out of step.

### Reacting to changes

Register a `FolderConfigChangeListener` to be told when an item is added, modified, or removed, whether the change came through the editor or through a reload:

```java
kits.addListener(change -> {
    switch (change.getType()) {
        case ADDED:    onKitAdded(change.getNewItem()); break;
        case MODIFIED: onKitChanged(change.getOldItem(), change.getNewItem()); break;
        case REMOVED:  onKitRemoved(change.getOldItem()); break;
    }
});
```

The change carries the item id, the change type, and the old or new item as appropriate. A reload only fires `MODIFIED` for an item whose content actually changed, because the framework compares a content hash of each file across reloads and suppresses no op events.

## Details

### Defaults are copied only into an empty folder

If you set `resource()` to a folder bundled in your jar, the framework copies those default files into the target folder, but only when the target folder is empty or missing. The moment the folder contains a single file, the copy is skipped entirely, including for new default files you add in a later version of your plugin. Treat bundled defaults as a first run convenience, not an ongoing sync. A path containment guard rejects any bundled file whose name would write outside the target folder.

### Ordering is by string, not by number

The default `"filename"` ordering and the id based ordering both compare strings. That means `item10` sorts before `item2`, the usual lexicographic surprise. If you need numeric ordering, add an integer field and set `orderBy()` to it. When you order by a field, the values must be `Comparable`; a non comparable or unreadable order field leaves the items in file name order without raising an error.

### Items that fail to bind disappear quietly

If a single file fails to bind or fails validation, that item is logged as a warning and left out of the snapshot. The rest of the folder loads normally. This keeps one broken kit file from taking down every kit, but it does mean a missing item is something to look for in the log rather than an exception you will catch. The same is true of the `enabledField`: a missing or non boolean enabled field disables filtering rather than failing, so `enabled()` falls back to returning everything.

### The default exclude prefix hides underscore files

Because `excludePrefix()` defaults to `"_"`, a file named `_template.yml` or `_README.yml` is silently skipped. This is convenient for keeping example and template files alongside real ones, but it surprises anyone who names a real item with a leading underscore. Set `excludePrefix = ""` to load every file.
