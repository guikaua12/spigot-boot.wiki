# Data JDBC

```java
@Table("players")
@Data
@NoArgsConstructor
public class Player {
    @Id(strategy = IdStrategy.UUID)
    @Column("id")
    private UUID id;

    @Column("name")
    private String name;

    @Column("level")
    private int level;
}

public interface PlayerRepository extends JdbcRepository<Player, UUID> {
    @Query("SELECT * FROM players WHERE name = :name")
    Optional<Player> findByName(@Param("name") String name);
}

@Component
public class MyPersistenceConfig implements PersistenceConfig {
    @Override
    public String getAddress() {
        return "jdbc:sqlite:plugins/MyPlugin/data.db";
    }

    @Override
    public String getUsername() { return ""; }

    @Override
    public String getPassword() { return ""; }
}
```

That's a working setup. Add the dependencies, implement `PersistenceConfig`, annotate your entities, declare a
`JdbcRepository` interface, and the framework handles the rest: auto-DDL, proxy registration, and injection.

## Why?

Every Spigot plugin that persists data eventually writes the same JDBC boilerplate: open a connection, prepare a
statement, bind parameters, iterate a `ResultSet`, close everything in a finally block, and try not to forget one of
those steps. The Data JDBC module replaces that boilerplate with a declarative, annotation-driven layer that stays out
of your way.

We did not use Spring Data JDBC, even though it would have been the obvious choice. Spring Data JDBC uses an Aggregate
Root model: when you load an entity, the entire object graph associated with that root is loaded with it. On a game
server where you might load hundreds of players simultaneously, each with their own quests, inventories, and guild
membership, that model becomes a performance disaster immediately. You never want the framework to decide for you what
to load.

We did not use a full ORM like Hibernate either. Hibernate's session model, first-level cache, dirty tracking, and
proxy-based lazy loading introduce complexity that is difficult to reason about in a concurrent, event-driven game
server environment. You don't want ghost state drifting between tick cycles.

Our model is inspired by **Ecto**, the database layer for the Elixir ecosystem. Ecto's philosophy is that relationships
exist in the schema but are **never loaded unless you explicitly ask**. This gives you:

- **Predictability** - you always know exactly what data is loaded and what isn't.
- **Performance** - zero unnecessary queries; only what you ask for is fetched.
- **Simplicity** - no proxy magic, no sessions, no unit-of-work pattern.
- **Control** - load what you need, filter what you fetch, at every call site.

## How?

### Installation

Add both dependencies to your plugin's `pom.xml`:

```xml
<dependency>
    <groupId>tech.guilhermekaua.spigot-boot</groupId>
    <artifactId>spigot-boot-data</artifactId>
    <version>2.0.2</version>
</dependency>
<dependency>
    <groupId>tech.guilhermekaua.spigot-boot</groupId>
    <artifactId>spigot-boot-data-jdbc</artifactId>
    <version>2.0.2</version>
</dependency>
```

The `spigot-boot-data-jdbc` module is auto-discovered via its marker file at
`META-INF/spigot-boot/modules/tech.guilhermekaua.spigotboot.data.jdbc.DataJdbcModule`, no manual module registration
needed.

### Implementing PersistenceConfig

`PersistenceConfig` is the only thing the framework requires you to implement. It provides the JDBC URL, username, and
password:

```java
@Component
public class MyPersistenceConfig implements PersistenceConfig {
    private final MyPluginConfig config;

    public MyPersistenceConfig(MyPluginConfig config) {
        this.config = config;
    }

    @Override
    public String getAddress() {
        return config.getDatabaseUrl(); // e.g. "jdbc:mysql://localhost:3306/mydb"
    }

    @Override
    public String getUsername() {
        return config.getDatabaseUsername();
    }

    @Override
    public String getPassword() {
        return config.getDatabasePassword();
    }
}
```

The framework scans your plugin's base package for exactly one class implementing `PersistenceConfig`. It does not read
your `config.yml` directly, it delegates that entirely to you. This means you can read from YAML, from environment
variables, from anywhere you want.

### Defining an Entity

Entities are plain Java classes with Lombok annotations for convenience:

```java
@Table("players")
@Data
@NoArgsConstructor
public class Player {
    @Id(strategy = IdStrategy.UUID)
    @Column("id")
    private UUID id;

    @Column("name")
    private String name;

    @Column("level")
    private int level;

    @OneToMany
    @JoinColumn("player_id")
    private List<Quest> quests = new ArrayList<>();
}
```

The `@Table` annotation maps the class to a database table. Each `@Column` field maps to a column. `@Id` marks the
primary key. Relationships are declared but never loaded unless you ask.
See [Entity Mapping Explained](DataJDBC_EntityMappingExplained) for the full annotation reference.

### Declaring a Repository

Extend `JdbcRepository<T, ID>` with your entity type and ID type:

```java
public interface PlayerRepository extends JdbcRepository<Player, UUID> {
    @Query("SELECT * FROM players WHERE name = :name")
    Optional<Player> findByName(@Param("name") String name);
}
```

No implementation class needed. The framework creates a proxy at startup and registers it as an injectable bean. Inject
it anywhere in your plugin:

```java
@Component
public class PlayerService {
    private final PlayerRepository playerRepo;

    public PlayerService(PlayerRepository playerRepo) {
        this.playerRepo = playerRepo;
    }
}
```

