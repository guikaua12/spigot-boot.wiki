# Transactions

```java
transactionManager.execute(() -> {
    playerRepo.save(player);
    questRepo.saveAll(player.getQuests());
    auditRepo.save(new AuditEntry("player_created", player.getId()));
});
```

Wrap multiple repository operations in a transaction to guarantee that they all succeed or all fail together. The
transaction is committed if the callback completes without exception, or rolled back if any `Throwable` escapes.

## Why?

A game server routinely needs to persist multiple related things atomically. Creating a player and their starting quests
should be all-or-nothing. Transferring currency from one player to another must debit and credit atomically. Without
transactions, a server crash or a database error between two saves can leave your data in an inconsistent state.

The transaction system provides two paths to atomic operations: programmatic and declarative. Both funnel through the
same `JdbcTransactionManager` and provide the same guarantees.

## Programmatic Transactions

`TransactionManager` has two overloads: `execute(TransactionCallback<T>)` which returns a value, and
`execute(TransactionCallbackWithoutResult)` which does not. Both are `@FunctionalInterface` types, so you pass a lambda
in either case.

**Without a return value (`TransactionCallbackWithoutResult`):**

```java
transactionManager.execute(() -> {
    playerRepo.save(player);
    questRepo.saveAll(quests);
});
```

**With a return value (`TransactionCallback<T>`):**

```java
Player savedPlayer = transactionManager.execute(() -> {
    playerRepo.save(player);
    questRepo.saveAll(quests);
    return player;
});
```

Inject `TransactionManager` anywhere you need it:

```java
@Component
public class PlayerService {
    private final TransactionManager transactionManager;
    private final PlayerRepository playerRepo;
    private final QuestRepository questRepo;

    public PlayerService(
            TransactionManager transactionManager,
            PlayerRepository playerRepo,
            QuestRepository questRepo) {
        this.transactionManager = transactionManager;
        this.playerRepo = playerRepo;
        this.questRepo = questRepo;
    }

    public void createPlayerWithQuests(Player player, List<Quest> quests) {
        transactionManager.execute(() -> {
            playerRepo.save(player);
            questRepo.saveAll(quests);
        });
    }
}
```

## How It Works

When `execute()` is called and there is no active transaction on the current thread:

1. A connection is acquired from the HikariCP pool.
2. `autoCommit` is set to `false`.
3. The connection is bound to `TransactionContext`, a thread-local that all repository operations on this thread will
   check.
4. The callback runs.
5. If the callback completes normally: `commit()`.
6. If any `Throwable` escapes the callback: `rollback()`.
7. In `finally`: the original `autoCommit` setting is restored and the connection is released back to the pool.

The `ConnectionProvider`, used internally by all repository operations, checks `TransactionContext.getCurrent()`
before acquiring a connection. If a transaction is active, it returns the bound connection. This means every repository
call inside your `execute()` callback automatically participates in the transaction, sharing the same connection,
without you doing anything special.

## Nested Transactions

Nesting `execute()` calls inside each other is supported:

```java
transactionManager.execute(() -> {
    playerRepo.save(player);

    // nested call, perhaps called from another service
    transactionManager.execute(() -> {
        questRepo.saveAll(quests);
    });
});
```

The inner `execute()` detects that a transaction is already active on the current thread via `TransactionContext`. It
reuses the bound connection and increments a depth counter instead of starting a new transaction. It does not commit
when it returns.

If an exception escapes from the inner `execute()`, the inner call marks the transaction as `rollbackOnly`. Even if the
outer code catches that exception and continues, the outermost `execute()` will roll back when it completes, not
commit. This is the correct behavior: a partial failure in a nested unit of work should always result in a rollback of
the entire outermost transaction.

*Note:* If you catch an exception from a nested `execute()` and want the outer transaction to succeed anyway, that is
not supported. An exception inside any `execute()` in the call chain marks the transaction `rollbackOnly`. Design your
transactional units so that exceptions you intend to recover from do not escape the `execute()` lambda.

