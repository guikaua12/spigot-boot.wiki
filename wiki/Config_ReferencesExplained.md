# Config_ReferencesExplained

```yaml
# economy.yml  (name = "economy")
currency: "$"
starting_balance: 100
```

```yaml
# shop.yml
currency_symbol: ${economy:currency}
default_price: ${economy:starting_balance}
```

A reference lets one config value point at another. When `shop.yml` binds, `currency_symbol` is resolved to the value of `currency` in the config named `economy`, and `default_price` to `starting_balance`. Define a value once, point at it from everywhere else, and a change to the source flows to every config that references it.

## Why?

Plugins accumulate values that have to agree across files: a currency symbol, a prefix, a base economy number, a world name. Copying them into every file means every change is a multi file edit and a chance to drift out of sync. References make one config the source of truth and let the others borrow from it, so the value lives in exactly one place.

The harder problem references solve is ordering. If `shop` borrows from `economy`, then `economy` has to be loaded before `shop`, and reloading `economy` has to refresh `shop`. Doing that by hand is fragile. The framework builds a dependency graph from the references it finds and uses it to load configs in the correct order and to reload the right dependents when a source changes.

## How?

### Reference syntax

A reference is a token of the form `${target}`, written as the entire value. There are four shapes:

- `${configName}`: the whole root of another config, by its `name()`.
- `${configName:path.to.value}`: a specific path inside another config.
- `${folderConfigName.itemId}`: the whole root of one item in a folder config.
- `${folderConfigName.itemId:path.to.value}`: a path inside a folder config item.

The name part accepts letters, digits, underscores, and hyphens. The colon separates the config name from a dotted path, and a dot in the name part is what distinguishes a folder config item (`boosters.weekend`) from a plain config. A path can index into a list, so `${items.sword:lore.0}` reaches the first lore line.

```yaml
prefix: ${messages:prefix}
weekend_multiplier: ${boosters.weekend:multiplier}
spawn: ${locations:arena.spawn}
```

There is no special self keyword. A config that references its own values uses its own name, like `${locations:arena.spawn}` from within the config named `locations`.

### A reference is the whole value, not part of it

A reference must be the entire value. It is not string interpolation, so `Welcome to ${main:server_name}!` is treated as a plain literal string, reference and all, not as text with a value spliced in. The resolved value takes the place of the whole field, which is what lets a reference resolve to a list or a whole map section and not just a scalar. There is no escaping syntax, so a literal `${...}` value cannot be produced by escaping; simply avoid writing one where you mean a literal.

### When references resolve

References resolve at bind time, not when the file is read off disk. As the binder walks a config and reaches a value that is a reference, it looks the target up, resolves it (resolving any references inside the target too), and binds the result into your field. This means a referenced value is a snapshot taken at bind time: later edits to the source are reflected on the next reload of the dependent, not live on every read.

### Missing references bind to null

If a reference points at a config or path that does not exist, the framework does not leave the literal `${...}` text in your field. It logs a warning, with a list of available names or ids to help you spot the typo, and binds the field to null. So a broken reference gives you a null value and a log line, never a string full of braces. You can change this behavior with a custom error handler, described under Details.

## Details

### The dependency graph and load order

While loading, the framework scans every config and folder item for references and records an edge for each one: the referencing config depends on the referenced config. From that graph it computes a load order in which every config is bound after the configs it depends on. That is why binding is deferred to a single pass after all configs are registered: the framework needs the whole graph before it can choose the order.

A config that references its own values by path does not create a self dependency, so `${locations:arena.spawn}` inside `locations` is fine. A config that references its own root, `${locations}` inside `locations`, is a genuine cycle and is treated as one.

### Reload propagation

When you reload a single config, the framework does not stop at that config. It reloads the changed config's raw data, recomputes its outgoing references, then rebinds that config and every config that transitively depends on it, in dependency order. Reloading `main` therefore refreshes `shop` and anything that borrows from `shop` in turn. The mechanics of triggering a reload are in [Reloading Explained](Config_ReloadingExplained).

### Cycles are refused

If the references form a cycle, the framework refuses rather than looping. A cycle detected while computing the load order, or while resolving a value, raises a `ConfigException` whose message names the chain, such as `main -> shop -> main`. There are two layers of detection, one over whole configs when ordering and one over individual paths when resolving, and both surface the cycle instead of hanging or producing partial data. Break the cycle by introducing a third config that both sides borrow from, or by inlining one of the values.

### Customizing error handling

The not found and cycle behavior comes from the default error handler. You can replace it by declaring a `ConfigReferenceErrorHandler` bean. The handler has callbacks for a missing reference and for a circular reference; the default logs and returns null for the former and throws for the latter. Provide your own to fail hard on a missing reference, to substitute a fallback value, or to route the warning through your own logging. Because the bean is optional, leaving it out keeps the default behavior.