## The Two-Module Architecture

The data layer is split across two Maven artifacts intentionally:

**`spigot-boot-data`** contains the shared abstractions:

- `Repository<T, KEY>` - the base CRUD interface
- `PersistenceConfig` - the connection configuration SPI
- `TransactionManager`, `TransactionCallback<T>`, `TransactionCallbackWithoutResult`, `@Transactional`, transaction
  contracts
- `AttributeConverter`, `@Converter`, `@Convert` - type conversion contracts
- `Persistable<ID>` - custom insert-vs-update logic

**`spigot-boot-data-jdbc`** contains the JDBC implementation:

- All the entity mapping annotations (`@Table`, `@Column`, `@Id`, etc.)
- `JdbcRepository<T, ID>` - extends `Repository` with JDBC-specific methods
- `SelectQuery<T>` - the fluent query builder
- The dialect system, auto-DDL generator, transaction manager implementation, and everything else

The split exists so that other data implementation modules (for example, a hypothetical `spigot-boot-data-jpa`) can
reuse the same `Repository` interface and `@Transactional` annotation without depending on any JDBC code. It also means
your own service classes can depend on `Repository<T, KEY>` from `spigot-boot-data` rather than the JDBC-specific
`JdbcRepository`, keeping your business logic portable.

## Annotation Reference

| Annotation       | Package     | Purpose                                                                                          |
|------------------|-------------|--------------------------------------------------------------------------------------------------|
| `@Table`         | `data.jdbc` | Maps a class to a database table.                                                                |
| `@Column`        | `data.jdbc` | Maps a field to a column.                                                                        |
| `@Id`            | `data.jdbc` | Marks the primary key field. Specifies `IdStrategy`.                                             |
| `@EmbeddedId`    | `data.jdbc` | Marks a composite primary key using a separate key class with `@Column` fields.                  |
| `@OneToMany`     | `data.jdbc` | Declares a one-to-many relationship on a collection field. FK lives on the child table.          |
| `@ManyToOne`     | `data.jdbc` | Declares a many-to-one relationship on a single entity field. FK lives on this entity's table.   |
| `@JoinColumn`    | `data.jdbc` | Maps a FK column. Fields: `value` (shorthand), `columnName`, `referencedColumnName`. Repeatable. |
| `@JoinColumns`   | `data.jdbc` | Container for multiple `@JoinColumn` annotations (composite FK).                                 |
| `@Query`         | `data.jdbc` | Declares a custom SQL query with named parameters (`:paramName`).                                |
| `@Param`         | `data.jdbc` | Binds a method parameter to a named SQL parameter in a `@Query`.                                 |
| `@Include`       | `data.jdbc` | Eager-loads a relationship on `@Query` results. Fields: `value`, `where`, `orderBy`. Repeatable. |
| `@Transactional` | `data`      | Wraps a method in a transaction.                                                                 |
| `@Converter`     | `data`      | Marks a converter for auto-discovery and registration.                                           |
| `@Convert`       | `data`      | Applies a specific converter to a field.                                                         |

## How It All Starts Up

Understanding the startup sequence helps you predict when things are available and why startup failures look the way
they do.

1. **Configuration beans** - `DataJdbcAutoConfiguration` (`@Configuration`) provides all default beans:

   | Bean | Type | Condition                                                                  |
      |---|---|----------------------------------------------------------------------------|
   | `persistenceConfig` | `PersistenceConfig` | Scans base package for your implementation. Exactly one required.          |
   | `dialect` | `Dialect` | `@ConditionalOnMissingBean`, auto-detected from JDBC URL prefix.           |
   | `dataSource` | `DataSource` | HikariCP pool, tuned by dialect.                                           |
   | `typeConverterRegistry` | `TypeConverterRegistry` | Built-in converters + scanned `@Converter(autoApply = true)` classes.      |
   | `entityMetadataRegistry` | `EntityMetadataRegistry` | Annotation metadata cache.                                                 |
   | `connectionProvider` | `ConnectionProvider` | Transaction-aware connection routing + optional SQL logging.               |
   | `transactionManager` | `TransactionManager` | `JdbcTransactionManager` with nested transaction support.                  |
   | `jdbcSchemaOptions` | `JdbcSchemaOptions` | `@ConditionalOnMissingBean`, auto-DDL enabled, SQL logging off by default. |

2. **`DataJdbcModule.onInitialize()`** - runs during the `MODULES` lifecycle phase:
    - If auto-DDL is enabled (the default), the module scans for all `@Table` classes in your plugin's base package,
      parses their metadata, and executes `CREATE TABLE IF NOT EXISTS` statements.
    - `JdbcRepositoryRegistry` then scans for all `JdbcRepository` interfaces, validates them, creates
      `JdbcRepositoryImpl` instances for each, and registers proxy beans.

3. **Injection** - after the module phase, your `@Component` classes are instantiated with all repository beans
   available for injection.

4. **Shutdown** - a shutdown hook closes the HikariCP connection pool when the plugin unloads.

*Note:* `JdbcSchemaOptions` must be registered via `context.registerBean()` during the `MODULES` phase, not as a regular
`@Bean`, because it must be available before `DataJdbcModule` runs its startup sequence.
See [Auto-DDL and Configuration Explained](DataJDBC_AutoDdlAndConfigurationExplained) for details.