## Declarative Transactions

Annotate a method on a concrete `@Component` class or `@Bean` product with `@Transactional`:

```java
@Component
public class PlayerService {

    @Transactional
    public void createPlayerWithQuests(Player player, List<Quest> quests) {
        playerRepo.save(player);
        questRepo.saveAll(quests);
    }
}
```

The framework intercepts calls to `@Transactional` methods via a `TransactionalMethodHandler`, registered using Spigot
Boot's `@RegisterMethodHandler` + `@MethodHandler(methodAnnotatedWith = Transactional.class)` mechanism. On
interception, it wraps the method call in `transactionManager.execute()` automatically. The entire interception happens
through Spigot Boot's standard proxy infrastructure, there is no bytecode manipulation, no agent, and no compile-time
processing involved.

`@Transactional` can also be applied to methods on `@Bean` products (objects returned from `@Bean` factory methods),
since `@Bean` results are initialized and proxied by the container.

If a method is annotated with both `@Async` and `@Transactional`, the built-in handler order makes `@Async` the outer
wrapper. The work is first moved onto the async executor thread, then `TransactionalMethodHandler` opens the
transaction on that thread, and finally the method body runs inside the transaction.

That detail matters because transactions are thread-local. With stacked `@Async` + `@Transactional`, the transaction
is created on the executor thread where the method actually executes, which is the correct behavior.

### Constraints

`@Transactional` has hard constraints that you must know:

- **Concrete class methods only.** It does not work on repository interface methods (`PlayerRepository.findByName()`
  cannot be `@Transactional`). It does not work on `default` interface methods.
- **No self-invocation.** Calling a `@Transactional` method from another method in the same class does not go through
  the proxy, the transaction won't start. Route through an injected reference or use the programmatic API if you need
  transactions between methods of the same class.

When to use declarative vs. programmatic: use `@Transactional` for service-layer methods where the transactional
boundary is part of the method's contract and calling code shouldn't need to know about it. Use
`transactionManager.execute()` when you need to conditionally wrap operations, combine transactions with logic, or work
within a method that is not easy to annotate.

## ConnectionProvider Integration

Every repository operation inside a transaction automatically uses the transaction-bound connection. This is not
something you configure, it is always in effect. The `ConnectionProvider` bean checks `TransactionContext.getCurrent()`
and returns the bound connection if one exists, or fetches a fresh connection from the pool if it doesn't.

This means you can inject multiple repositories, call them in any order inside `transactionManager.execute()`, and they
all participate in the same transaction on the same connection. The commits and rollbacks at the connection level always
reflect the state of all operations.

## SQL Logging Inside Transactions

When SQL logging is enabled (`JdbcSchemaOptions.showSql = true`), the `ConnectionProvider` wraps the connection's
statements in a logging proxy. This applies inside transactions as well, every statement executed within a transaction
is logged, letting you see the exact SQL sequence and spot any unexpected queries.

See [Auto-DDL and Configuration Explained](DataJDBC_AutoDdlAndConfigurationExplained#sql-logging) for how to enable SQL logging.

## Before and After

Manual connection management vs. `TransactionManager`:

```java
// Before: manual transaction management
Connection conn = dataSource.getConnection();
conn.setAutoCommit(false);
try {
    insertPlayer(conn, player);
    insertQuests(conn, quests);
    conn.commit();
} catch (Exception e) {
    conn.rollback();
    throw e;
} finally {
    conn.setAutoCommit(true);
    conn.close();
}
```

```java
// After: TransactionManager
transactionManager.execute(() -> {
    playerRepo.save(player);
    questRepo.saveAll(quests);
});
```

The manual version is verbose, easy to get wrong (forgetting the `finally` block, forgetting `setAutoCommit(true)`), and
doesn't compose with nested transactions. The `TransactionManager` version does the right thing, always.
