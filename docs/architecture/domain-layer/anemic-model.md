# Anemic domain model

An anemic domain model uses data-only objects. Business rules live outside those objects.

This model fits modules whose use cases are mostly CRUD with simple rules.

## Example

In the `MyProject` system, the `Orders` module’s reservation holds a list of reserved seats. Each `ReservedSeat` references its reservation.

```csharp
using System;
using System.Collections.Generic;

namespace MyProject.Orders.Domain.Reservations;

public class Reservation
{
    public Reservation(Guid id, string reference)
    {
        Id = id;
        Reference = reference;
        ReservedSeats = new();
    }

    public Guid Id { get; set; }
    public string Reference { get; set; }
    public List<ReservedSeat> ReservedSeats { get; }
}

public class ReservedSeat
{
    public ReservedSeat(Guid id, string seatNumber, Reservation reservation)
    {
        Id = id;
        SeatNumber = seatNumber;
        Reservation = reservation;
    }

    public Guid Id { get; set; }
    public string SeatNumber { get; set; }
    public Reservation Reservation { get; set; }
}
```

Both seats reference the same reservation and appear in its list.

```csharp
var reservation = new Reservation(Guid.NewGuid(), "RES-1042");
var firstSeat = new ReservedSeat(Guid.NewGuid(), "A12", reservation);
var secondSeat = new ReservedSeat(Guid.NewGuid(), "A13", reservation);

reservation.ReservedSeats.Add(firstSeat);
reservation.ReservedSeats.Add(secondSeat);
```

## Business logic on an entity

The anemic option above keeps entities data-only. A project can still use entity methods for small business rules without adopting DDD. In this variation, `Reservation` checks whether a seat can be added under the rule that a reservation may contain each seat number only once.

Add these methods to `Reservation`:

```csharp
public bool CanAddSeat(string seatNumber)
{
    return !ReservedSeats.Exists(seat => seat.SeatNumber == seatNumber);
}

public ReservedSeat AddSeat(Guid id, string seatNumber)
{
    if (!CanAddSeat(seatNumber))
    {
        throw new InvalidOperationException(
            $"Seat {seatNumber} is already on this reservation.");
    }

    var seat = new ReservedSeat(id, seatNumber, this);
    ReservedSeats.Add(seat);
    return seat;
}
```

With the example data, `AddSeat(Guid.NewGuid(), "A12")` throws. Adding `"A14"` creates a seat, links it to this reservation, and adds it to the list.
