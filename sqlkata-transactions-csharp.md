# Handling Database Transactions with SQLKata in C#

When an API use case makes more than one database change, those changes often represent one logical operation. If one step succeeds and a later step fails, leaving the database halfway through the operation can create inconsistent state. A database transaction gives the use case an all-or-nothing boundary.

This post walks through the transaction setup in the [aspnet-api project](https://github.com/odan/aspnet-api), which uses ASP.NET Core, SQLKata, and PostgreSQL through Npgsql.

## Decide where the transaction belongs

A transaction is useful when several operations must succeed or fail together—for example, creating an order and its lines, or updating a record and writing an audit entry. The application handler knows which repository calls make up that use case, so it defines the transaction boundary. Repositories remain responsible for building and executing their SQLKata queries.

A standalone insert or update usually does not need an explicit transaction. PostgreSQL already executes each individual statement atomically. In this project, `CreateUserHandler` calls one repository insert, so it does not start a transaction.

## Reuse the scoped connection

The project registers one scoped `NpgsqlConnection` and exposes that same instance as `IDbConnection` to SQLKata's scoped `QueryFactory`. `NpgsqlTransactionFactory` receives the scoped connection, opens it, and begins the transaction:

```cs
public sealed class NpgsqlTransactionFactory(NpgsqlConnection connection)
    : ITransactionFactory
{
    public async Task<DbTransaction> BeginTransaction(CancellationToken ct = default)
    {
        await connection.OpenAsync(ct);
        return await connection.BeginTransactionAsync(ct);
    }
}
```

The factory hides the PostgreSQL-specific setup behind `ITransactionFactory`. Handlers can depend on that interface without opening connections themselves. Because the transaction and `QueryFactory` use the same scoped connection, SQLKata commands can enlist in the transaction.

## Pass the transaction to every participating query

A repository method that is part of the unit of work accepts an `IDbTransaction`. Pass that transaction, and the cancellation token, to each SQLKata execution method:

```cs
public Task<int> UpdateStatus(
    int id,
    string status,
    IDbTransaction transaction,
    CancellationToken ct)
{
    return db.Query("items")
        .Where("id", id)
        .UpdateAsync(
            new { status },
            transaction: transaction,
            cancellationToken: ct);
}
```

The values in the query remain parameterized by SQLKata. Do not create a separate connection inside a repository: a command using another connection is not part of this transaction.

## Let the handler coordinate the work

A handler can begin a transaction, pass it through all participating repositories, and commit only after every required step succeeds. This simplified example shows the shape of the flow; `OrderRepository` stands in for repositories in your own application:

```cs
public static async Task<IResult> Handle(
    ITransactionFactory transactionFactory,
    OrderRepository repository,
    CancellationToken ct)
{
    await using var transaction =
        await transactionFactory.BeginTransaction(ct);

    var orderId = await repository.InsertOrder(transaction, ct);
    await repository.InsertOrderLines(orderId, transaction, ct);

    await transaction.CommitAsync(ct);
    return Results.Ok(new { orderId });
}
```

`await using` ensures the transaction is disposed if a repository call throws before commit. Disposing an uncommitted database transaction rolls it back. If the handler detects a business failure and intends to return a normal result, explicitly roll back before returning. If it catches exceptions to translate them, attempt rollback while preserving the original exception if rollback itself fails; otherwise let the application's exception handling middleware handle the exception.

Keep the commit after the operations that must be atomic. Once committed, a later error cannot undo those changes.

## The project’s rollback test

The project includes an integration test that begins a transaction, inserts a user through SQLKata with the transaction parameter, then simulates an exception and rolls back. It queries afterward and verifies that the inserted row is absent. This checks both key pieces of the setup: SQLKata executed on the enlisted transaction, and rollback undid the write.

## Practical checklist

- Use an explicit transaction when multiple database operations form one all-or-nothing use case.
- Begin it through `ITransactionFactory` in the handler.
- Pass the same `IDbTransaction` to every participating repository method and SQLKata call.
- Keep repositories focused on data access; do not open another connection there.
- Commit after all required operations succeed. Roll back on handled business failures, and dispose on exceptional exits.
- Skip the explicit transaction for one independent database statement.

This keeps the unit-of-work decision in the application layer while SQLKata repositories stay small and composable.
