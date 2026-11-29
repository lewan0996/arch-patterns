# Direct service calls

The API calls an Application-owned interface. Its methods represent use cases grouped by business capability. Application owns the implementation and keeps read and write operations in separate methods.

## Application service

`ReservationService.AddSeatAsync` loads a reservation, checks whether the seat number exists with `ISeatCatalogService`, and saves the change. It uses the [optional `Reservation.AddSeat` method](../domain-layer/anemic-model.md#business-logic-on-an-entity) to update the reservation.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using MyProject.Orders.Domain.Reservations;

namespace MyProject.Orders.Application.Reservations;

public interface IReservationService
{
    Task AddSeatAsync(
        Guid reservationId, string seatNumber, CancellationToken ct);
}

public class ObjectNotFoundException(string message) : Exception(message)
{
}

public class UnknownSeatException(string seatNumber)
    : ArgumentException($"Unknown seat '{seatNumber}'.", nameof(seatNumber))
{
}

public interface ISeatCatalogService
{
    Task<bool> ExistsAsync(string seatNumber, CancellationToken ct);
}

public interface IReservationRepository
{
    Task<Reservation?> FindWithSeatsAsync(Guid id, CancellationToken ct);
    Task SaveAsync(Reservation reservation, CancellationToken ct);
}

public class ReservationService(
    IReservationRepository repository,
    ISeatCatalogService seatCatalog) : IReservationService
{
    public async Task AddSeatAsync(
        Guid reservationId, string seatNumber, CancellationToken ct)
    {
        var reservation = await repository.FindWithSeatsAsync(reservationId, ct);
        if (reservation is null)
        {
            throw new ObjectNotFoundException(
                $"Reservation '{reservationId}' was not found.");
        }

        if (!await seatCatalog.ExistsAsync(seatNumber, ct))
        {
            throw new UnknownSeatException(seatNumber);
        }

        reservation.AddSeat(Guid.NewGuid(), seatNumber);
        await repository.SaveAsync(reservation, ct);
    }
}
```

## Minimal API endpoint

The host supplies implementations for `IReservationRepository` and `ISeatCatalogService`. The endpoint injects `IReservationService`.

```csharp
using Microsoft.AspNetCore.Mvc;
using MyProject.Orders.Application.Reservations;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IReservationService, ReservationService>();
// Register the repository and seat catalog implementations here.

var app = builder.Build();

// Global exception-handling middleware handles exceptions.
app.MapPost("/reservations/{id:guid}/seats", async Task<IResult> (
    Guid id,
    AddSeatRequest request,
    [FromServices] IReservationService reservations,
    CancellationToken ct) =>
{
    await reservations.AddSeatAsync(id, request.SeatNumber, ct);
    return Results.NoContent();
});

app.Run();

public record AddSeatRequest(string SeatNumber);
```

## Service-to-service calls

`ReservationService` depends on `ISeatCatalogService`. Keep that dependency one-way. A call back from the seat catalog to the reservation service would create a cycle.

Long call chains and many cross-references can turn services into a big ball of mud. Keep each use case’s owner clear. If the call graph becomes hard to follow, revisit service boundaries and consider whether CQRS would make the flow clearer.
