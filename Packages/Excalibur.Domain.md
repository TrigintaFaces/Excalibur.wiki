# Excalibur.Domain

## Overview

**Excalibur.Domain** is the **domain-driven design (DDD) foundation** of the Excalibur framework, providing core abstractions for **aggregates, entities, repositories, domain events, and exception handling**. It provides **strongly-typed domain models, business rule enforcement, and event-driven architectures**, making applications highly scalable and maintainable.

With this package, you can:

- **Model domain entities and aggregates** with strong type safety.
- **Enforce domain invariants** using domain exceptions.
- **Implement repositories** to manage aggregates efficiently.
- **Support domain event handling** for event-driven architectures.
- **Execute queries efficiently** via `IAggregateQuery<T>`.
- **Ensure consistent domain behaviors** with activity context utilities.

### 📦 Installation

To install the **Excalibur.Domain** package, run:

```sh
dotnet add package Excalibur.Domain
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.Domain
```

---

## How Excalibur.Domain Works With Other Excalibur Packages

### 1. Secure Domain Operations with Excalibur.A3

- **Access control** ensures authorized domain modifications.
- **Audit logging for domain events** ensures compliance and traceability.

### 2. Structured Data Handling with Excalibur.Data

- **Repositories integrate with Excalibur.Data** for seamless aggregate management.
- **Outbox pattern support** ensures transactional event consistency.

### 3. Command & Query Execution with Excalibur.Application

- **Domain commands trigger MediatR handlers** for structured processing.
- **Queries encapsulate business logic** for efficient data retrieval.

---

## Features

### Domain-Driven Design (DDD) Foundation

- Implements **aggregates, entities, and repositories** for structured domain modeling.
- Supports **event-driven processing** with domain event handling.

### Domain Exception Handling

- **`DomainException`** for enforcing **business rules**.
- Provides **static methods** to throw exceptions based on conditions.

### Aggregates & Entities

- **`AggregateRootBase<TKey>`** ensures consistency within aggregates.
- **`EntityBase<TKey>`** defines a **strongly-typed** base class for all entities.

### Repository Support

- **`IAggregateRepository<TAggregate, TKey>`** for managing aggregates efficiently.
- **Queries using `IAggregateQuery<TAggregate>`** for flexible filtering.

### Activity Context Utilities

- **Provides access to application metadata** like correlation ID, client address, etc.
- Helps **track and manage application requests** across services.

---

## Integration Guide

### 1.Implementing an Aggregate Root

Create an aggregate root by extending `AggregateRootBase<T>`:

```c#
using Excalibur.Domain.Model;

public class Order : AggregateRootBase<Guid>
{
    public override Guid Key { get; } = Guid.NewGuid();
    public string CustomerId { get; private set; }
    public decimal TotalAmount { get; private set; }

    public Order(string customerId)
    {
        CustomerId = customerId;
        TotalAmount = totalAmount;
        RaiseEvent(new OrderCreatedEvent(Key, CustomerId, TotalAmount));
    }

    public void UpdateTotalAmount(decimal newAmount)
    {
        TotalAmount = newAmount;
        RaiseEvent(new OrderUpdatedEvent(Key, newAmount));
    }
}
```

🔹 *Automatically tracks **domain events** raised within the aggregate.*

---

### 2. Implementing a Repository

Repositories manage **aggregates** and provide data access.

```c#
using Excalibur.Domain.Repositories;

public interface IOrderRepository : IAggregateRepository<Order, Guid> { }

public class OrderRepository : AggregateRepository<Order, Guid>, IOrderRepository
{
    private readonly IDomainDb _db;

    public OrderRepository(IDomainDb db) => _db = db;

    public async Task<int> SaveInternal(Order aggregate, string eTag, string newETag, CancellationToken cancellationToken)
    {
        aggregate.Etag = newETag;

        var parameters = new DynamicParameters(new { Etag = eTag, NewETag = newETag, OrderId = aggregate.OrderId });

        var command = new CommandDefinition(
            "Save order to database (implementation omitted)",
            parameters,
            commandTimeout: DbTimeouts.RegularTimeoutSeconds,
            cancellationToken: cancellationToken);

        return await Connection.Ready().ExecuteAsync(command);
    }

    public async Task<Order> ReadInternal(Guid key, CancellationToken cancellationToken)
    {
        var parameters = new DynamicParameters(new { OrderId = key });

        var command = new CommandDefinition(
            "Query order from database (implementation omitted)",
            parameters,
            commandTimeout: DbTimeouts.RegularTimeoutSeconds,
            cancellationToken: cancellationToken);

        return await Connection.Ready().QuerySingleOrDefaultAsync<Order?>(command);
    }
}
```

🔹 *Uses `IAggregateRepository<T, K>` to standardize **CRUD operations** for aggregates.*

---

### 3. Use Domain Exceptions for Validation

