# Query Methods

```java
@Query("SELECT * FROM players WHERE name = :name")
Optional<Player> findByName(@Param("name") String name);
```

Annotate a repository interface method with `@Query` to execute raw SQL. Name your parameters with `:paramName` syntax
and bind them with `@Param`. The framework handles parameter substitution, statement execution, and result mapping.

## Why?

The [fluent query builder](DataJDBC_QueryBuilderExplained) handles most common queries well, filtering, ordering, pagination,
and relationship loading all work without writing a line of SQL. But some queries don't fit the builder: complex JOINs,
subqueries, database-specific functions, or anything with nuanced SQL that's hard to express as a method chain.

`@Query` gives you full SQL control without giving up automatic result mapping. You write the SQL you want, name your
parameters, and the framework does the rest. There is no magic: the SQL you write is exactly the SQL that executes. No
derived query names, no hidden query generation, no surprises.

## Named Parameters

Parameters are declared in the SQL using `:paramName` syntax:

```java
@Query("SELECT * FROM players WHERE level >= :minLevel AND guild_id = :guildId")
List<Player> findByLevelAndGuild(
    @Param("minLevel") int minLevel,
    @Param("guildId") UUID guildId
);
```

The framework parses the SQL lazily on the first invocation of each query method (not at class load time), replaces each
`:paramName` with a positional JDBC `?`, records the parameter name order, and caches the parsed template per method. On
each invocation, method arguments are bound by name. If a `@Param` binding is missing or names don't match, the failure
surfaces at runtime on the first call, not at startup: `toPositionalParams` throws `IllegalStateException` with a
message like `@Query method ... is missing @Param binding for ':paramName'`.

Named parameters make your SQL readable and robust: renaming a method parameter does not silently break the binding as
long as the `@Param` annotation is updated to match.

## Return Types

The return type of a `@Query` method determines how the framework executes the query and maps the result.

| Return Type   | Behavior                                                                                                       |
|---------------|----------------------------------------------------------------------------------------------------------------|
| `List<T>`     | SELECT returning zero or more rows.                                                                            |
| `Optional<T>` | SELECT returning zero or one row. Returns `Optional.empty()` if no row matches.                                |
| `Page<T>`     | Paginated SELECT. Requires exactly one `Pageable` parameter.                                                   |
| `long`        | Scalar query, for `COUNT(*)`, `SUM()`, or similar aggregate. Reads first column of first row.                  |
| `int`         | Update count, for `INSERT`, `UPDATE`, `DELETE`, or `CALL`. Returns `PreparedStatement.executeUpdate()` result. |

For `long` and `int` return types, whether the query runs as a scalar SELECT or as an update is decided by the SQL
itself, not by the Java return type. The framework checks whether the trimmed SQL starts with `SELECT` or `WITH`
(case-insensitive). If so it runs a scalar query and reads the first column of the first row, otherwise it runs an update
and returns the affected-row count. The declared return type (`int`, `long`, `Integer`, `Long`, `boolean`, and so on)
only governs how that resulting value is converted afterward. So a `SELECT COUNT(*)` declared as `int` still runs as a
scalar query, and a DML statement declared as `long` still runs as an update. This lets you write both SELECT-count and
DML queries through the same annotation:

```java
@Query("SELECT COUNT(*) FROM players WHERE active = :active")
long countActive(@Param("active") boolean active);

@Query("UPDATE players SET active = false WHERE last_seen < :cutoff")
int deactivateInactive(@Param("cutoff") Instant cutoff);
```

## Pagination in @Query

To paginate a `@Query` result, return `Page<T>` and declare exactly one `Pageable` parameter:

```java
@Query("SELECT * FROM players WHERE guild_id = :guildId")
Page<Player> findByGuild(@Param("guildId") UUID guildId, Pageable pageable);
```

Rules:

