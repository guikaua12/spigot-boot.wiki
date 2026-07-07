# Query Builder

```java
List<Player> results = playerRepo.select()
    .where("level").gte(10)
    .and("active").eq(true)
    .include("quests", q -> q.where("completed").eq(false))
    .orderBy("level").desc()
    .limit(50)
    .fetchAll();
```

`select()` on any `JdbcRepository` returns a `SelectQuery<T>`, a fluent query builder that lets you express most common
queries without writing SQL. Every method returns the same builder instance, so calls chain naturally.

## Why?

Writing raw SQL for simple filtering queries is tedious and error-prone: you have to manually construct the WHERE
clause, track parameter index positions, and remember to close `ResultSet`s. At the same time, derived query method
names like `findByLevelGreaterThanAndActiveTrue` are unreadable and break silently on refactor.

The query builder occupies the middle ground: readable, explicit, and safe. It generates SQL under the hood, handles
parameter binding, and maps results back to your entity type. When you need something the builder can't express, drop
down to [`@Query`](DataJDBC_QueryMethodsExplained) for raw SQL.

## Filtering

Call `.where("name")` to begin a filter condition. The argument accepts **either the Java field name or the database
column name**: the builder checks the field name first (taking precedence), then the column name, then falls back to
using the string verbatim. So `.where("guildId")` (field) and `.where("guild_id")` (column) resolve to the same column.
After `.where()`, you call the comparison operator:

```java
.where("level").eq(10)       // level = 10
.where("level").neq(10)      // level != 10
.where("level").gt(10)       // level > 10
.where("level").gte(10)      // level >= 10
.where("level").lt(10)       // level < 10
.where("level").lte(10)      // level <= 10
.where("name").like("%ali%") // name LIKE '%ali%'
.where("status").in(List.of("ACTIVE", "PENDING"))   // status IN (...)
.where("guild_id").isNull()                          // guild_id IS NULL
.where("guild_id").isNotNull()                       // guild_id IS NOT NULL
```

### Chaining Conditions

Chain conditions with `.and()` and `.or()`:

```java
playerRepo.select()
    .where("level").gte(10)
    .and("active").eq(true)
    .or("vip").eq(true)
    .fetchAll();
```

This generates:

```sql
SELECT * FROM players WHERE level >= ? AND active = ? OR vip = ?
```

*Note:* Conditions are appended in the order you call them. There is no precedence grouping, `AND` and `OR` follow
standard SQL operator precedence (AND binds tighter). If you need explicit grouping, use [
`@Query`](DataJDBC_QueryMethodsExplained) with raw SQL.

### Operator Reference

These are all the comparison methods `WhereClause` exposes:

- `eq(value)` generates `= ?`
- `neq(value)` generates `!= ?`
- `gt(value)` generates `> ?`
- `gte(value)` generates `>= ?`
- `lt(value)` generates `< ?`
- `lte(value)` generates `<= ?`
- `like(pattern)` generates `LIKE ?`
- `in(values)` generates `IN (?, ?, ...)`
- `isNull()` generates `IS NULL`
- `isNotNull()` generates `IS NOT NULL`

There is no `notLike` or `notIn` operator on the builder. To express a negated `LIKE` or `NOT IN`, drop down to [
`@Query`](DataJDBC_QueryMethodsExplained) with raw SQL.

## Ordering

```java
playerRepo.select()
    .where("active").eq(true)
    .orderBy("level").desc()
    .fetchAll();
```

Multiple sort columns:

```java
playerRepo.select()
    .orderBy("guild_id").asc()
    .orderBy("level").desc()
    .fetchAll();
```

## Limiting and Offsetting

```java
playerRepo.select()
    .orderBy("level").desc()
    .limit(20)
    .offset(40)
    .fetchAll();
```

This fetches rows 41-60 by level descending. For proper pagination with a total count, use `fetchPage()` instead.

## Relationship Hydration - include()

`.include("fieldName")` tells the framework to load a relationship field on the returned entities. The argument is the *
*Java field name** of the relationship:

```java
playerRepo.select()
    .where("active").eq(true)
    .include("quests")
    .fetchAll();
```

This executes two queries: one for the matching players, then one batched secondary query for all their quests:

```sql
SELECT * FROM players WHERE active = ?
SELECT * FROM quests WHERE player_id IN (?, ?, ?, ...)
```

The results are stitched together in memory. No JOIN, no N+1, no matter how many players come back.
See [Relationships Explained](DataJDBC_RelationshipsExplained) for the full story on how batched loading works.

You can apply filters and ordering to the secondary relationship query:

```java
.include("quests", q -> q.where("completed").eq(false))
.include("quests", q -> q.where("completed").eq(false).orderBy("name").asc())
.include("guild")
```

Multiple `include()` calls on the same query load multiple relationships. Each relationship generates exactly one
additional query.