Domain exceptions enforce **business rules** and **ensure consistency**.

```c#
using Excalibur.Domain.Exceptions;

public class OrderService
{
    public void ValidateOrder(Order order)
    {
        DomainException.ThrowIf(string.IsNullOrEmpty(order.CustomerId), 400, "Customer ID cannot be empty.");
    }
}
```

🔹 *Prevents invalid operations before they reach the database.*

---

### 4. Execute Queries with `IAggregateQuery<T>`

#### Define an Aggregate Query

Queries define **structured retrieval operations** for aggregates.

```c#
using Excalibur.Domain.Repositories;
using MediatR;

public class GetOrdersByCustomerQuery : IAggregateQuery<Order>, IRequest<IEnumerable<Order>>
{
    public string CustomerId { get; }

    public GetOrdersByCustomerQuery(string customerId) => CustomerId = customerId;
}
```

#### Handle the Query with MediatR

```c#
using MediatR;

public class GetOrdersByCustomerHandler : IRequestHandler<GetOrdersByCustomerQuery, IEnumerable<Order>>
{
    private readonly IOrderRepository _orderRepository;

    public GetOrdersByCustomerHandler(IOrderRepository orderRepository) => _orderRepository = orderRepository;

    public async Task<IEnumerable<Order>> Handle(GetOrdersByCustomerQuery request, CancellationToken cancellationToken)
    {
        return await _orderRepository.Query(request, cancellationToken);
    }
}
```

🔹 *Executes structured **queries** using `IAggregateQuery<T>` and MediatR.*

---

### 5. Handle Domain Events with MediatR

Domain events **enable event-driven workflows**.

#### Define a Domain Event

```c#
using MediatR;

public class OrderCreatedEvent : INotification
{
    public Guid OrderId { get; }
    public string CustomerId { get; }
    public decimal TotalAmount { get; }

    public OrderCreatedEvent(Guid orderId, string customerId, decimal totalAmount)
    {
        OrderId = orderId;
        CustomerId = customerId;
        TotalAmount = totalAmount;
    }
}
```

#### Handle the Event with MediatR

```c#
using MediatR;
using Microsoft.Extensions.Logging;

public class OrderCreatedEventHandler : INotificationHandler<OrderCreatedEvent>
{
    private readonly ILogger<OrderCreatedEventHandler> _logger;

    public OrderCreatedEventHandler(ILogger<OrderCreatedEventHandler> logger) => _logger = logger;

    public Task Handle(OrderCreatedEvent notification, CancellationToken cancellationToken)
    {
        _logger.LogInformation($"New order created: {notification.OrderId} for Customer {notification.CustomerId} with total {notification.TotalAmount}");
        return Task.CompletedTask;
    }
}
```

🔹 *Triggers event handlers automatically when an **aggregate event occurs**.*

---

### 4. Use Activity Context for Request Tracking

Activity context helps **track and manage application requests**.

```c#
using Excalibur.Domain;

public class RequestHandler
{
    private readonly IActivityContext _context;

    public RequestHandler(IActivityContext context) => _context = context;

    public void LogRequestDetails()
    {
        Console.WriteLine($"Request Correlation ID: {_context.CorrelationId()}");
    }
}
```

🔹 *Retrieves correlation ID, client address, and other metadata for request tracking.*

---

## Best Practices

✔ **Use `AggregateRootBase<T>`** for all domain models that require consistency.

✔ **Use `IAggregateQuery<T>` for structured queries** to keep repositories clean.

✔ **Throw `DomainException`** to enforce domain rules and prevent invalid states.

✔ **Implement `IAggregateRepository<T, K>`** to standardize data access.

✔ **Use `IActivityContext`** to manage request and application metadata.

✔ **Raise domain events** using `RaiseEvent<TEvent>()` to maintain event-driven consistency.

---

## Summary

| **Feature**               | **Description**                                        |
| ------------------------- | ------------------------------------------------------ |
| **DDD Foundations**       | Implements **aggregates, entities, and repositories**. |
| **Domain Exceptions**     | Enforces **business rules** using `DomainException`.   |
| **Aggregates & Entities** | Provides structured **domain models** for scalability. |
| **Repository Support**    | Standardized **CRUD operations** for aggregates.       |
| **Query Support**         | Structured **queries** via `IAggregateQuery<T>`.       |
| **Domain Events**         | Enables **event-driven processing** within aggregates. |
| **Activity Context**      | Provides **request tracking** and **metadata access**. |

---

## Next Steps

✅ **Install Excalibur.Domain**.

✅ **Define aggregates, entities, and repositories**.

✅ **Use domain exceptions to enforce business rules**.

✅ **Integrate with ActivityContext for tracking**.

✅ **Leverage domain events for event-driven workflows**.

🎉 **Get started with Excalibur.Domain today!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
