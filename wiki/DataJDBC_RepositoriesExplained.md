# Repositories

```java
public interface PlayerRepository extends JdbcRepository<Player, UUID> {

    @Query("SELECT * FROM players WHERE name = :name")
    Optional<Player> findByName(@Param("name") String name);

    default Optional<Player> findByNameAndMinLevel(String name, int minLevel) {
        return Optional.ofNullable(select()
            .where("name").eq(name)
            .and("level").gte(minLevel)
            .fetchOne());
    }
}
```

Declare your repository as an interface. Extend `JdbcRepository<T, ID>` with your entity type and primary key type.
Inject it anywhere. The framework handles everything else.

## JdbcRepository

`JdbcRepository<T, ID>` extends `Repository<T, ID>` from the shared `spigot-boot-data` module and adds JDBC-specific
operations.

### From Repository<T, ID>

| Method                 | Return Type | Description                                       |
|------------------------|-------------|---------------------------------------------------|
| `save(T entity)`       | `T`         | Insert or update based on ID state.               |
| `saveAll(Iterable<T>)` | `List<T>`   | Batch save, inserts or updates each entity.       |
| `findById(ID id)`      | `T`         | Find by primary key. Returns `null` if not found. |
| `findAll()`            | `List<T>`   | Fetch all rows in the table.                      |
| `delete(T entity)`     | `void`      | Delete this entity by its ID.                     |
| `delete(Iterable<T>)`  | `void`      | Batch delete.                                     |
| `deleteById(ID id)`    | `void`      | Delete by primary key.                            |
| `deleteAll()`          | `void`      | Delete all rows in the table.                     |
| `count()`              | `long`      | Count all rows.                                   |
| `existsById(ID id)`    | `boolean`   | Check whether a row with this ID exists.          |

### Added by JdbcRepository<T, ID>

| Method                       | Return Type      | Description                               |
|------------------------------|------------------|-------------------------------------------|
| `insert(T entity)`           | `T`              | Force insert, never updates.              |
| `update(T entity)`           | `T`              | Force update, never inserts.              |
| `findAll(Pageable pageable)` | `Page<T>`        | Paginated full scan.                      |
| `select()`                   | `SelectQuery<T>` | Entry point for the fluent query builder. |

## Save Semantics - Insert vs. Update

`save()` determines whether to INSERT or UPDATE using two mechanisms, in this priority order:

**1. Custom logic via `Persistable<ID>`**

If the entity implements `Persistable<ID>`, its `isNew()` method is called. If `isNew()` returns `true`, the entity is
inserted; otherwise it is updated. This takes priority over everything else and is useful when your insert/update logic
cannot be expressed as a null check on the ID.

```java
@Table("players")
public class Player implements Persistable<UUID> {
    @Id(strategy = IdStrategy.UUID)
    @Column("id")
    private UUID id;

    private transient boolean isNew = false;

    @Override
    public boolean isNew() {
        return isNew;
    }
}
```

**2. Default null-check behavior**

If the entity does not implement `Persistable`, `save()` checks the ID field:

- If the ID is `null` (for reference types) or `0` (for primitive `long`/`int` with `IDENTITY` strategy), the entity is
  new, INSERT.
- Otherwise, UPDATE.

This means: if you manually set an ID on a new entity before calling `save()`, the framework thinks it already exists
and will UPDATE. Be intentional about when you set IDs.

## insert() Behavior

`insert()` always inserts, regardless of the ID field. This is useful when you have a business reason to be explicit:

- **UUID strategy:** If the ID field is `null`, a `UUID.randomUUID()` is generated and set on the entity before
  insertion.
- **IDENTITY strategy:** The ID column is omitted from the INSERT statement. After the INSERT, the generated key is read
  via `Statement.RETURN_GENERATED_KEYS` and set on the entity.
- **Implicit FK columns:** For `@ManyToOne` relationships, if the relationship field is non-null at insert time, the FK
  column value is extracted from the related entity's ID and bound in the INSERT, even if you have no explicit
  `@Column` field mapping that FK column. This means you can populate the `guild` field and insert the `Player` without
  separately setting `guildId`.

## update() Behavior

`update()` always updates:

- All non-ID columns annotated with `@Column` are included in the UPDATE SET clause; the ID column is used in the
  WHERE clause.
- Relationship fields ARE updated implicitly when the `@ManyToOne` field is non-null. `update()` runs the same
  `resolveImplicitManyToOneJoinColumns` logic as `insert()`, so a non-null relationship's `@JoinColumn`/FK columns are
  appended to the UPDATE SET clause and persisted, even for FK columns with no explicit `@Column` field mapping.