## Filtering by Relationship Existence

`.whereHas("fieldName", subquery)` filters the main entity results by whether a matching related entity exists. It
generates an `EXISTS` subquery:

```java
playerRepo.select()
    .whereHas("quests", q -> q.where("completed").eq(false))
    .fetchAll();
```

```sql
SELECT * FROM players
WHERE EXISTS (
    SELECT 1 FROM quests
    WHERE quests.player_id = players.id
      AND quests.completed = ?
)
```

The inverse, `.whereDoesntHave()`, uses `NOT EXISTS`. These filter *which rows come back*, they do not load the
relationship data. Combine with `.include()` if you also want the data attached:

```java
playerRepo.select()
    .whereHas("quests", q -> q.where("completed").eq(false))
    .include("quests", q -> q.where("completed").eq(false))
    .fetchAll();
```

The mental model:

- `.where(...)` - filter on this entity's columns.
- `.whereHas(...)` / `.whereDoesntHave(...)` - filter by the existence of matching related entities. Affects which rows
  come back.
- `.include(...)` - load related entity data onto the results. Affects what data is attached to returned rows.

## Terminal Operations

The query builder does not execute until you call a terminal operation:

| Method                | Return Type   | Description                                                                                                                              |
|-----------------------|---------------|------------------------------------------------------------------------------------------------------------------------------------------|
| `fetchAll()`          | `List<T>`     | Execute and return all matching rows.                                                                                                    |
| `fetchOne()`          | `T`           | Execute with `LIMIT 1` and return the first matching row, or `null` if none.                                                             |
| `fetchOptional()`     | `Optional<T>` | Like `fetchOne()`, but wraps the result in `Optional`. Useful when the absence of a match is expected and you want to avoid null checks. |
| `fetchCount()`        | `long`        | Execute a `COUNT(*)` query with the same filters. Does not fetch entity data.                                                            |
| `fetchPage(Pageable)` | `Page<T>`     | Execute with LIMIT/OFFSET and a parallel COUNT query.                                                                                    |

## Pagination

`fetchPage(Pageable)` is the right way to do pagination. It executes two queries: one for the page of results and one
for the total count, using the same filters for both:

```java
Page<Player> page = playerRepo.select()
    .where("active").eq(true)
    .fetchPage(Pageable.of(0, 20, Sort.desc("level")));

List<Player> players = page.getContent();        // this page's results
long total = page.getTotalElements();             // total matching rows, across all pages
long totalPages = page.getTotalPages();           // computed: ceil(total / pageSize)
int pageNumber = page.getPageNumber();           // current page index (0-based)
int pageSize = page.getPageSize();               // page size from the Pageable
boolean hasMore = page.hasNext();
boolean hasPrev = page.hasPrevious();
```

**Constructing a `Pageable`:**

`Pageable.of(pageNumber, pageSize)` produces a page request with no sorting. `Pageable.of(pageNumber, pageSize, sort)`
adds a sort. `Pageable.getOffset()` returns `pageNumber * pageSize`, which is the SQL OFFSET value.

**Constructing a `Sort`:**

`Sort.asc("column")` and `Sort.desc("column")` sort by a single column. Both accept varargs, so
`Sort.asc("level", "name")` sorts by level ascending then name ascending. For mixed-direction multi-column sorts, use
`Sort.by(Sort.Order...)`:

```java
Sort.by(Sort.Order.asc("level"), Sort.Order.desc("name"))
```

`Sort.unsorted()` produces a no-op sort, useful when you want to construct a `Pageable` without specifying sort behavior
and rely on the query's own `ORDER BY`.

If your query already has an `.orderBy()` clause, the `Pageable`'s sort is ignored for ordering (the explicit
`.orderBy()` takes precedence). If there is no `.orderBy()`, the `Pageable`'s sort is applied.

## Before and After

Without the query builder:

```java
// Manual JDBC approach
Connection conn = dataSource.getConnection();
PreparedStatement ps = conn.prepareStatement(
    "SELECT * FROM players WHERE level >= ? AND active = ? ORDER BY level DESC LIMIT 50"
);
ps.setInt(1, 10);
ps.setBoolean(2, true);
ResultSet rs = ps.executeQuery();
List<Player> results = new ArrayList<>();
while (rs.next()) {
    Player p = new Player();
    p.setId(UUID.fromString(rs.getString("id")));
    p.setName(rs.getString("name"));
    p.setLevel(rs.getInt("level"));
    results.add(p);
}
rs.close();
ps.close();
conn.close();
```

With the query builder:

```java
List<Player> results = playerRepo.select()
    .where("level").gte(10)
    .and("active").eq(true)
    .orderBy("level").desc()
    .limit(50)
    .fetchAll();
```

Same query, no boilerplate, no resource leaks, no manual result mapping.
