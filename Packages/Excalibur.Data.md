# Excalibur.Data

## Overview

**Excalibur.Data** extends **Excalibur.Domain** by providing robust **data handling** mechanisms, including **outbox messaging, serialization, repository management, and integration with MediatR**. This package ensures **resilient and scalable data workflows** with support for **transactional messaging** and **event-driven architectures**.

With this package, you can:

- **Implement an Outbox pattern** to ensure reliable message delivery.
- **Serialize and deserialize domain events and commands** efficiently.
- **Manage repositories** for querying and persisting aggregates.
- **Seamlessly integrate with MediatR** for event dispatching.
- **Use Dapper for lightweight, high-performance data access.**
- **Ensure exception handling and telemetry for data operations.**

### 📦 Installation

To install the **Excalibur.Data** package, run:

```sh
dotnet add package Excalibur.Data
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.Data
```

---

## How Excalibur.Data Works With Other Excalibur Packages

### 1. Data Persistence and Security

- **Excalibur.Data** provides the **repository layer** for querying and persisting aggregates.
- **Excalibur.A3** ensures **secure access control** when fetching or modifying data.
- **Excalibur.Application** handles **request processing**, which interacts with repositories.

### 2. Event-Driven Processing and Messaging

- **Excalibur.Data** supports **outbox messaging** to ensure reliable event processing.
- **MediatR dispatching** ensures structured command and query handling.
- **Excalibur.A3** ensures that only authorized users can trigger events.

---

## Features

### Transactional Outbox Messaging

- Implements **Outbox pattern** for **reliable message delivery**.
- **Prevents data loss** by storing events before dispatching.
- **Automatic dispatch using MediatR** or custom dispatchers.
- **Resilience & retry mechanisms** for failed messages.
- **Ensures atomic consistency** between the database and message brokers.

### Flexible Dispatching Mechanism

- `IOutboxMessageDispatcher` allows switching between dispatch mechanisms.
- Built-in **MediatR-based** dispatcher.
- Extendable for **MassTransit**, **NServiceBus**, or **custom** implementations.

### Dependency Injection Support

- **Register outbox services** with `AddExcaliburDataServices()`.
- **Plug in different dispatchers** by implementing `IOutboxMessageDispatcher`.

### Repository Pattern Support

- Provides **`AggregateRepository<T>`** for managing **aggregates and queries**.
- Supports **`IAggregateQuery<T>`** for structured data retrieval.

### Serialization Utilities

- **Custom JSON converters** for efficient event serialization.
- **Newtonsoft & System.Text.Json support**.

### Event-Driven Processing

- Supports **publishing domain events**.
- Enables **seamless event handling** using **notification handlers**.

### Dapper Integration

- Optimized **database operations** for lightweight and efficient data access.
- **Custom Type Handlers** for seamless JSON serialization.

---

## Integration Guide

### 1.Implement an Outbox Message Dispatcher

The outbox ensures **message reliability** by storing events in a database before dispatching them asynchronously.

#### Define an Outbox Message

```c#
using Excalibur.Data.Outbox;

public class OrderPlacedEvent : INotification
{
public string OrderId { get; }
public string CustomerId { get; }

public OrderPlacedEvent(string orderId, string customerId)
{
    OrderId = orderId;
    CustomerId = customerId;
}
}
```

#### Using MediatR for Automatic Event Dispatching

With **MediatR**, the `MediatorOutboxMessageDispatcher` automatically publishes events stored in the outbox.

```c#
using MediatR;

public class OrderCompletedHandler : INotificationHandler<OrderCompletedEvent>
{
public Task Handle(OrderPlacedEvent notification, CancellationToken cancellationToken)
{
    Console.WriteLine($"Order {notification.OrderId} placed for customer {notification.CustomerId}.");
    return Task.CompletedTask;
}
}
```

🔹 *Ensures messages are processed **reliably and asynchronously**.*

---

### 2. Implement a Repository Using `IAggregateRepository<T>`

Repositories **manage aggregates** and support structured queries.

