# Entity Mapping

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

    @Column("guild_id")
    private UUID guildId;

    @ManyToOne
    @JoinColumn(columnName = "guild_id", referencedColumnName = "id")
    private Guild guild;

    @OneToMany
    @JoinColumn("player_id")
    private List<Quest> quests = new ArrayList<>();
}
```

Entity mapping is how the framework translates between your Java classes and your database tables. Every entity is a
plain Java class, no inheritance requirement, no interface to implement, no special constructor. The annotations do all
the work.

## @Table and @Column

`@Table` marks a class as a database entity and specifies the table name:

```java
@Table("players")
public class Player { ... }
```

`@Column` maps a field to a column. The `value` attribute specifies the column name:

```java
@Column("player_name")
private String name;
```

If you omit the column name, the framework uses the Java field name as-is. So `@Column` with no arguments is equivalent
to `@Column("fieldName")`. We recommend always specifying an explicit column name, it makes the mapping
self-documenting and protects you from inadvertent breakage if you rename the field during a refactor.

Fields without `@Column` are ignored by the framework. This means you can have computed fields, transient state, or
anything else you don't want persisted, just don't annotate them.

## @Id - Primary Key Strategies

Every entity must have exactly one `@Id` field (or `@EmbeddedId` for composite keys). The `strategy` attribute controls
how the primary key is generated:

```java
@Id(strategy = IdStrategy.UUID)
@Column("id")
private UUID id;
```

### IdStrategy.UUID

When `save()` inserts a new entity and the ID field is `null`, the framework generates `UUID.randomUUID()` and sets it
on the entity before inserting. The entity you pass in is mutated in-place so you get the generated ID back through the
same reference:

```java
Player player = new Player();
player.setName("Alice");
playerRepo.save(player);
// player.getId() is now set
```

### IdStrategy.IDENTITY

For auto-increment integer IDs, use `IDENTITY`. The INSERT statement omits the ID column entirely, and after insertion
the framework reads the generated key via `Statement.RETURN_GENERATED_KEYS` and sets it on the entity:

```java
@Id(strategy = IdStrategy.IDENTITY)
@Column("id")
private long id;
```

The save/insert decision for `IDENTITY` entities: if the ID field is a primitive type (e.g., `long`), the default value
`0` is treated as "new", so an entity with `id == 0` will be inserted, not updated. If the ID is a boxed type (e.g.,
`Long`), `null` means new.

## @EmbeddedId - Composite Primary Keys

For tables with composite primary keys, use `@EmbeddedId` with a dedicated key class. The key class requires no
framework annotations on the class itself, only `@Column` on its fields. We recommend `@Data` and `@NoArgsConstructor`
to provide a no-arg constructor (required by the framework), getters and setters, and a correct `equals()`/`hashCode()`:

```java
@Data
@NoArgsConstructor
public class EnrollmentId {
    @Column("student_id")
    private UUID studentId;

    @Column("class_id")
    private UUID classId;
}

@Table("enrollments")
@Data
@NoArgsConstructor
public class Enrollment {
    @EmbeddedId
    private EnrollmentId id;

    @Column("enrolled_at")
    private Instant enrolledAt;
}
```

*Note:* You cannot use both `@Id` and `@EmbeddedId` on the same entity. Exactly one must be present.

## Relationship Annotations

Relationships in the schema are declared with `@OneToMany` and `@ManyToOne`. Declaring them tells the framework the
shape of your data model, but it **does not cause them to be loaded**. Relationship fields are never hydrated unless you
explicitly ask via `include()` or `@Include`. See [Relationships Explained](DataJDBC_RelationshipsExplained) for how loading
works.

### @OneToMany

`@OneToMany` marks a collection field representing the "many" side of a parent-child relationship. The foreign key lives
on the child table. `@JoinColumn` specifies which column in the child table holds the foreign key pointing back to this
entity:

```java
@OneToMany
@JoinColumn("player_id")
private List<Quest> quests = new ArrayList<>();
```

Here, the `quests` table has a `player_id` column that references the `players` table. `@JoinColumn("player_id")` is
shorthand for `@JoinColumn(columnName = "player_id")`.

**Important:** The `@JoinColumn` on a `@OneToMany` describes a column on the *child* table, not this entity's table.

### @ManyToOne

`@ManyToOne` marks a single entity field representing the "one" side, the foreign key lives on *this* entity's table.
`@JoinColumn` specifies the local column name and the column it references on the related table:

```java
@ManyToOne
@JoinColumn(columnName = "guild_id", referencedColumnName = "id")
private Guild guild;
```

For single-column IDs, `referencedColumnName` is inferred, you can use the shorthand:

```java
@ManyToOne
@JoinColumn("guild_id")
private Guild guild;
```

### Composite Foreign Keys

When the related entity uses a composite primary key (`@EmbeddedId`), every part of the composite key must be mapped
with its own `@JoinColumn`. Use `@JoinColumns` as the container:

```java
@ManyToOne
@JoinColumns({
    @JoinColumn(columnName = "team_tenant_id", referencedColumnName = "tenant_id"),
    @JoinColumn(columnName = "team_code", referencedColumnName = "code")
})
private Team team;
```

For composite foreign keys, `referencedColumnName` is required on every `@JoinColumn`, there is no inference when
multiple columns are involved.

## FK Column Mapping - When to Add an Explicit @Column

By default, the FK column value for a `@ManyToOne` relationship is extracted from the related entity's ID and bound
during both INSERT and UPDATE, **whenever the relationship field is non-null**. On UPDATE the unmapped FK column is added
to the SET clause (`resolveImplicitManyToOneJoinColumns` collects it and `CrudSqlGenerator.updateSql` appends it). The FK
is omitted from UPDATE **only when the relationship field is null**.

This is an intentional design choice: if you load a `Player` without loading their `guild` (which is the default), the
`guild` field is `null`. If `guild_id` were included in UPDATE statements unconditionally, updating that player would
nullify their guild assignment, so a null relationship is skipped rather than written.

If you need to update the FK column **without loading the related entity at all**, for example, to reassign a player to a
different guild while the `guild` field stays `null`, map the column explicitly:

```java
@Column("guild_id")
private UUID guildId;

