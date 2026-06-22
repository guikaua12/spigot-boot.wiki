# Relationships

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

    @OneToMany
    @JoinColumn("player_id")
    private List<Quest> quests = new ArrayList<>();

    @ManyToOne
    @JoinColumn("guild_id")
    private Guild guild;
}

// Loading players with their incomplete quests
List<Player> activePlayers = playerRepo.select()
    .where("active").eq(true)
    .include("quests", q -> q.where("completed").eq(false))
    .include("guild")
    .fetchAll();
```

Relationships exist in the schema and are declared in your entities, but they are **never loaded unless you explicitly
ask**. This is the central design principle of the relationship system.

## Why?

The conventional ORM approach to relationships is one of two things: eager loading (load everything when you load the
parent) or lazy loading (generate a query on first field access via a proxy). Both are wrong for a game server.

Eager loading is disqualifying at scale. If you load 200 online players and each player has quests, a guild, and an
inventory, eager loading fires hundreds of queries or generates enormous JOINs with Cartesian product issues. The data
you load for a status bar update is the same data you'd load for a full player profile page, even though you only need
the level and name.

Lazy loading introduces a different problem: invisible queries. An innocent-looking `player.getQuests().size()` in a for
loop over 200 players fires 200 separate SELECT statements. The N+1 problem is a lazy loading problem, and it is silent
by default, you only discover it when the server starts lagging.

We solve both problems with **explicit loading**. Relationships are never loaded unless you call `include()`. When you
do include relationships, they are loaded via **batched secondary queries** using `IN` clauses, not JOINs, not
per-entity subqueries. The query count scales with the number of included relationships (one main query plus at least
one secondary query per include), not with the number of result rows. Very large parent sets split each secondary query
into a few chunked statements (see IN Clause Chunking below), but you never get the per-row explosion of lazy loading.

The design is inspired by Ecto's `preload`. We studied Spring Data JDBC's Aggregate Root model and explicitly rejected
it, its all-or-nothing loading is incompatible with a game server that might load hundreds of entities simultaneously
with wildly different data needs at each call site.

## @OneToMany

`@OneToMany` marks a `List` (or other collection) field as a one-to-many relationship. The foreign key lives on the **child** table, pointing back to this entity. `@JoinColumn` specifies which column in the child table contains that
foreign key:

```java
@OneToMany
@JoinColumn("player_id")
private List<Quest> quests = new ArrayList<>();
```

The `quests` table has a `player_id` column. When you call `include("quests")`, the framework issues:

```sql
SELECT *
FROM quests
WHERE player_id IN (?, ?, ?, . . .)
```

using the IDs of the parent players. The results are distributed back to the correct player objects in memory.

## @ManyToOne

`@ManyToOne` marks a single entity reference field. The foreign key lives on **this** entity's table. `@JoinColumn`
specifies the local FK column:

```java
@ManyToOne
@JoinColumn("guild_id")
private Guild guild;
```

When you call `include("guild")`, the framework issues:

```sql
SELECT *
FROM guilds
WHERE id IN (?, ?, ?, . . .)
```

using the `guild_id` values collected from the loaded players. Each player then gets the correct `Guild` assigned.

## How include() Works - Batched Secondary Queries

This is worth understanding deeply because it is the mechanism behind the library's N+1 guarantee.

When you call `.include("quests")`, the framework does not join. It:

1. Executes the main query and collects the results.
2. Collects the relevant IDs from all returned entities (for `@OneToMany`, the parent IDs; for `@ManyToOne`, the FK
   values).
3. Executes one `SELECT ... WHERE fk_column IN (?, ?, ...)` query for the entire batch.
4. Distributes the results back to the parent entities in memory.

This keeps the query count tied to **how many relationships you include, not how many rows come back**. Loading 1
player or loading 10,000 players, including their quests costs the same single secondary query, as long as the parent
IDs fit in one `IN` list. When they do not fit, that secondary query is split into a handful of chunked statements (see
IN Clause Chunking below), so the count grows with the number of chunks, never with the number of rows individually.

For multiple `include()` calls, each relationship adds at least one more query:

```java
playerRepo.select()
    .include("quests")   // +1 query (more if the parent IDs span several chunks)
    .include("guild")    // +1 query (more if the FK values span several chunks)
    .fetchAll();
```

So a typical small result set costs 3 queries here (1 main plus 1 per include); large parent sets cost a few more
because of chunking.

### IN Clause Chunking

Different databases impose limits on how many bind parameters a single statement can have. SQLite allows 999, MySQL
allows 65535. The framework automatically chunks large `IN` lists to respect these limits, splitting each secondary
query into batches of at most `maxBindParameters / columnsPerKey` keys (so 999 keys per chunk for a single-column key in
SQLite). If you load 10,000 players with their quests in SQLite, the quest query runs as `ceil(10000 / 999) = 11`
chunked statements, so that one include costs 11 secondary queries on top of the main query, not 1. You never need to
think about this, it is handled transparently.

## Filtering Included Relationships

`include()` accepts an optional lambda that configures a sub-query applied to the secondary relationship query:

```java
.include("quests", q -> q.where("completed").eq(false))
```

This generates:

```sql
SELECT *
FROM quests
WHERE player_id IN (?, ?, . . .)
  AND completed = ?