```c#
using Excalibur.Data.Repositories;
using Excalibur.Domain.Model;

public interface IOrderRepository : IAggregateRepository<Order, Guid> { }

public class OrderRepository : AggregateRepository<Order, Guid>
{
public OrderRepository(IActivityContext context, IOutbox outbox) : base(context, outbox) { }
}
```

🔹 *Standardizes aggregate management using **repositories**.*

---

### 3. Execute Queries with `IAggregateQuery<T>`

#### Define an Aggregate Query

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
private readonly IOrderRepository _repository;

public GetOrdersByCustomerHandler(IOrderRepository repository) => _repository = repository;

public async Task<IEnumerable<Order>> Handle(GetOrdersByCustomerQuery request, CancellationToken cancellationToken)
{
    return await _repository.Query(request, cancellationToken);
}
}
```

🔹 *Executes structured **queries** using `IAggregateQuery<T>` and MediatR.*

---

### 4. Add Excalibur Data Services

#### Using `**Program.cs**` (Minimal API)

```c#
using Excalibur.Data;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);

// Register Outbox and Repositories
builder.Services.AddExcaliburDataServices(builder.Configuration, typeof(SomeRepository).Assembly);

// Add MediatR-based outbox dispatcher
builder.Services.AddExcaliburMediatorOutboxMessageDispatcher();

var app = builder.Build();
await app.RunAsync();
```

🔹 *Automatically registers **repositories, outbox, and MediatR event handlers**.*

---

## Extending the Outbox Dispatcher

You can implement your own `**IOutboxMessageDispatcher**` to integrate with other messaging systems like **MassTransit** or **NServiceBus**.

### Custom Outbox Dispatcher Example

```c#
public class MassTransitOutboxMessageDispatcher : IOutboxMessageDispatcher
{
private readonly IPublishEndpoint _publishEndpoint;

public MassTransitOutboxMessageDispatcher(IPublishEndpoint publishEndpoint)
{
    _publishEndpoint = publishEndpoint;
}

public async Task DispatchAsync(OutboxMessage message)
{
    if (message.MessageBody is not IEvent eventMessage)
    {
        throw new InvalidOperationException("MessageBody must be an IEvent");
    }

    await _publishEndpoint.Publish(eventMessage);
}
}
```

### Registering a Custom Dispatcher in DI

```c#
builder.Services.AddScoped<IOutboxMessageDispatcher, MassTransitOutboxMessageDispatcher>();
```

## Best Practices

✔ **Use `AddExcaliburDataServices()`** to automatically register **repositories and outbox services**.

✔ **Ensure** `**IOutboxMessageDispatcher**` **is registered** for proper event dispatching.

✔ **Leverage `IAggregateRepository<T>`** for **structured aggregate management**.

✔ Extend **`IOutboxMessageDispatcher`** to support different messaging platforms or use **MediatR** to dispatch domain events and handle them asynchronously.

✔ **Configure Dapper and JSON serialization** for **optimized data access**.

---

## Summary

| **Feature**                 | **Description**                                                   |
| --------------------------- | ----------------------------------------------------------------- |
| **Outbox Pattern**          | Reliable **event-driven messaging**.                              |
| **Flexible Dispatching**    | Supports MediatR or custom dispatcher.                            |
| **Repository Support**      | **Manage aggregates and queries** with `IAggregateRepository<T>`. |
| **Extensible Architecture** | Customize serialization, dispatching, and repository logic.       |
| **Event-Driven Processing** | **Domain event handling**.                                        |
| **Dapper Integration**      | Optimized **database operations**.                                |
| **Automated Service Setup** | **Registers repositories & services** automatically.              |

---

## Next Steps

✅ **Install Excalibur.Data**.

✅ **Define repositories, queries, and domain events**.

✅ **Register outbox & repositories** in `Program.cs`.

✅ **Implement a domain event & handler** using MediatR.

✅ **Run the outbox dispatcher to process messages!**

🎉 **Get started with Excalibur.Data today!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