@ManyToOne
@JoinColumn(columnName = "guild_id", referencedColumnName = "id")
private Guild guild;
```

With `guildId` mapped as a `@Column`, you can set `player.setGuildId(newGuildId)` and call `save()` to update the FK
without ever touching the `guild` relationship field. The `@JoinColumn` on the `@ManyToOne` refers to the same column ,
the framework handles the overlap correctly.

We strongly recommend mapping FK columns explicitly when you need to update foreign keys without loading the
relationship.

## No @ManyToMany

There is no `@ManyToMany` annotation. For many-to-many relationships, create a physical intermediary entity with its own
repository:

```java
@Table("player_achievements")
@Data
@NoArgsConstructor
public class PlayerAchievement {
    @EmbeddedId
    private PlayerAchievementId id;

    @Column("earned_at")
    private Instant earnedAt;
}

@Data
@NoArgsConstructor
public class PlayerAchievementId {
    @Column("player_id")
    private UUID playerId;

    @Column("achievement_id")
    private UUID achievementId;
}
```

This gives you full control over the join table's columns, lets you attach metadata to the relationship (like
`earned_at`), and makes the data model explicit. It also avoids the notorious N+1 and Cartesian product problems that
ORM-level `@ManyToMany` annotations routinely cause.

## Unloaded Relationship Defaults

When the framework loads an entity and does not load a relationship, it does not touch that field at all. Whatever
default value you declared in the class remains:

```java
@OneToMany
@JoinColumn("player_id")
private List<Quest> quests = new ArrayList<>();
```

An unloaded `quests` field is an empty `ArrayList`, not `null`. This is a deliberate choice: code that iterates
`player.getQuests()` without a null check is safe by default, because the empty list comes from your own initialization.

```java
@ManyToOne
@JoinColumn("guild_id")
private Guild guild;
```

An unloaded `guild` field is `null`. If you need to safely check guild membership, check whether the field is null or
use `include("guild")` when you actually need the data. Never assume an unloaded relationship field is populated unless
you explicitly included it.

## Entity Metadata Caching

The framework parses entity annotations into `EntityMetadata` objects exactly once and caches them in
`EntityMetadataRegistry`. All subsequent operations (INSERT, UPDATE, query building, relationship loading) use the
cached metadata. Parsing happens at startup during auto-DDL and repository registration, so any annotation errors are
caught immediately, not the first time a query runs.

The parser handles the full class hierarchy. If you have a `BaseEntity` with `@Column` fields, those fields are
discovered and included in the metadata for every subclass (the parser walks the superclass chain in
`EntityMetadataParser.getAllFields`). One sharp edge: the parser stores each column's `field.getType()` directly and
does **not** resolve type variables to their concrete arguments. A generic field such as `T id` declared on a
`BaseEntity<UUID>` is mapped using its erasure (for example `Object` or `Serializable`), not `UUID`, which produces an
incorrect SQL column type in auto-DDL. Type-variable resolution is applied only to the `JdbcRepository<T, ID>`
declaration for repository discovery, never to entity fields, so prefer declaring inherited `@Column`/`@Id` fields with
concrete types rather than relying on a generic type parameter.

## Validation at Startup

The framework validates your entity annotations when parsing them, not lazily at runtime. Things that cause startup
failure include:

- No `@Id` or `@EmbeddedId` field.
- Both `@Id` and `@EmbeddedId` on the same entity.
- A `@OneToMany` or `@ManyToOne` field missing its `@JoinColumn`.
- A composite FK (`@JoinColumns`) where any `@JoinColumn` is missing `referencedColumnName`.
- A `@ManyToOne` whose target has a single-column `@Id` but which supplies more than one join mapping (the parser
  throws "requires exactly one join mapping for single-column target @Id"). This is a cardinality mismatch, not a
  missing-container error. Because `@JoinColumn` is `@Repeatable(JoinColumns.class)`, multiple bare `@JoinColumn`
  annotations are read identically to an explicit `@JoinColumns` wrapper, so omitting the container is never itself a
  failure.

Fail-fast behavior at startup is preferable to a `NullPointerException` the first time a production query runs. Fix
annotation errors before you ship.

Things the framework does **not** catch at startup include:

- Accessing an unloaded relationship field and calling methods on it. If `guild` is `null` and your code calls
  `player.getGuild().getName()` without having included the relationship, that is a `NullPointerException` at runtime ,
  not a startup error. The framework has no way to know at registration time which call sites will access which fields.
- Column name mismatches in `.where()` calls or `@Include` `where` fragments. The builder and annotation accept
  arbitrary strings; the database will return a column-not-found error at runtime when the query executes.
- A JDBC URL that is syntactically valid but points to a non-existent or unreachable database. Connection failures
  surface at runtime when the first query runs, or at startup if auto-DDL is enabled and the connection cannot be
  established.
