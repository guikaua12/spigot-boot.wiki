# Dialects

```java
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

Return a JDBC URL starting with `jdbc:sqlite:` and you get the SQLite dialect. Return one starting with `jdbc:mysql:` or
`jdbc:mariadb:` and you get the MySQL dialect. That's all that's required for the two bundled databases.

## Why?

MySQL and SQLite are the most common databases for Spigot plugins: SQLite ships with every Minecraft server jar (via the
SQLite JDBC driver bundled in the server), and MySQL is the standard choice for multi-server networks. But these two
databases are meaningfully different in their SQL syntax: they quote identifiers differently, use different
auto-increment syntax, have different upsert mechanisms, and impose very different limits on query parameters.

The `Dialect` interface abstracts all of these differences. The framework asks the dialect how to quote an identifier,
how to express auto-increment, how to build an upsert, and how many bind parameters are safe in a single query. Your
entities, repositories, and queries are written once and work correctly on either database.

## Dialect Auto-Detection

The dialect is resolved from the JDBC URL prefix at startup:

| URL Prefix           | Dialect                          |
|----------------------|----------------------------------|
| `jdbc:mysql://...`   | `MySQLDialect`                   |
| `jdbc:mariadb://...` | `MySQLDialect`                   |
| `jdbc:sqlite:...`    | `SQLiteDialect`                  |
| Anything else        | Requires a custom `Dialect` bean |

If your JDBC URL doesn't match any known prefix (`jdbc:mysql`, `jdbc:mariadb`, `jdbc:sqlite`) and you have not registered
a custom `Dialect` bean, the framework fails to start. The auto-configured dialect bean
(`@Bean @ConditionalOnMissingBean(Dialect.class)`) calls `DialectResolver.resolve(...)`, which throws
`IllegalArgumentException` ("No dialect found for JDBC URL: ...") for any unrecognized prefix. This bean is created
eagerly during data-jdbc module initialization, so the exception aborts context startup. To use a non-built-in database
you must register your own `Dialect` bean, which satisfies `@ConditionalOnMissingBean(Dialect.class)` so the default
factory is never created and the resolver is never invoked.

## Shipped Dialects

| Feature             | MySQLDialect                                  | SQLiteDialect                 |
|---------------------|-----------------------------------------------|-------------------------------|
| Identifier quoting  | Backticks `` `column_name` ``                 | Double quotes `"column_name"` |
| Auto-increment      | `AUTO_INCREMENT`                              | `AUTOINCREMENT`               |
| Upsert              | `INSERT INTO ... ON DUPLICATE KEY UPDATE ...` | `INSERT OR REPLACE INTO ...`  |
| Max bind parameters | 65535                                         | 999                           |
| Default pool size   | `(CPU cores × 2) + 1`                         | 1                             |

### MySQLDialect

MySQL is a solid choice for multi-server setups where multiple instances share a database, or for plugins that need
MySQL's richer feature set (transactions with proper isolation levels, foreign key constraints enforced at the DB level,
full-text indexes, etc.).

The default pool size formula `(cores * 2) + 1` comes from empirical database tuning literature. It avoids
over-saturating the database server's thread pool while keeping enough connections to avoid bottlenecks under concurrent
load.

MySQL supports the standard `ON DUPLICATE KEY UPDATE` upsert, which is a true upsert: it updates the existing row
without deleting and re-inserting it. IDs and foreign key cascade targets are preserved.

### SQLiteDialect

SQLite is the default choice for single-server plugins. It requires no external process, no configuration, and no
credentials, just a file path in the JDBC URL:

```java
return "jdbc:sqlite:plugins/MyPlugin/data.db";
```

**The single-connection pool is intentional.** SQLite uses file-level locking. Concurrent write operations from multiple
connections result in `SQLITE_BUSY` errors. The pool is deliberately limited to one connection to serialize all database
access through a single connection, preventing these errors entirely.

**`INSERT OR REPLACE` has caveats you must know about.** SQLite's upsert implementation is not a true update, it is a
DELETE followed by an INSERT. This means:

- If you are using `AUTOINCREMENT` integer IDs, the row's ID changes on every "update" (a new row is inserted with a new
  auto-increment ID).
- If another table has foreign keys pointing to the replaced row with `ON DELETE CASCADE`, those cascades will fire.
- Columns not specified in the `INSERT OR REPLACE` statement reset to their default values (usually `NULL` or `0`), not
  their previous values.

For `IDENTITY` strategy entities (auto-increment integer IDs) on SQLite, we strongly recommend using `update()`
explicitly rather than `save()` when you know the entity exists, to avoid the DELETE+INSERT behavior. For `UUID`
strategy entities, `INSERT OR REPLACE` is generally safe because the UUID is included as part of the unique key
constraint.

**SQLite version limitations:** The bundled SQLite JDBC driver targets SQLite 3.7.2 compatibility. This means several
modern SQLite features are unavailable:

- No `ON CONFLICT DO UPDATE` (`UPSERT` syntax, added in SQLite 3.24.0). This is why the framework uses
  `INSERT OR REPLACE` instead.
- No `ALTER TABLE ... RENAME COLUMN` (added in SQLite 3.25.0).
- No `ALTER TABLE ... DROP COLUMN` (added in SQLite 3.35.0).

Schema changes on SQLite that would require these statements must be done manually (e.g., recreating the table). These
are acceptable trade-offs for a local embedded database that is primarily appended to, not structurally modified after
release.

## Writing a Custom Dialect

Implement the `Dialect` interface and register it as a bean in your plugin's context:

