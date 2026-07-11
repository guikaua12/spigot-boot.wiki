# Validation Explained

Bad configuration values are caught at startup or never. An NPE during a player event is a terrible way to discover
that someone left `max-players` blank in `config.yml`. Spigot Boot's standalone validation subsystem lets you define
constraints directly on your config POJOs and enforce them the moment you load the file, before the rest of the
plugin initializes.

## A config POJO with nested validation and a module that enforces it

```java
public class DatabaseConfig {

    @NotNull
    private String host;

    @Range(min = 1, max = 65535)
    private int port;

    @NotNull
    @Valid
    private PoolConfig pool;

    // getters...
}
```

```java
public class PoolConfig {

    @Min(1)
    private int minConnections;

    @Max(100)
    private int maxConnections;

    @OneOf({"strict", "relaxed"})
    private String mode;

    // getters...
}
```

```java
public class DatabaseModule implements Module {

    @Override
    public void onInitialize(Context context) throws Exception {
        DatabaseConfig config = loadConfig();

        Validator validator = new DefaultValidator();
        validator.validateOrThrow(config);

        context.registerBean(config);
    }
}
```

With these annotations, only the null `host` aborts startup. `@NotNull` is fail-fast by default, so `validateOrThrow`
throws a `ValidationException` that names the field and constraint. A `port` of 0 violates `@Range(min = 1, max = 65535)`,
but `@Range` is not fail-fast, so `validateOrThrow` does not throw for it. The port error is only surfaced by the
non-throwing `validate(config)` call through `result.errors()`. To make an invalid port abort startup you would need a
fail-fast constraint (only `@NotNull` exposes a `failFast` attribute, defaulting to `true`) or to inspect
`validate(config)` yourself. The nested `PoolConfig` is validated because `pool` carries `@Valid`.

**Important:** The validator is not auto-applied anywhere in the container. Calling `validateOrThrow` is always
your responsibility.

## validateOrThrow vs. validate

`validateOrThrow(object)` validates the object and throws a `ValidationException` if any fail-fast errors are present.
`@NotNull` is fail-fast by default, so null fields are included in that thrown exception.

`validate(object)` always completes a full pass and returns a `ValidationResult` holding a list of `ValidationError`
objects. Use this when you want to show all errors at once rather than stopping at the first.

```java
ValidationResult result = validator.validate(config);

if (!result.isValid()) {
    for (ValidationError error : result.errors()) {
        logger.warning(error.getPath().asString() + ": " + error.getMessage());
    }
    throw new IllegalStateException("Configuration is invalid");
}
```

Each `ValidationError` carries a `PropertyPath` plus a human-readable message. The path reflects the field name,
or a nested path when `@Valid` recurses into an embedded object.

## Built-in constraint annotations

`@NotNull`:

- Fails if the field value is null.
- Has a `failFast` attribute, which defaults to `true`. Fail-fast errors are the ones that cause `validateOrThrow(...)`
  to throw after validation finishes.

`@Min(value)`:

- The numeric field value must be greater than or equal to `value`.

`@Max(value)`:

- The numeric field value must be less than or equal to `value`.

`@Range(min, max)`:

- Combines `@Min` and `@Max` in one annotation. Equivalent to applying both separately.

`@Pattern(regex)`:

- The string field value must match the given regular expression.

`@OneOf({"a", "b", "c"})`:

- The string field value must be exactly one of the listed strings. Case-sensitive by default.

`@Size(min, max)`:

- For strings: the character length must fall within `[min, max]`.
- For collections: the size must fall within `[min, max]`.

`@Valid`:

- Triggers recursive validation on the annotated field. The field itself is validated as a whole object, running
  all constraints defined on its fields.

## Customizing the suggestion

Every constraint annotation exposes a `suggestion` attribute that fills the `- Suggestion: ...` tail of a formatted
error. Each annotation's default suggestion is declared as the `suggestion()` default on the annotation itself, so
overriding it is just passing your own string. Set it to `""` to drop the suggestion entirely.

