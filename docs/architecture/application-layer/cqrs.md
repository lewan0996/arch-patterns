# CQRS

Command Query Responsibility Segregation (CQRS) gives a module separate write and read models. A command expresses an intent to change state. A query returns a projection shaped for the caller. Both models can use the same database. [CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)

In this example, both paths use the same reservation tables.

| | Write model | Read model |
| --- | --- | --- |
| Shape | A [`Reservation` aggregate](../domain-layer/rich-domain-model.md) with child entities and `SeatNumber` value objects | A response with the reservation ID, reference, and seat numbers as strings |
| Access | An EF Core repository stages the aggregate and the handler saves through a unit of work | A parameterized SQL query projects the columns needed by the response |

## Requests and read model

The Contract project holds the request and response types.

```csharp
using System;
using System.Collections.Generic;

namespace MyProject.Orders.Contract.Reservations;

public record CreateReservationRequest(Guid ReservationId, string Reference);

public record GetReservationRequest(Guid ReservationId);

public record GetReservationResponse(
    Guid Id, string Reference, IReadOnlyList<string> SeatNumbers);
```

## Application handlers

### Command

The command handler constructs the aggregate, adds it through the repository, and explicitly saves through the unit of work. Application owns both interfaces.

```csharp
using System.Threading;
using System.Threading.Tasks;
using MyProject.Orders.Contract.Reservations;
using MyProject.Orders.Domain.Reservations;

namespace MyProject.Orders.Application.Reservations;

public interface IReservationRepository
{
    void Add(Reservation reservation);
}

public interface IUnitOfWork
{
    Task SaveChangesAsync(CancellationToken ct);
}

public static class CreateReservationHandler
{
    public static async Task HandleAsync(
        CreateReservationRequest command,
        IReservationRepository repository,
        IUnitOfWork unitOfWork,
        CancellationToken ct)
    {
        var reservation = new Reservation(
            command.ReservationId, command.Reference);

        repository.Add(reservation);

        await unitOfWork.SaveChangesAsync(ct);
    }
}
```

### Query

The query handler owns the SQL and the projection. Its SQL executor runs the statement and returns rows.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using MyProject.Orders.Contract.Reservations;

namespace MyProject.Orders.Application.Reservations;

public interface IOrdersSqlExecutor
{
    Task<List<T>> QueryAsync<T>(FormattableString sql, CancellationToken ct);
}

public static class GetReservationHandler
{
    private record ReservationReadRow(
        Guid Id, string Reference, string? Number);

    public static async Task<GetReservationResponse?> HandleAsync(
        GetReservationRequest query,
        IOrdersSqlExecutor sql,
        CancellationToken ct)
    {
        var rows = await sql.QueryAsync<ReservationReadRow>($"""
            SELECT r.id, r.reference, s.number
            FROM reservations AS r
            LEFT JOIN reserved_seats AS s ON s.reservation_id = r.id
            WHERE r.id = {query.ReservationId}
            ORDER BY s.number
            """, ct);

        if (rows.Count == 0)
        {
            return null;
        }

        var reservation = rows[0];

        var seatNumbers = rows.Select(row => row.Number)
            .OfType<string>()
            .ToArray();

        return new GetReservationResponse(
            reservation.Id, reservation.Reference, seatNumbers);
    }
}
```

Give each request one owning handler. Keep command and query handlers independent and put reusable behavior in a service or domain object. When a write also publishes an integration event, commit the state and the outgoing record in the same transaction.

## EF Core adapters

The write repository and unit of work share the same scoped `OrdersDbContext`. The repository adds the aggregate to the change tracker, and the unit of work saves the pending changes. The SQL executor delegates to EF Core 10’s `Database.SqlQuery<T>` to materialize the handler’s unmapped row type. Passing the statement as a `FormattableString` lets EF Core send the reservation ID as a SQL parameter. [Saving with EF Core](https://learn.microsoft.com/en-us/ef/core/saving/basic) · [Querying unmapped types](https://learn.microsoft.com/en-us/ef/core/querying/sql-queries#querying-unmapped-types)

The snippet assumes `OrdersDbContext` exposes a `DbSet<Reservation> Reservations` property and maps tables and columns to lowercase `snake_case`, including `reservations`, `reserved_seats`, and `reservation_id`.

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.EntityFrameworkCore;
using MyProject.Orders.Application.Reservations;
using MyProject.Orders.Domain.Reservations;
using MyProject.Orders.Infrastructure.Persistence;

namespace MyProject.Orders.Infrastructure.Reservations;

public class EfReservationRepository(OrdersDbContext db)
    : IReservationRepository
{
    public void Add(Reservation reservation)
    {
        db.Reservations.Add(reservation);
    }
}

public class EfUnitOfWork(OrdersDbContext db) : IUnitOfWork
{
    public Task SaveChangesAsync(CancellationToken ct)
        => db.SaveChangesAsync(ct);
}

public class EfOrdersSqlExecutor(OrdersDbContext db) : IOrdersSqlExecutor
{
    public Task<List<T>> QueryAsync<T>(
        FormattableString sql, CancellationToken ct)
        => db.Database.SqlQuery<T>(sql).ToListAsync(ct);
}
```

## Minimal API endpoints

The host registers both handlers explicitly and keeps dispatch local. It supplies the module’s mapped EF Core context and authorization middleware. Apply the module’s authorization rules to every command and query, including calls from outside HTTP. [Wolverine handler discovery](https://wolverinefx.net/guide/handlers/) · [Communication between microservices](../service-communication.md)

```csharp
using Microsoft.AspNetCore.Mvc;
using MyProject.Orders.Application.Reservations;
using MyProject.Orders.Contract.Reservations;
using MyProject.Orders.Infrastructure.Reservations;
using Wolverine;

var builder = WebApplication.CreateBuilder(args);
// Register the module DbContext and mappings.
builder.Services.AddScoped<IReservationRepository, EfReservationRepository>();
builder.Services.AddScoped<IUnitOfWork, EfUnitOfWork>();
builder.Services.AddScoped<IOrdersSqlExecutor, EfOrdersSqlExecutor>();

builder.Host.UseWolverine(options =>
{
    options.EnableRemoteInvocation = false;
    options.Discovery.DisableConventionalDiscovery();
    options.Discovery.IncludeType(typeof(CreateReservationHandler));
    options.Discovery.IncludeType(typeof(GetReservationHandler));
    // Apply module authorization to the command and query.
});

var app = builder.Build();

// Global exception-handling middleware handles exceptions.
app.MapPost("/reservations", async (
    CreateReservationBody body,
    [FromServices] IMessageBus bus,
    CancellationToken ct) =>
{
    var id = Guid.NewGuid();
    await bus.InvokeAsync(new CreateReservationRequest(id, body.Reference), ct);
    return Results.Created($"/reservations/{id}", new { id });
});

app.MapGet("/reservations/{id:guid}", async Task<IResult> (
    Guid id,
    [FromServices] IMessageBus bus,
    CancellationToken ct) =>
{
    var details = await bus.InvokeAsync<GetReservationResponse?>(
        new GetReservationRequest(id), ct);

    return details is null
        ? Results.NotFound()
        : Results.Ok(new { details.Id, details.Reference, details.SeatNumbers });
});

app.Run();

public record CreateReservationBody(string Reference);
```

## When it fits

Use CQRS when write operations enforce substantial business rules, read projections need to evolve independently, or handlers make ownership clearer than growing chains of service calls. For straightforward use cases, [direct service calls](direct-service-calls.md) keep execution easy to trace. Either approach works with an anemic or rich domain model.
