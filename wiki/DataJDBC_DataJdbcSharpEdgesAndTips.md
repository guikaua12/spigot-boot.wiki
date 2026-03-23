# Data JDBC Sharp Edges and Tips

This page collects practical caveats, common mistakes, and gotchas that don't fit neatly into feature pages but will
save you debugging time when you encounter them.

## No Derived Query Methods

There are no derived query methods. `findByNameAndLevelGreaterThan` does not exist and will not be auto-generated. Every
query must be explicit, either via `@Query` with raw SQL, or via the fluent `select()` query builder in a `default`
method.

Repository validation at startup enforces this: any non-`default` method on a repository interface that is not inherited
from `JdbcRepository`/`Repository` and is not annotated with `@Query` will cause startup to fail with a validation
error.

This is a feature, not a limitation. Your queries are always visible, auditable, and exactly what they look like.

## No @ManyToMany

There is no `@ManyToMany` annotation. Create a physical intermediary entity with its own table and repository.
See [Relationships Explained](DataJDBC_RelationshipsExplained#no-manytomany) for the recommended pattern with `@EmbeddedId`.

## No Cascading

Nothing cascades. Saving a parent entity never saves child entities. Deleting a parent entity never deletes child
entities. Every entity must be saved and deleted explicitly through its own repository.

If you need cascade delete behavior, configure it at the database level using `ON DELETE CASCADE` in your DDL. This is
more explicit and more efficient than ORM-level cascade handling, and it avoids the footgun of accidentally deleting
thousands of child records because you called `delete()` on a parent.

## No Lazy Loading

Relationship fields are never loaded transparently on field access. If you call `player.getQuests()` and you didn't
include `quests` in your query, you get whatever the field was initialized to (typically an empty `ArrayList`). The
framework will never fire a query on field access.

The implication: every place in your code where you need relationship data, you must explicitly include it in the query.
This is intentional, it makes query patterns obvious at the call site.

## No Async Repositories

Repositories are synchronous. There is no `CompletableFuture<Player>`, no async variant, no reactive layer. Async
belongs in your service/command layer using Bukkit schedulers (`BukkitScheduler.runTaskAsynchronously()`). Run your
repository calls on an async Bukkit thread, then switch back to the main thread to do work with the results.

## FK Column Update Behavior

Join columns for `@ManyToOne` relationships are **excluded from UPDATE statements** unless you have an explicit
`@Column` field mapped to that column.

This prevents a silent data corruption bug: if you load a `Player` without loading their `guild` (so `player.guild` is
`null`), then update an unrelated field and call `save()`, the framework would silently set `guild_id = NULL` if FK
columns were always included in updates.

If you need to update a FK column directly, for example, reassigning a player's guild without loading the `Guild`
entity, add an explicit `@Column` field for the FK:

```java
@Column("guild_id")
private UUID guildId;

@ManyToOne
@JoinColumn(columnName = "guild_id", referencedColumnName = "id")
private Guild guild;
```

Now `player.setGuildId(newGuildId)` followed by `save()` correctly updates the `guild_id` column.

## Implicit FK Columns in INSERT

The flip side of the above: for `@ManyToOne` relationships, if the relationship field is non-null at INSERT time, the FK
column value **is** extracted from the related entity's ID and bound automatically, even without an explicit `@Column`
mapping. This means you can set `player.setGuild(guild)` and call `insert()` and the `guild_id` will be populated
correctly.

## SQLite INSERT OR REPLACE Caveats

SQLite's upsert is `INSERT OR REPLACE`, which is a `DELETE` followed by an `INSERT`. This has several consequences:

- **Auto-increment IDs change.** If you use `IDENTITY` (auto-increment integer) IDs with SQLite, the "updated" row gets
  a new ID on every upsert. Any foreign key references from other tables to the old ID will break.
- **FK cascade triggers.** If other tables reference this row with `ON DELETE CASCADE`, the cascade fires on every
  upsert.
- **Unspecified columns reset.** Columns not included in the `INSERT OR REPLACE` statement reset to their default
  values (usually `NULL`), not their previous values.

For `IDENTITY` strategy entities on SQLite: use `update()` explicitly when you know the row exists, rather than relying
on `save()` to detect the existing state. For `UUID` strategy entities, `INSERT OR REPLACE` is generally safe because
the UUID is part of the unique constraint and the row data is fully specified.

## SQLite Single-Connection Pool

The SQLite dialect uses a pool size of 1. All queries are serialized through a single connection. This prevents
`SQLITE_BUSY` errors from concurrent writes but means you cannot achieve parallel database throughput with SQLite. If
your plugin requires concurrent high-throughput database access, switch to MySQL.

## No-Arg Constructor Required

Entity classes must have a no-arg constructor. The framework instantiates entities via reflection using
`Class.newInstance()`. Lombok's `@Data` annotation generates a no-arg constructor by default unless you have added a
constructor with parameters. If you add any constructor, add `@NoArgsConstructor` explicitly:

```java
@Table("players")
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Player { ... }
```

Composite key classes (`@EmbeddedId`) also require no-arg constructors for the same reason.

## @Transactional Is Concrete-Class-Only

`@Transactional` does not work on:

- Repository interface methods (e.g., `PlayerRepository.findByName()`).
- `default` methods on repository interfaces.
- Methods on abstract classes.

It only works on concrete methods of concrete `@Component` classes or `@Bean` products.

Additionally, `@Transactional` is applied through method interception on the proxy. If a `@Transactional` method calls
another `@Transactional` method on the **same class**, the second call bypasses the proxy and the transaction does not
start. Route the call through an injected dependency or use `transactionManager.execute()` directly if you need nested
transactional calls within the same class.

## PersistenceConfig Must Be Exactly One

The framework scans for exactly one `PersistenceConfig` implementation in your plugin's base package. Zero
implementations causes a startup error. Multiple implementations also cause a startup error. If you have multiple
database configurations (e.g., a main database and an audit database), they cannot both implement `PersistenceConfig` ,
the current design supports one JDBC data source per plugin context.

## JdbcSchemaOptions Must Use context.registerBean()

`JdbcSchemaOptions` cannot be declared as a regular `@Bean` in a `@Configuration` class. It must be registered via
`context.registerBean()` during the `MODULES` lifecycle phase, before `DataJdbcModule` runs its startup sequence:

```java
// Correct
context.registerBean(new JdbcSchemaOptions(false, false));

// Wrong, @Bean is processed after DataJdbcModule.onInitialize()
@Bean
public JdbcSchemaOptions jdbcSchemaOptions() {
    return new JdbcSchemaOptions(false, false);
}
```

If you declare it as `@Bean`, the module may run before the bean is available and auto-DDL will run with the default
settings regardless.

## Repository Interface Method Rules

Every method on a repository interface must be one of:

- Inherited from `JdbcRepository` or `Repository`.
- Annotated with `@Query`.
- A `default` method with a body.

Any other method causes startup validation to fail. This is enforced to prevent a class of bugs where a developer
accidentally declares a method expecting magic query generation and gets a `UnsupportedOperationException` at runtime
instead.

## Paged @Query Method Rules

For a `@Query` method to support pagination:

- Return type must be `Page<T>`.
- Method must declare exactly one `Pageable` parameter.
- The SQL must NOT contain `LIMIT` or `OFFSET`, these are added by the framework.
- The SQL should NOT contain `ORDER BY` at the top level if you want the `Pageable`'s sort to be applied; if the SQL
  already has `ORDER BY`, the `Pageable`'s sort is ignored.

Violating these rules is caught at startup, not at runtime.

## @Include where and orderBy Are Raw SQL

The `where` and `orderBy` attributes of `@Include` are raw SQL fragments appended directly to the secondary relationship
query:

```sql
SELECT * FROM quests WHERE player_id IN (?, ?, ...) AND <your where> ORDER BY <your orderBy>
```

They are not parameterized. Never put user-supplied values in these attributes. For dynamic relationship filtering, use
the query builder's `include()` method with a lambda instead.

## Transaction Nesting and rollbackOnly

In nested transactions, an exception in an inner `execute()` call marks the transaction as `rollbackOnly`. Even if the
outer code catches the exception and continues without rethrowing, the outermost `execute()` will roll back when it
completes, not commit. This is the correct behavior for data integrity, but it can be surprising if you expect catching
an exception from a nested `execute()` to allow the outer transaction to succeed.

Design your transactional units so that exceptions you intend to recover from do not escape the `execute()` lambda
boundary.

## Column Names, Not Field Names, in Where Clauses

The query builder's `.where("name")` argument is a **database column name**, not a Java field name. If your column is
named `player_name` in the database (via `@Column("player_name")`), the correct call is `.where("player_name")`, not
`.where("name")`.

This distinction matters when your field and column names differ. Always check your `@Column` annotations when debugging
unexpected query results.

## Module Class Must Not Have Component Stereotypes

`DataJdbcModule` (and any custom Spigot Boot module classes) must not be annotated with `@Component` or any stereotype
annotation. Modules are discovered and instantiated through the module system, not the component scanner. Annotating a
module class with `@Component` causes it to be instantiated twice, once by the module system and once by the component
scanner, which produces a duplicate bean registration error at startup.