Suggestions support the same `{...}` placeholders that `message()` supports on the same annotation, substituted at
validation time:

```java
public class GuiItemConfig {

    @NotEmpty(message = "slots cannot be empty/unset.", suggestion = "Provide at least one slot index")
    private int[] slots;

    @Min(value = 1, suggestion = "Use at least {value} row")
    private int rows;
}
```

A `rows` of 0 then formats as:

```
[guiItem.rows] Value must be at least 1 (was: 0) - Suggestion: Use at least 1 row
```

The built-in defaults (each declared on its annotation's `suggestion()` default):

| Annotation | Default suggestion | Placeholders |
| --- | --- | --- |
| `@Min` | `Use a value >= {value}` | `{value}` |
| `@Max` | `Use a value <= {value}` | `{value}` |
| `@Range` | `Use a value between {min} and {max}` | `{min}`, `{max}` |
| `@OneOf` | `Use one of: {value}` | `{value}` (the allowed values) |
| `@NotEmpty` | `Provide at least one value` | none |
| `@AssertTrue` | `Ensure the assertion evaluates to true` | none |
| `@AssertFalse` | `Ensure the assertion evaluates to false` | none |
| `@NotNull` | none | none |
| `@Pattern` | none | `{value}` (the regex) when set |
| `@Size` | none | `{min}`, `{max}` when set |

## How the invalid value is rendered

`ValidationError.format()` prints the offending value in a `(was: ...)` segment. Arrays are rendered by their
elements — `int[]{}` shows as `[]`, `String[]{"a", "b"}` as `[a, b]`, nested arrays deeply — instead of their JVM
identity (`[I@7f80aba6`). Everything else uses its `toString()`; a `null` value shows as `null`.

## Superclass fields

`DefaultValidator` uses `getDeclaredFields()` walking up the superclass chain, so constraints on fields declared
in a parent class are automatically included. You do not need to do anything special for inheritance hierarchies.

## Recursive validation and cycle detection

When `@Valid` is present on a field, the validator enters that object and runs all constraints on its fields.
Cycles are tracked with an identity-based visited set (object identity, not equality), so a graph with shared
references will not infinite-loop, and each object is validated at most once per call.

```java
public class RootConfig {

    @NotNull
    @Valid
    private SectionConfig section;
}

public class SectionConfig {

    @Size(min = 1, max = 32)
    private String name;

    @Valid
    private NestedConfig nested;
}
```

`validateOrThrow(rootConfig)` validates `rootConfig`, then recurses into `section`, then into `section.nested`,
all in one call.

## Writing custom constraints

`Constraint` and `ConstraintFactory` are the SPI types the validator uses internally:

```java
public interface Constraint<T> {
    boolean isValid(T value);
    String message(T value);
    boolean isFailFast();

    // returns null by default; DefaultValidator overrides it to populate
    // the suggested-fix portion of each ValidationError
    default @Nullable String suggestedFix(@Nullable T value) {
        return null;
    }
}
```

```java
public interface ConstraintFactory<A extends Annotation> {
    Constraint<?> create(A annotation);
    Class<A> getAnnotationType();
}
```

The important caveat is that `DefaultValidator` does not currently expose a public registration API for additional
constraint factories. If you need custom annotations today, you need your own `Validator` implementation or an
adapted copy of `DefaultValidator` that adds your factory to its internal map.

## PropertyPath and ConfigPath

When building custom error messages or constructing field paths manually, use `PropertyPath` and `ConfigPath`
as path builders:

```java
PropertyPath path = PropertyPath.of("database").child("pool").child("maxConnections");
// produces: "database.pool.maxConnections"
```

`ConfigPath` follows the same API but is intended for config-file-style paths where you might want to express the
location relative to a config root rather than a Java field hierarchy. Both produce string paths that you can
attach to a `ValidationError` when constructing results from custom validation code.