```

The filter applies to which *quests* are loaded, not which *players* are returned. A player with no incomplete quests
gets an empty list in `quests`, but that player is still in the results.

You can also control ordering on the loaded relationship:

```java
.include("quests", q -> q.where("completed").eq(false).orderBy("name").asc())
```

## Filtering by Relationship Existence

`.whereHas()` and `.whereDoesntHave()` let you filter the main entity results based on whether a matching related entity
exists, without loading the relationship itself.

```java
// Players that have at least one incomplete quest
playerRepo.select()
    .whereHas("quests", q -> q.where("completed").eq(false))
    .fetchAll();
```

The generated SQL uses an `EXISTS` subquery:

```sql
SELECT *
FROM players
WHERE EXISTS (SELECT 1
              FROM quests
              WHERE quests.player_id = players.id
                AND quests.completed = ?)
```

The inverse:

```java
// Players with no guild
playerRepo.select()
    .whereDoesntHave("guild", q -> {})
    .fetchAll();
```

```sql
SELECT *
FROM players
WHERE NOT EXISTS (SELECT 1
                  FROM guilds
                  WHERE guilds.id = players.guild_id)
```

Both `whereHas(String, Consumer<IncludeQuery>)` and `whereDoesntHave(String, Consumer<IncludeQuery>)` take the filter
lambda as a required second argument (there is no single-argument overload). When you have no extra condition to apply,
pass an empty lambda, `q -> {}`, as shown above.

The mental model: `.whereHas()` and `.whereDoesntHave()` affect **which rows come back**. `.include()` affects **what
data is attached to the rows that come back**. They are independent and can be combined freely:

```java
// Players with at least one incomplete quest, and load those quests
playerRepo.select()
    .whereHas("quests", q -> q.where("completed").eq(false))
    .include("quests", q -> q.where("completed").eq(false))
    .fetchAll();
```

## @Include on @Query Methods

For raw SQL queries, use the `@Include` annotation to declare relationship loading:

```java
@Query("SELECT * FROM players WHERE level > :minLevel ORDER BY level DESC")
@Include(value = "quests", where = "completed = false", orderBy = "name ASC")
@Include(value = "guild")
List<Player> findHighLevel(@Param("minLevel") int minLevel);
```

The `where` and `orderBy` attributes are raw SQL fragments appended to the secondary relationship query:

```sql
SELECT *
FROM quests
WHERE player_id IN (?, ?, . . .)
  AND completed = false
ORDER BY name ASC
SELECT *
FROM guilds
WHERE id IN (?, ?, . . .)
```

**Warning:** The `where` and `orderBy` attributes of `@Include` are appended directly as SQL fragments. Do not use
user-supplied input in these attributes, they are not parameterized.

See [Query Methods Explained](DataJDBC_QueryMethodsExplained#relationship-hydration-on-query) for more details on `@Include` with
raw queries.

## No Cascading

There is **no cascading** of any kind. Saving a `Player` never automatically saves their `quests`. Deleting a `Player`
never automatically deletes their `quests`. Each entity is an independent record that must be saved and deleted through
its own repository.

This is an intentional design choice. Implicit cascades are a source of subtle bugs: an accidental `save()` on a parent
can silently insert or update children you didn't intend to touch. The delete-cascade footgun is even worse in a game
context where you might have thousands of child records.

If you want cascade delete behavior, configure it at the database level using DDL:

```sql
CREATE TABLE quests
(
    id        VARCHAR(36) NOT NULL,
    player_id VARCHAR(36) NOT NULL,
    FOREIGN KEY (player_id) REFERENCES players (id) ON DELETE CASCADE
);
```

This is both more explicit and more efficient than ORM-level cascade handling.

## No @ManyToMany

There is no `@ManyToMany` annotation. The correct pattern is a physical intermediary entity with its own table and
repository. For example, a player-to-achievement relationship:

```java
@Table("player_achievements")
@Data
@NoArgsConstructor
public class PlayerAchievement {
    @EmbeddedId
    private PlayerAchievementId id;

    @Column("earned_at")
    private Instant earnedAt;

    @ManyToOne
    @JoinColumn(columnName = "player_id", referencedColumnName = "id")
    private Player player;

    @ManyToOne
    @JoinColumn(columnName = "achievement_id", referencedColumnName = "id")
    private Achievement achievement;
}
```

This approach gives you full control over the join table, lets you attach metadata to the relationship (like
`earned_at`), and makes the data model completely explicit. The `PlayerAchievementRepository` handles all operations on
this join table.

## Composite Foreign Keys

When the related entity uses a composite primary key (`@EmbeddedId`), the `@JoinColumn` annotations must map every
component of the composite key. Use `@JoinColumns` as the container:

```java
@ManyToOne
@JoinColumns({
    @JoinColumn(columnName = "team_tenant_id", referencedColumnName = "tenant_id"),
    @JoinColumn(columnName = "team_code", referencedColumnName = "code")
})
private Team team;
```

The batched loading query uses all join columns in the WHERE clause.
See [Entity Mapping Explained](DataJDBC_EntityMappingExplained#composite-foreign-keys) for the full mapping rules.

## Unloaded Relationship Defaults

When a relationship is not included, the framework does not touch the field. It retains whatever value you initialized
it with in the class declaration:

```java
@OneToMany
@JoinColumn("player_id")
private List<Quest> quests = new ArrayList<>();   // stays as empty ArrayList when not loaded
```

```java
@ManyToOne
@JoinColumn("guild_id")
private Guild guild;   // stays as null when not loaded
```

This is deliberate. Code that iterates `player.getQuests()` without loading is safe by default, it gets an empty list,
not a `NullPointerException`. But `player.getGuild().getName()` will still blow up if you forgot to include the guild.
The discipline is to always include what you need and nothing more.
