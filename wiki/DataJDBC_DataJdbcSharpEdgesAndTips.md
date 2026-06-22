# Data JDBC Sharp Edges and Tips

This page collects practical caveats, common mistakes, and gotchas that don't fit neatly into feature pages but will
save you debugging time when you encounter them.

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
belongs in your service/command layer. Run repository calls off the main thread using a `CompletableFuture` backed by
an `ExecutorService`, then handle the result back on the appropriate thread.

## FK Column Behavior Is Symmetric Between INSERT and UPDATE

There is no INSERT-vs-UPDATE asymmetry for implicit `@ManyToOne` join columns. Both `insert()` and `update()` call
`resolveImplicitManyToOneJoinColumns(entity)`, so an unmapped join column is treated the same way in both statements:

- If the relationship field is **non-null**, the FK value is extracted from the related entity's referenced column and
  included in both the `INSERT` and the `UPDATE ... SET` clause.
- If the relationship field is **null**, the join column is skipped in both `INSERT` and `UPDATE` (the resolver
  `continue`s past null relations), so it is never written.
- Columns already mapped by an explicit `@Column` are skipped by the implicit resolver (`isMappedColumn`) and handled
  through normal column binding instead.

This symmetry is what protects you from the silent-corruption case: if you load a `Player` without loading their `guild`
(so `player.guild` is `null`), then change an unrelated field and call `save()`, the framework does **not** set
`guild_id = NULL`, because the null relationship is skipped on update just as it is on insert.

An explicit `@Column` field is **not** required to persist an FK change. Setting the relationship object and saving an
existing row updates the join column directly:

```java
@ManyToOne
@JoinColumn(columnName = "guild_id", referencedColumnName = "id")
private Guild guild;
```

Calling `player.setGuild(newGuild)` then `save()` on an existing `Player` updates `guild_id`, and the same is true for a
fresh `insert()`. You only need an explicit `@Column` join field when you want to assign the raw FK value without
holding the related entity at all (for example, `player.setGuildId(newGuildId)` when you never loaded the `Guild`).

## SQLite INSERT OR REPLACE Is Never Used by save()

The SQLite dialect can generate `INSERT OR REPLACE` (which is a `DELETE` followed by an `INSERT`), and that statement
carries several well-known consequences:

- **Auto-increment IDs change.** With `IDENTITY` (auto-increment integer) IDs, the "replaced" row gets a new ID. Any
  foreign key references from other tables to the old ID would break.
- **FK cascade triggers.** If other tables reference this row with `ON DELETE CASCADE`, the cascade fires.
- **Unspecified columns reset.** Columns not included in the `INSERT OR REPLACE` statement reset to their default
  values (usually `NULL`), not their previous values.

The important thing to know is that **`save()` never emits `INSERT OR REPLACE`**. `save(entity)` calls `isNew(entity)`
and routes new entities to `insert()` (a plain `INSERT INTO`) and existing entities to `update()` (a plain
`UPDATE ... SET ... WHERE id = ?`). The `INSERT OR REPLACE` SQL is produced only by `SQLiteDialect.upsertSql`, reachable
solely through `CrudSqlGenerator.upsertSql`, which no repository method ever calls and which the public
`Repository`/`JdbcRepository` API does not expose. So there is no upsert path to avoid: for an existing `IDENTITY`-strategy
row on SQLite, `save()` already issues the same plain `UPDATE` that `update()` would, and calling `update()` explicitly
buys you nothing extra here.

## SQLite Single-Connection Pool

The SQLite dialect uses a pool size of 1. All queries are serialized through a single connection. This prevents
`SQLITE_BUSY` errors from concurrent writes but means you cannot achieve parallel database throughput with SQLite. If
your plugin requires concurrent high-throughput database access, switch to MySQL.

## No-Arg Constructor Required

Entity classes must have a no-arg constructor. The framework instantiates entities via reflection using
`getDeclaredConstructor().newInstance()` (the no-arg constructor obtained from `Class.getDeclaredConstructor()`).
Lombok's `@Data` annotation generates a no-arg constructor by default unless you have added a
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

These rules are enforced at different points, and the `@Query` SQL string is never inspected at startup:

- The "exactly one `Pageable` parameter" rule is the only one checked at startup
  (`JdbcRepositoryRegistry.validatePagedQueryMethodSignature`).
- The "no `LIMIT`/`OFFSET`" rule is enforced at runtime, the first time the method executes, by throwing
  `IllegalStateException` (`QueryMethodHandler.executePagedEntityQuery`, via `hasTopLevelLimitOrOffset`).
- A top-level `ORDER BY` is not an error at all. At execution time the `Pageable`'s sort is silently ignored when the
  SQL already has a top-level `ORDER BY`.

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

## Field Names or Column Names in Where Clauses

The query builder's `.where("name")` argument accepts **either** the Java field/property name **or** the database column
name. `resolveColumnOrProperty` (shared by `where()`, `and()`, `or()`, and `orderBy()`) tries the Java field name first,
then the column name, then falls back to using the string as-is. So if your field `name` is mapped via
`@Column("player_name")`, both `.where("name")` and `.where("player_name")` work, and both resolve to the `player_name`
column.

The field-name-first lookup is what saves you here: you do not have to memorize every `@Column` rename to write a
working query. If a string matches neither a field name nor a column name, it is passed through verbatim, so a typo
surfaces as a SQL error referencing the unknown identifier rather than silently matching the wrong column.