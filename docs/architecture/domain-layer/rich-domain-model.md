# Rich domain model (DDD-style)

The domain model owns business rules and state changes. In `MyProject.Orders.Domain.Reservations`, a reservation and its reserved seats form one **aggregate**. The reservation is the **aggregate root**, so callers go through it to change the seats and enforce the rule that a seat number appears only once per reservation.

## Rules to follow

- **Avoid primitive obsession.** Use immutable value objects for domain concepts with meaningful validation, normalization, or equality. For example, `SeatNumber` owns how seat numbers are normalized and compared. [Value objects](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/implement-value-objects)
- **Model aggregates around invariants.** Group entities whose rules must hold together after a change. Make the root the entry point for changes and the object retrieved by its repository.
- **Keep entity references within their allowed boundaries.** An entity can reference other entities in its own aggregate or the roots of other aggregates. Direct root-to-root references are allowed. Expose values when callers need to read details about child entities. [Eric Evans’s DDD reference](https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf)
- **Keep domain objects valid from creation onward.** Validate in constructors or factories and before changing state. Use named operations such as `AddSeat`, keep mutable state private, and expose read-only views or snapshots. A rejected operation leaves state and pending events intact. [Domain model validation](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-model-layer-validations)
- **Record domain events as facts.** Give them past-tense names and capture the relevant IDs and values after the state change succeeds. Keep domain events module-local and use explicit integration-event contracts for facts shared across modules. [Domain events](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation)

## Entity and aggregate root

An entity has an identity that persists as its data changes. The `Entity` base class holds the ID and a read-only view of pending domain events. This example uses `IAggregateRoot` to mark the entities that own an aggregate boundary.

```csharp
using System;
using System.Collections.Generic;

namespace MyProject.Orders.Domain.Reservations;

public interface IAggregateRoot
{
}

public class DomainValidationException(string message) : Exception(message)
{
}

public abstract class Entity
{
    private readonly List<IDomainEvent> domainEvents;

    protected Entity(Guid id)
    {
        if (id == Guid.Empty)
        {
            throw new DomainValidationException("An entity ID is required.");
        }

        Id = id;
        domainEvents = new();
        DomainEvents = domainEvents.AsReadOnly();
    }

    public Guid Id { get; }
    public IReadOnlyList<IDomainEvent> DomainEvents { get; }

    protected void AddDomainEvent(IDomainEvent domainEvent)
    {
        domainEvents.Add(domainEvent);
    }
}

internal class ReservedSeat : Entity
{
    internal ReservedSeat(Guid id, SeatNumber number) : base(id)
    {
        Number = number
            ?? throw new DomainValidationException("A seat number is required.");
    }

    public SeatNumber Number { get; }
}
```

## Value object

`SeatNumber` has value equality. It normalizes its input once and is immutable, so `new SeatNumber("a12")` equals `new SeatNumber("A12")`. Two reserved seats in different reservations can use the same seat number and still have distinct entity IDs.

```csharp
public sealed record SeatNumber
{
    public SeatNumber(string value)
    {
        if (string.IsNullOrWhiteSpace(value))
        {
            throw new DomainValidationException("A seat number is required.");
        }

        Value = value.Trim().ToUpperInvariant();
    }

    public string Value { get; }
}
```

## Domain event

A domain event describes something that happened inside the owning module. `SeatAddedToReservation` captures the IDs and seat number at the time of the change. A fact shared with another module has its own integration-event contract.

```csharp
public interface IDomainEvent
{
}

public record SeatAddedToReservation(
    Guid ReservationId,
    Guid ReservedSeatId,
    SeatNumber SeatNumber) : IDomainEvent;
```

## Aggregate behavior and references

- **Inside the aggregate**, `Reservation` holds direct references to its `ReservedSeat` entities. Callers read a snapshot of seat numbers and add seats through `AddSeat`.
- **Between aggregates**, `Reservation` can reference a `CustomerAccount` root directly. Guest reservations can exist on their own, and customer accounts have their own lifecycle. Keep references to child entities within their owning aggregate.

```csharp
public class CustomerAccount : Entity, IAggregateRoot
{
    public CustomerAccount(Guid id) : base(id)
    {
    }
}

public class Reservation : Entity, IAggregateRoot
{
    private readonly List<ReservedSeat> seats;

    public Reservation(Guid id, string reference)
        : this(id, reference, customerAccount: null)
    {
    }

    public Reservation(
        Guid id, string reference, CustomerAccount? customerAccount)
        : base(id)
    {
        if (string.IsNullOrWhiteSpace(reference))
        {
            throw new DomainValidationException("A reservation reference is required.");
        }

        Reference = reference;
        CustomerAccount = customerAccount;
        seats = new();
    }

    public string Reference { get; }
    public CustomerAccount? CustomerAccount { get; }
    public IReadOnlyList<SeatNumber> ReservedSeatNumbers =>
        seats.ConvertAll(seat => seat.Number).AsReadOnly();

    public void AddSeat(SeatNumber number)
    {
        if (number is null)
        {
            throw new DomainValidationException("A seat number is required.");
        }

        if (seats.Exists(seat => seat.Number == number))
        {
            throw new DomainValidationException(
                $"Seat '{number.Value}' is already on this reservation.");
        }

        var seat = new ReservedSeat(Guid.NewGuid(), number);
        seats.Add(seat);
        AddDomainEvent(new SeatAddedToReservation(Id, seat.Id, number));
    }
}
```

Create a reservation linked to a customer account and add a seat through the reservation root.

```csharp
var customer = new CustomerAccount(Guid.NewGuid());
var reservation = new Reservation(
    Guid.NewGuid(), "RES-1042", customer);
reservation.AddSeat(new SeatNumber("A12"));
```

Adding `a12` again throws `DomainValidationException` before the collection or pending events change. The rule applies to this reservation. Availability across reservations belongs to a wider business boundary.
