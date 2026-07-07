# Type Conversion

```java
@Converter(autoApply = true)
public class MoneyConverter implements AttributeConverter<Money, Long> {

    @Override
    public Long convertToDatabaseColumn(Money attribute) {
        return attribute == null ? null : attribute.getAmountInCents();
    }

    @Override
    public Money convertToEntityAttribute(Long dbData) {
        return dbData == null ? null : Money.ofCents(dbData);
    }
}
```

Write a class implementing `AttributeConverter<X, Y>`, annotate it with `@Converter(autoApply = true)`, and every field
of type `Money` in every entity will be stored as a `Long` and read back as `Money`, automatically, without touching a
single entity annotation.

## Why?

JDBC's `ResultSet` and `PreparedStatement` speak a limited set of Java types natively: `String`, `int`, `long`,
`double`, `boolean`, `Date`, `Timestamp`, `BigDecimal`, and a few others. Modern Java APIs are not so limited. You have
`UUID` (stored as a `VARCHAR(36)` string), `Instant` (stored as a `Timestamp`), `LocalDate` (stored as a JDBC `Date`),
`Duration` (stored as nanoseconds via `Duration.toNanos()`), and any number of domain value types your plugin defines.

Without converters, you would need to translate between your domain type and the JDBC type at every point in your code:
when building queries, when reading results, when binding parameters. With converters, you declare the translation once,
and the framework applies it everywhere, transparently.

## Built-In Converters

The framework ships with converters for common Java types that JDBC doesn't handle natively. These are registered
automatically, you don't need to declare them.

| Java Type        | JDBC Type Written    | Notes                                                                                             |
|------------------|----------------------|---------------------------------------------------------------------------------------------------|
| `UUID`           | `String`             | `UUID.toString()` / `UUID.fromString()`.                                                          |
| `Instant`        | `java.sql.Timestamp` | `Timestamp.from(instant)`. Reads back from `Timestamp`, `Date`, `Long`, or ISO-8601 `String`.     |
| `LocalDate`      | `java.sql.Date`      | `Date.valueOf(date)`. Reads back from `java.sql.Date`, `Timestamp`, `Date`, or ISO-8601 `String`. |
| `LocalDateTime`  | `java.sql.Timestamp` | `Timestamp.valueOf(dateTime)`. Reads back from `Timestamp`, `Date`, or ISO-8601 `String`.         |
| `LocalTime`      | `java.sql.Time`      | `Time.valueOf(time)`. Reads back from `Time`, `Timestamp`, `Date`, or ISO-8601 `String`.          |
| `OffsetDateTime` | `String`             | ISO-8601 format via `toString()`.                                                                 |
| `OffsetTime`     | `String`             | ISO-8601 format via `toString()`.                                                                 |
| `ZonedDateTime`  | `String`             | ISO-8601 format via `toString()`.                                                                 |
| `Duration`       | `Long`               | Nanoseconds via `Duration.toNanos()`. Reads back via `Duration.ofNanos(...)` from a `Number`, or from an ISO-8601/numeric `String`. |
| `BigDecimal`     | `BigDecimal`         | Direct pass-through; converter normalizes null handling and type coercion.                        |
| `BigInteger`     | `BigDecimal`         | Converted via `new BigDecimal(bigInteger)`.                                                       |
| `Date`           | `java.sql.Timestamp` | `new Timestamp(date.getTime())`.                                                                  |
| `Calendar`       | `java.sql.Timestamp` | `Timestamp.from(calendar.toInstant())`.                                                           |

These converters are registered in `BuiltInConverters` and added to the `TypeConverterRegistry` before your custom
converters. Your custom converters for the same types will take priority.

## Converter Resolution Priority

When the framework needs to convert a value for a field, it follows this priority chain:

1. **Explicit `@Convert` on the field** - always wins, regardless of what is registered.

    ```java
    @Column("custom_status")
    @Convert(converter = LegacyStatusConverter.class)
    private PlayerStatus status;
    ```

2. **Registry lookup by Java type** - finds the converter registered for the field's Java type. This includes both
   built-in converters and your custom `@Converter(autoApply = true)` classes.

3. **No converter** - the raw JDBC type is used directly via `ResultSet.getObject()` / `PreparedStatement.setObject()`.

## Writing a Custom Converter

Implement `AttributeConverter<X, Y>` where `X` is your Java type and `Y` is the JDBC-compatible database type:

```java
@Converter(autoApply = true)
public class GameLocationConverter implements AttributeConverter<GameLocation, String> {

    @Override
    public String convertToDatabaseColumn(GameLocation attribute) {
        if (attribute == null) return null;
        return attribute.getWorld() + "," + attribute.getX() + "," +
               attribute.getY() + "," + attribute.getZ();
    }

    @Override
    public GameLocation convertToEntityAttribute(String dbData) {
        if (dbData == null) return null;
        String[] parts = dbData.split(",");
        return new GameLocation(parts[0],
            Double.parseDouble(parts[1]),
            Double.parseDouble(parts[2]),
            Double.parseDouble(parts[3]));
    }
}
```

`convertToDatabaseColumn()` is called when binding a parameter for INSERT or UPDATE. `convertToEntityAttribute()` is
called when reading a value from `ResultSet`. Both should handle `null` gracefully.

## @Converter Auto-Discovery

Any class in your plugin's base package that implements `AttributeConverter` and is annotated with
`@Converter(autoApply = true)` is automatically discovered and registered. No manual registration code needed.

The framework resolves the source Java type `X` from the generic signature of `AttributeConverter<X, Y>`. This means
your converter class must declare concrete type arguments, a raw `implements AttributeConverter` without type arguments
will not be discovered correctly.

```java
// Correct, X and Y are concrete types
public class MoneyConverter implements AttributeConverter<Money, Long> { ... }

// Wrong, cannot resolve X from raw interface
public class BadConverter implements AttributeConverter { ... }
```

Auto-discovery happens during the `MODULES` phase, when `TypeConverterRegistry` is initialized. Your converters are
registered before any repository proxy is created, so they are in effect for all operations.

## @Convert, Per-Field Override

When you need a specific converter for a specific field, either because you want a non-default converter for a type
that already has a registered one, or because the field type is too generic for a useful auto-applied converter, use
`@Convert`:

```java
@Column("raw_data")
@Convert(converter = JsonBytesConverter.class)
private byte[] rawData;
```

`@Convert` on a field takes priority over anything in the registry. The specified converter class is instantiated by the
framework.

## When to Use @Converter(autoApply = true) vs. @Convert

Use `@Converter(autoApply = true)` when you have a value type that should always be stored the same way, everywhere in
your plugin. `UUID`, `Instant`, `Money`, `GameLocation`, any type that has one obvious database representation is a
good candidate for auto-apply.

Use `@Convert` when:

- You need different storage strategies for the same Java type on different fields.
- The type is too generic (like `String` or `List<String>`) to auto-apply safely.
- You want to override the auto-applied converter for one specific field.

## TypeConverterRegistry

`TypeConverterRegistry` is the central store for all registered converters. It maps Java source types to their converter
instances. The lookup is straightforward: given a Java type, find the registered `AttributeConverter` for that type.

When multiple converters could apply to the same type (built-in + auto-discovered), the last one registered wins. Your
`@Converter(autoApply = true)` classes are registered after built-ins, so they naturally override them. If you need to
override a built-in converter for `UUID`, just write a converter for `UUID` and annotate it with
`@Converter(autoApply = true)`.