```java
@Component
public class PostgreSQLDialect implements Dialect {

    @Override
    public String quoteIdentifier(String identifier) {
        return "\"" + identifier + "\"";
    }

    @Override
    public String mapJavaTypeToSqlType(Class<?> javaType) {
        if (javaType == UUID.class) return "UUID";
        if (javaType == String.class) return "TEXT";
        if (javaType == Integer.class || javaType == int.class) return "INTEGER";
        if (javaType == Long.class || javaType == long.class) return "BIGINT";
        if (javaType == Boolean.class || javaType == boolean.class) return "BOOLEAN";
        if (javaType == Double.class || javaType == double.class) return "DOUBLE PRECISION";
        return "TEXT";
    }

    @Override
    public String autoIncrementClause() {
        return "GENERATED ALWAYS AS IDENTITY";
    }

    @Override
    public String upsertSql(EntityMetadata metadata) {
        // PostgreSQL 9.5+: INSERT INTO "table" ("id","col1") VALUES (?,?)
        // ON CONFLICT ("id") DO UPDATE SET "col1" = EXCLUDED."col1"
        String table = quoteIdentifier(metadata.getTableName());
        String idCol = quoteIdentifier(
            metadata.getIdMetadata().getColumns().get(0).getColumnName());
        List<ColumnMetadata> cols = metadata.getColumns();
        String colList = cols.stream()
            .map(c -> quoteIdentifier(c.getColumnName()))
            .collect(Collectors.joining(", "));
        String placeholders = cols.stream().map(c -> "?").collect(Collectors.joining(", "));
        String updates = cols.stream()
            .filter(c -> !c.getColumnName().equals(
                metadata.getIdMetadata().getColumns().get(0).getColumnName()))
            .map(c -> quoteIdentifier(c.getColumnName()) + " = EXCLUDED." +
                      quoteIdentifier(c.getColumnName()))
            .collect(Collectors.joining(", "));
        return "INSERT INTO " + table + " (" + colList + ") VALUES (" + placeholders + ")" +
               " ON CONFLICT (" + idCol + ") DO UPDATE SET " + updates;
    }

    @Override
    public String paginationSql(String baseSql, int limit, int offset) {
        return baseSql + " LIMIT " + limit + " OFFSET " + offset;
    }

    @Override
    public int maxBindParameters() {
        return 65535;
    }

    @Override
    public int defaultPoolSize() {
        return Runtime.getRuntime().availableProcessors() * 2 + 1;
    }

    @Override
    public void configureDataSource(HikariDataSource dataSource) {
        dataSource.setDriverClassName("org.postgresql.Driver");
    }
}
```

The auto-configuration registers a single `Dialect` factory bean, `@Bean @ConditionalOnMissingBean(Dialect.class) public
Dialect dialect(PersistenceConfig)`, which delegates to `DialectResolver.resolve(...)`. That resolver instantiates
`new MySQLDialect()` or `new SQLiteDialect()` based on the JDBC URL prefix; the concrete dialect classes are not
themselves registered as beans. When your custom dialect bean is present in the context, it satisfies
`@ConditionalOnMissingBean(Dialect.class)`, so the default factory bean is not created and your dialect takes priority
automatically.

To use a custom dialect, you also need to add the corresponding JDBC driver as a dependency in your plugin's `pom.xml`
and shade it into your jar.

### When to Provide a Custom Dialect

The two built-in dialects cover the vast majority of Spigot plugin use cases. Provide a custom dialect when you need a
database that is neither MySQL/MariaDB nor SQLite:

- **PostgreSQL** - common in self-hosted network infrastructure and shared hosting environments that prefer it over
  MySQL. The JDBC driver is `org.postgresql:postgresql`.
- **H2** - useful for integration testing; H2 can run in-memory and supports most standard SQL. The JDBC driver is
  `com.h2database:h2`.
- **Any other JDBC-compatible database** - Oracle, SQL Server, CockroachDB, and so on. If it has a JDBC driver, you can
  use it with Spigot Boot by implementing `Dialect`.

The rule is simple: if your JDBC URL prefix is not `jdbc:mysql:`, `jdbc:mariadb:`, or `jdbc:sqlite:`, you must register a
custom `Dialect` bean. There is no degraded or partial mode. If you do not register one, the framework will not start:
`DialectResolver.resolve()` throws `IllegalArgumentException` ("No dialect found for JDBC URL: ...") while creating the
default dialect bean during startup, which aborts context initialization.

## Dialect Interface Reference

| Method                                  | Purpose                                                                                                                        |
|-----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| `quoteIdentifier(String)`               | Wraps table/column names in database-specific quotes to handle reserved words and case sensitivity.                            |
| `mapJavaTypeToSqlType(Class<?>)`        | Returns the SQL column type string for auto-DDL generation. Called for each `@Column` field.                                   |
| `autoIncrementClause()`                 | The `AUTOINCREMENT` / `AUTO_INCREMENT` / `GENERATED ALWAYS AS IDENTITY` clause for DDL.                                        |
| `upsertSql(EntityMetadata)`             | Builds the full INSERT OR REPLACE / ON DUPLICATE KEY UPDATE SQL for a given entity.                                            |
| `paginationSql(String, int, int)`       | Wraps a base SQL string with `LIMIT`/`OFFSET` or equivalent pagination syntax.                                                 |
| `maxBindParameters()`                   | Maximum number of `?` placeholders in a single prepared statement. Used to chunk large `IN` lists.                             |
| `defaultPoolSize()`                     | The default HikariCP pool size if not overridden.                                                                              |
| `configureDataSource(HikariDataSource)` | Called after pool creation to apply any dialect-specific data source configuration (e.g., setting the JDBC driver class name). |