- Return type must be `Page<T>`.
- Method must have exactly one `Pageable` parameter. Other parameters are allowed.
- Do **not** include `LIMIT`, `OFFSET`, or `ORDER BY` in your SQL, pagination is derived entirely from `Pageable`.
- If the SQL has no top-level `ORDER BY`, the `Pageable`'s sort is appended automatically.
- If the SQL already has an `ORDER BY`, the `Pageable`'s sort is ignored.

The framework executes two queries: the data query with LIMIT/OFFSET applied, and a
`SELECT COUNT(*) FROM (your_sql) AS __spigot_boot_count__` for the total (any top-level `ORDER BY` is stripped from
`your_sql` before it is wrapped). Both use the same parameter bindings.

```java
Page<Player> page = playerRepo.findByGuild(
    guildId,
    Pageable.of(0, 20, Sort.desc("level"))
);
```

Only one of these rules is checked at startup, when the repository is validated: a `Page`-returning `@Query` method must
declare exactly one `Pageable` parameter. The rest are enforced (or applied) at runtime on first invocation. Returning
`Page` from a non-SELECT statement throws `IllegalStateException` from `execute`, a SQL string that already declares a
top-level `LIMIT`/`OFFSET` throws `IllegalStateException` ("... already declares LIMIT/OFFSET ...") from the paged
execution path, and the `ORDER BY` handling (append the `Pageable` sort or leave an existing one in place) is performed
at execution time rather than validated at startup.

## Relationship Hydration on @Query

Use `@Include` on a `@Query` method to load relationships onto the returned entities. The mechanism is identical to the
query builder's `include()`: batched secondary queries with `IN` clauses.

```java
@Query("SELECT * FROM players WHERE level > :minLevel")
@Include(value = "quests", where = "completed = false", orderBy = "name ASC")
@Include(value = "guild")
List<Player> findHighLevel(@Param("minLevel") int minLevel);
```

`@Include` is repeatable, use as many as you need, one per relationship.

The `value` attribute names the Java field on the entity. The `where` and `orderBy` attributes are raw SQL fragments
appended to the secondary query:

```sql
-- Main query
SELECT * FROM players WHERE level > ?

-- Secondary query for quests
SELECT * FROM quests WHERE player_id IN (?, ?, ...) AND completed = false ORDER BY name ASC

-- Secondary query for guild
SELECT * FROM guilds WHERE id IN (?, ?, ...)
```

**Warning:** `where` and `orderBy` in `@Include` are raw SQL fragments, not parameterized. Do not put user-supplied
input in these attributes.

### @Include with Pagination

`@Include` works with paged `@Query` methods exactly as it does with unpaged ones:

```java
@Query("SELECT * FROM players WHERE guild_id = :guildId")
@Include(value = "quests")
Page<Player> findByGuildWithQuests(@Param("guildId") UUID guildId, Pageable pageable);
```

The count query for pagination does not include the `@Include` relationships, it just counts matching players. The
relationship loading fires on the page of results after pagination is applied.

## Query Caching

The framework parses each `@Query` SQL string lazily, on the first invocation of the method, not at repository
registration time. Repository registration during the `MODULES` startup phase only validates method signatures and
registers the proxy bean, it never reads the SQL. The first call parses the query (with `:paramName` placeholders
replaced by positional `?` and the parameter name order recorded) and caches the result per method, so every subsequent
invocation reuses the cached, pre-parsed query with no further SQL parsing overhead.

## The Query Builder Alternative

For queries that the builder can express, `default` interface methods are often a cleaner choice than `@Query`:

```java
// @Query approach
@Query("SELECT * FROM players WHERE level >= :minLevel")
List<Player> findByMinLevel(@Param("minLevel") int minLevel);

// default method approach, equivalent and more composable
default List<Player> findByMinLevel(int minLevel) {
    return select().where("level").gte(minLevel).fetchAll();
}
```

The `default` method approach is easier to refactor (it's just Java), fully type-safe, and composable with other builder
calls. Use `@Query` when you need SQL features the builder does not expose: multi-table JOINs, subqueries, aggregate
functions, window functions, database-specific syntax, or anything that would be awkward to express as a method chain.

Both approaches coexist freely in the same repository interface, use whichever is appropriate for each query.