- An unmapped `@JoinColumn` is left out of the UPDATE only when the relationship field is `null`, or when that column
  is already mapped as an explicit `@Column` (in which case the explicit column carries the value instead).

This is the same null-out protection `insert()` uses: if you load a `Player` without loading their `guild` (so
`player.guild` is `null`), then update some unrelated field via `save()`, `guild_id` is omitted from the UPDATE rather
than written as `NULL`, so you don't silently null out the player's guild membership. But the FK is NOT "never updated":
once the relationship field is set, calling `player.setGuild(other)` and `save()` writes the new `guild_id`. You only
need an explicit `@Column` field to update the FK WITHOUT loading and setting the relationship object (for example via a
`setGuildId` setter).
See [Entity Mapping Explained](DataJDBC_EntityMappingExplained#fk-column-mapping---when-to-add-an-explicit-column) for the
pattern.

## No Derived Query Methods

There is no `findByNameAndLevelGreaterThan` magic. All queries are explicit, either via `@Query` with raw SQL, or via
the fluent `select()` query builder. This is intentional. Derived query method names are a maintenance hazard: they are
hard to read, break silently if you rename a field, and make it impossible to understand what SQL is actually being
executed.

For queries the builder can express, use `default` methods:

```java
default List<Player> findByLevel(int level) {
    return select().where("level").eq(level).fetchAll();
}
```

For queries requiring SQL features the builder doesn't cover, use `@Query`:

```java
@Query("SELECT * FROM players WHERE LOWER(name) LIKE LOWER(:pattern)")
List<Player> findByNameLikeIgnoreCase(@Param("pattern") String pattern);
```

Both approaches make the query explicit and auditable.

## Repository Validation at Startup

The framework validates every repository interface during the `MODULES` phase, before any of them are registered as
beans. If a repository fails contract validation, startup does NOT fail. `JdbcRepositoryRegistry.initialize()` wraps
each repository's initialization in a try/catch, logs the failure at `Level.SEVERE`, and continues with the rest. The
invalid repository is simply skipped (never registered as a bean) and the server starts normally. The error only
surfaces later, when code tries to inject or use the unregistered repository.

Validation rules:

- Every non-`default` method that is not inherited from `JdbcRepository` or `Repository` must be annotated with
  `@Query`.
- Every `@Query` method that returns `Page<T>` must declare exactly one `Pageable` parameter.
- No non-`default` method may be added to the interface without either a `@Query` annotation or being a method inherited
  from `JdbcRepository`/`Repository`.

This means the only ways to add behavior to a repository are:

1. Annotate with `@Query` (raw SQL).
2. Declare as `default` (implement it yourself using `select()`).
3. Inherit it from `JdbcRepository` or `Repository`.

## Repository Discovery and Proxy Registration

At startup, `JdbcRepositoryDiscoveryService` scans your plugin's base package for all interfaces that extend
`JdbcRepository`. It excludes the concrete `JdbcRepositoryImpl` class (the framework's own implementation).

`JdbcRepositoryRegistry` then:

1. Validates each discovered interface.
2. Creates a `JdbcRepositoryImpl<T, ID>` for each, using the resolved entity type and ID type.
3. Creates a proxy via `ComponentProxy.createProxy()` that intercepts all method calls.
4. Registers the proxy as a bean under the repository interface type.

After this, any `@Component` with a injected `PlayerRepository` will receive the proxy. All CRUD and query methods
route through `JdbcRepositoryMethodHandler`, which dispatches:

- `@Query`-annotated methods -> `QueryMethodHandler` (parses SQL, binds parameters, maps results).
- All other methods -> reflective invocation on the underlying `JdbcRepositoryImpl`.

The entity type and ID type are resolved from the generic type arguments of the `JdbcRepository` interface extension.
For example, `PlayerRepository extends JdbcRepository<Player, UUID>` gives the registry `Player` as the entity type and
`UUID` as the ID type.

## Pagination

`findAll(Pageable pageable)` performs a paginated full scan. Use `Pageable.of(pageNumber, pageSize)` to construct the
page request:

```java
Page<Player> page = playerRepo.findAll(Pageable.of(0, 20));
List<Player> players = page.getContent();
long total = page.getTotalElements();
```

For filtered pagination, use the query builder:

```java
Page<Player> page = playerRepo.select()
    .where("level").gte(10)
    .fetchPage(Pageable.of(0, 20, Sort.desc("level")));
```

See [Query Builder Explained](DataJDBC_QueryBuilderExplained#pagination) for details on `fetchPage()`, `Pageable`, and `Sort`.
