# Auto-DDL and Configuration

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

    @ManyToOne
    @JoinColumn("guild_id")
    private Guild guild;
}
```

The above entity generates this DDL on startup:

```sql
CREATE TABLE IF NOT EXISTS "players" (
    "id" VARCHAR(36) NOT NULL,
    "name" TEXT NOT NULL,
    "level" INTEGER NOT NULL,
    "guild_id" VARCHAR(36),
    PRIMARY KEY ("id")
)
```

No manual schema file, no Liquibase, no Flyway. The framework reads your annotations and creates the tables it needs.

## Why?

Plugin development benefits from a tight feedback loop. Creating SQL files to maintain alongside your Java entities is
friction that slows iteration. During development, adding a `@Column` should be enough to make the column appear in the
database on the next run.

Auto-DDL is non-destructive: it only ever creates tables that don't exist. It never drops a column, renames a table, or
alters existing schema. This means it is also safe to leave enabled in production for the common case of adding new
entities in a plugin update, the new tables appear automatically, and existing tables are untouched.

When your schema requirements become more complex, adding indexes, altering columns, foreign key constraints, you take
over that migration work yourself. Auto-DDL gets you started; it does not replace a real migration strategy.

## What Gets Generated

For each `@Table` entity class discovered in your plugin's base package, the `DdlGenerator` produces:

```sql
CREATE TABLE IF NOT EXISTS <table_name> (
    <column definitions>,
    PRIMARY KEY (<id_columns>)
)
```

Column definitions are generated from:

- Every `@Column` field on the entity and its superclasses.
- The `@Id` column (with `AUTOINCREMENT` / `AUTO_INCREMENT` if the strategy is `IDENTITY`).
- **Implicit FK columns** for `@ManyToOne` relationships, even if you have not mapped the FK column explicitly as a
  `@Column` field, it appears in the DDL so the schema is consistent.

All `@Column` and `@Id` fields are generated as `NOT NULL`. Implicit FK columns from `@ManyToOne` relationships do not
carry a `NOT NULL` constraint, since the relationship field may be nullable in the application, the framework leaves
the nullability decision to you. Column types are resolved by calling `dialect.mapJavaTypeToSqlType(fieldType)`.

For a `UUID` primary key:

```sql
"id" VARCHAR(36) NOT NULL,
PRIMARY KEY ("id")
```

For an `IDENTITY` primary key (SQLite):

```sql
"id" INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL
```

SQLite requires `AUTOINCREMENT` to be declared inline with `PRIMARY KEY` on the same column definition. There is no
separate `PRIMARY KEY (...)` constraint clause for single-column SQLite identity keys.

For an `IDENTITY` primary key (MySQL):

```sql
`id` BIGINT AUTO_INCREMENT NOT NULL,
PRIMARY KEY (`id`)
```

MySQL uses a standalone `PRIMARY KEY (...)` constraint clause and appends `AUTO_INCREMENT` before `NOT NULL` in the
column definition. The framework handles both dialect differences automatically.

## What Does NOT Get Generated

Auto-DDL deliberately does not generate:

- **Foreign key constraints** - DDL-level `FOREIGN KEY ... REFERENCES ...` clauses are your responsibility. Create them
  in a manual DDL script or via your database administration tool.
- **Indexes** - neither unique indexes nor performance indexes are generated.
- **Unique constraints** - not generated.
- **CHECK constraints** - not generated.

The rationale is that constraint and index decisions are often non-trivial and schema-version-specific. Generating them
automatically would cause surprises. The framework creates the minimal schema that lets it function; you own everything
beyond that.

## Non-Destructive by Design

`CREATE TABLE IF NOT EXISTS` is the only DDL the framework ever executes. It will never:

- Drop a table or a column.
- Rename anything.
- Alter an existing column's type.
- Add or remove constraints from an existing table.

If you add a new entity and deploy a new plugin version, the new table appears on startup. If you rename an entity's
table, the old table remains and a new empty table is created with the new name. Managing schema changes across plugin
versions is your responsibility.

## Disabling Auto-DDL

If you are managing schema migrations yourself (with Flyway, Liquibase, or manual scripts), disable auto-DDL:

```java
// In your module's onInitialize() or plugin setup code
context.registerBean(new JdbcSchemaOptions(false, false));
```

`JdbcSchemaOptions` must be registered via `context.registerBean()` during the `MODULES` lifecycle phase, before
`DataJdbcModule` runs. It cannot be a regular `@Bean` because it must be visible to the module's startup code before
`@Configuration` beans are processed.

## SQL Logging

To log every SQL statement executed, enable SQL logging:

```java
context.registerBean(new JdbcSchemaOptions(true, true));
// constructor: (autoDdlEnabled, showSql)
```

With `showSql = true`, the `ConnectionProvider` wraps every `Statement` and `PreparedStatement` in a dynamic proxy that
logs the SQL string (with `?` placeholders, not bound values) before execution. Batch operations (`addBatch` /
`executeBatch`) are also logged.

SQL logging is useful during development to verify that the framework is generating the queries you expect, and to
diagnose missing indexes or unexpected query patterns.

## JdbcSchemaOptions Reference

| Field            | Type      | Default | Description                                           |
|------------------|-----------|---------|-------------------------------------------------------|
| `autoDdlEnabled` | `boolean` | `true`  | Whether `CREATE TABLE IF NOT EXISTS` runs on startup. |
| `showSql`        | `boolean` | `false` | Whether to log SQL statements to console.             |

The zero-argument constructor is equivalent to `new JdbcSchemaOptions(true, false)`.

## PersistenceConfig

`PersistenceConfig` is how you tell the framework where your database is. It is an interface with three methods:

```java
public interface PersistenceConfig {
    String getAddress();   // the full JDBC URL
    String getUsername();
    String getPassword();
}
```

Implement it as a `@Component` in your plugin's base package:

```java
@Component
public class DatabaseConfig implements PersistenceConfig {
    private final MyPluginConfig pluginConfig;

    public DatabaseConfig(MyPluginConfig pluginConfig) {
        this.pluginConfig = pluginConfig;
    }

    @Override
    public String getAddress() {
        String type = pluginConfig.getDatabaseType(); // "sqlite" or "mysql"
        if ("mysql".equalsIgnoreCase(type)) {
            return "jdbc:mysql://" + pluginConfig.getHost() + ":" +
                   pluginConfig.getPort() + "/" + pluginConfig.getDatabase();
        }
        return "jdbc:sqlite:plugins/" + pluginConfig.getPluginName() + "/data.db";
    }

    @Override
    public String getUsername() {
        return pluginConfig.getDatabaseUsername();
    }

    @Override
    public String getPassword() {
        return pluginConfig.getDatabasePassword();
    }
}
```

The framework scans your plugin's base package for exactly one class implementing `PersistenceConfig`. If zero
implementations are found, startup fails with a clear error. If more than one is found, startup also fails, there must
be exactly one.

## The Configurable DBMS Pattern

A common plugin pattern is letting end-users choose their database via `config.yml`. The `PersistenceConfig`
implementation shown above already does this, it reads a `database-type` setting and returns the appropriate JDBC URL.
The dialect is then auto-detected from the URL prefix, so the dialect switch is completely automatic.

This means your plugin ships with both SQLite (for small servers) and MySQL (for networks) support, and the admin
chooses at install time. No code changes, no conditional builds, just a single `PersistenceConfig` implementation that
reads from config.

*Note:* For SQLite, username and password are ignored. Return empty strings from `getUsername()` and `getPassword()`
when using SQLite.
