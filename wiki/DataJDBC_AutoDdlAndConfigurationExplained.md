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

The above entity would generate this DDL on startup when auto-DDL is enabled (shown here for the SQLite dialect, which double-quotes identifiers and maps `UUID` to `TEXT`):

```sql
CREATE TABLE IF NOT EXISTS "players" (
    "id" TEXT NOT NULL,
    "name" TEXT NOT NULL,
    "level" INTEGER NOT NULL,
    "guild_id" TEXT,
    PRIMARY KEY ("id")
)
```

Auto-DDL is provided as a convenience for early prototyping. **For any plugin you intend to ship or maintain, you should disable it and manage your schema yourself.**

## Why Not Auto-DDL

Auto-DDL creates tables on startup from your entity annotations. It sounds convenient, but the tradeoff is poor for anything beyond a throwaway prototype:

- **It only creates, never alters.** Add a `@Column`, and nothing happens to an existing table. The column exists in Java but not in the database. Your code silently breaks at runtime.
- **It hides your schema.** There is no authoritative SQL file describing your database. When something goes wrong in production, you have to reverse-engineer the schema from Java annotations and whatever tables happen to exist.
- **It makes migrations invisible.** Real plugins evolve: columns are renamed, tables are split, indexes are added. Auto-DDL has no concept of versions or change history. Every non-trivial schema change requires manual intervention anyway, you might as well own the schema from the start.
- **It gives a false sense of safety.** Because auto-DDL is non-destructive, it feels safe to leave on. But "non-destructive" means it also does nothing useful after the first run, making it misleading rather than helpful.

The right time to lean on auto-DDL is during initial development when you are still figuring out your data model and have no real data to protect. As soon as the schema stabilises, replace it with an explicit approach.

## Preferred Alternatives

### Manual SQL Scripts

The simplest approach is to maintain a `schema.sql` file in your plugin's resources and execute it on startup yourself. You keep full control of exactly what runs.

```
src/main/resources/
  schema.sql
```

```sql
-- schema.sql
CREATE TABLE IF NOT EXISTS players (
    id      VARCHAR(36) NOT NULL,
    name    TEXT        NOT NULL,
    level   INTEGER     NOT NULL DEFAULT 0,
    guild_id VARCHAR(36),
    PRIMARY KEY (id)
);

CREATE INDEX IF NOT EXISTS idx_players_guild ON players (guild_id);
```

Execute it during plugin startup:

```java
try (InputStream in = getClass().getResourceAsStream("/schema.sql");
     Statement stmt = connection.createStatement()) {
    String sql = new String(in.readAllBytes(), StandardCharsets.UTF_8);
    stmt.execute(sql);
}
```

`CREATE TABLE IF NOT EXISTS` is idempotent, so running it every startup is safe. For schema changes across plugin versions, add versioned migration scripts (`v2.sql`, `v3.sql`) and track which ones have been applied in a simple `schema_version` table.

### Flyway

[Flyway](https://flywaydb.org/) is a migration library that applies versioned SQL scripts in order and tracks which have run. It is lightweight and has no external dependencies beyond its own jar.

```
src/main/resources/db/migration/
  V1__create_players.sql
  V2__add_players_guild_index.sql
  V3__add_players_last_seen.sql
```

```java
Flyway flyway = Flyway.configure()
    .dataSource(jdbcUrl, username, password)
    .locations("classpath:db/migration")
    .load();
flyway.migrate();
```

Flyway stores a `flyway_schema_history` table in the database. On each startup it checks which scripts have already been applied and runs only the new ones. Schema changes across plugin versions become explicit, ordered, and auditable.

### Liquibase

[Liquibase](https://www.liquibase.org/) offers the same version-controlled migration approach as Flyway, with changelog files in SQL, XML, YAML, or JSON. It is more flexible but heavier. For most Spigot plugins, Flyway is the better fit.

## Disabling Auto-DDL

Disable auto-DDL before using any of the alternatives above by exposing a `JdbcSchemaOptions` bean from a `@Configuration` class:

```java
@Configuration
public class DatabaseConfiguration {
    @Bean
    public JdbcSchemaOptions jdbcSchemaOptions() {
        return new JdbcSchemaOptions(false, false);
    }
}
```

## What Auto-DDL Generates (Reference)

If you are using auto-DDL during prototyping it helps to understand what it produces. For each `@Table` entity class discovered in your plugin's base package, the `DdlGenerator` produces:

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
the nullability decision to you. Column types are resolved by calling `dialect.mapJavaTypeToSqlType(resolveStoredJavaType(col))`. For a plain
column the resolved type is the field's Java type, but for a column with an `AttributeConverter` it is the converter's
stored (target) type, not the raw field type.

For a `UUID` primary key, the column type depends on the dialect. Under SQLite (double-quoted identifiers), `UUID`
maps to `TEXT`:

```sql
"id" TEXT NOT NULL,
PRIMARY KEY ("id")
```

Under MySQL (backtick identifiers), `UUID` maps to `VARCHAR(255)`:

```sql
`id` VARCHAR(255) NOT NULL,
PRIMARY KEY (`id`)
```

No dialect emits `VARCHAR(36)` for a `UUID` column.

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

Auto-DDL deliberately does not generate:

- **Foreign key constraints** - DDL-level `FOREIGN KEY ... REFERENCES ...` clauses are your responsibility.
- **Indexes** - neither unique indexes nor performance indexes are generated.
- **Unique constraints** - not generated.
- **CHECK constraints** - not generated.

## SQL Logging

To log every SQL statement executed, enable SQL logging:

```java
@Configuration
public class DatabaseConfiguration {

    @Bean
    public JdbcSchemaOptions jdbcSchemaOptions() {
        return new JdbcSchemaOptions(true, true); // (autoDdlEnabled, showSql)
    }
}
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
