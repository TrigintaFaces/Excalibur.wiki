# Excalibur.Core

## Overview

**Excalibur.Core** is the foundational package of the Excalibur Framework. It provides **core abstractions, utilities, and helpers** that support **domain-driven design (DDD), concurrency, diagnostics, value objects, error handling, and configuration management**.

It includes:

- **Concurrency Control** (ETags)
- **High-Performance Diagnostics** (ValueStopwatch)
- **Domain-Driven Design Support** (Domain Events, Value Objects)
- **Exception Handling** (Custom API & Configuration Exceptions)
- **String & Configuration Extensions**
- **Paging Helpers** (Paginated Results)
- **UUID Generation** (for ETags and unique IDs)

### 📦 Installation

To install the **Excalibur.Core** package, run:

```sh
dotnet add package Excalibur.Core
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.Core
```

---

## How Excalibur.Core Works With Other Excalibur Packages

### 1. Domain-Driven Design & Application Logic

- **Excalibur.Core** provides foundational DDD patterns like **Value Objects, Entities, and Domain Events**.

- **Excalibur.Application** builds upon this with **request processing, MediatR integration, and transactional behaviors**.

- **Excalibur.A3** extends security by ensuring **authentication and authorization controls**.

### 2. Exception Handling & Concurrency Management

- **Excalibur.Core** introduces structured **API exceptions** for clean error management.

- **ETags** allow **optimistic concurrency control**, preventing race conditions in distributed systems.

### 3. Context Management & Configuration Handling

- **Centralized configuration storage** allows services to access shared settings across the application.

- Supports **dynamic expansion of placeholders** in configuration values.

---

## Features

### Concurrency & Resource Versioning

- **ETag Implementation (`ETag`, `IETag`)** for resource versioning in **optimistic concurrency control**.

- **ActivityContext** tracks **correlation IDs and tenant IDs** across services.

### High-Performance Diagnostics

- **`ValueStopwatch`** is a lightweight, **high-precision** alternative to `Stopwatch`, designed for **low-memory allocation**.

- **`Uuid7Extensions`** generates **highly efficient unique IDs**.

### Domain-Driven Design (DDD)

- **`IDomainEvent`**, `IDomainNotification` - Marker interfaces for domain events and MediatR notifications.

- **Value Objects (`Address`, `Money`, `ValueObjectBase`)** for immutable domain modeling.

### Error Handling & Exceptions

- **`ApiException`** - Standardized API errors with support for HTTP status codes.

- **`InvalidConfigurationException`** - Exception handling for missing/invalid configuration settings.

### Configuration & Context Management

- **`ApplicationContext`** manages **system-wide metadata** (e.g., app name, environment settings).

- **`ConfigurationExtensions`** provides **strongly-typed config retrieval**.

### Localization & Culture Support

- **`Cultures`** - Utility for working with **ISO culture codes**, with validation and default settings.

### HTTP Headers

- **`ExcaliburHeaderNames`** - Common header constants like `excalibur-correlation-id`, `excalibur-etag`.

### Pagination

- **`PageableResult<T>`** - Paged result handling for API responses.

### Dependency Injection

- **`ServiceCollectionExtensions`** - Methods to **auto-register** implementations of interfaces in `IServiceCollection`.

## Integration Guide

### 1.Setting Up Concurrency Control with ETags

ETags help prevent race conditions in **concurrent updates**.

#### Define and Use an ETag

```c#

IETag etag = new ETag
{
    IncomingValue = "123456789",
    OutgoingValue = "987654321"
};

```

#### Use ETags in an API Controller

```c#

[HttpPut("/update")]
public IActionResult UpdateItem([FromHeader] string ifMatch)
{
    var etag = new ETag { IncomingValue = ifMatch };

    // Check if etag matches the existing resource version
    if (etag.IncomingValue != storedEtag)
    {
        return StatusCode(412, "Precondition Failed");
    }

    // Process update...
    etag.OutgoingValue = Uuid7Extensions.GenerateString();
    Response.Headers["ETag"] = etag.OutgoingValue;

    return Ok();
}

```

🔹 *Used to manage *optimistic concurrency control* in APIs.*

---

### 2. Using High-Performance Stopwatch for Execution Timing

A **faster** and **more memory-efficient** alternative to `System.Diagnostics.Stopwatch`.

#### Start a Stopwatch

```c#
var stopwatch = ValueStopwatch.StartNew();

Thread.Sleep(500);

Console.WriteLine($"Elapsed time: {stopwatch.Elapsed.TotalMilliseconds} ms");

```

🔹 *Used for profiling high-performance applications.*

---

### 3. Implementing Domain Events & Notifications

Used in **Event-Driven Architecture** to handle **domain events**.

#### Define a Domain Event

Implement **domain events** to facilitate **event-driven architectures**:

```c#

using Excalibur.Core.Domain.Events;

public class UserRegisteredEvent : IDomainEvent
{
    public Guid UserId { get; }
    public DateTime RegisteredOn { get; }

    public UserRegisteredEvent(Guid userId)
    {
        UserId = userId;
        RegisteredOn = DateTime.UtcNow;
    }
}

```

For **notifications**:

```c#
using Excalibur.Core.Domain.Events;

public class UserRegisteredNotification : IDomainNotification
{
    public Guid UserId { get; }

    public UserRegisteredNotification(Guid userId) => UserId = userId;
}

```

🔹 *Seamlessly integrates with `MediatR` for event-driven communication.*

---

### 4. Working with Value Objects

Encapsulates **immutable business logic**.

#### Define an Value Object

#### Address Example

```c#
using Excalibur.Core.Domain.Model.ValueObjects;

var address = new Address("123 Main St", "Apt 4B", "New York", "NY", "10001");

Console.WriteLine($"City: {address.City}");
```

#### Money Example

```c#
using Excalibur.Core.Domain.Model.ValueObjects;

var price = new Money(100.50m, "en-US");

Console.WriteLine(price.ToString()); // Outputs: $100.50
```

🔹 *Ensures **consistency & immutability** for domain models.*

---

### 5. Exception Handling - API Errors

Standardized exception framework for **API & Configuration errors**.

To throw an API exception with a **custom status code**:

```c#

using Excalibur.Core.Exceptions;

throw new ApiException(404, "User not found");

```

To catch and retrieve status codes:

```c#
using Excalibur.Core.Exceptions;

try
{
    throw new ApiException(400, "Invalid input");
}
catch (Exception ex)
{
    Console.WriteLine(ApiException.GetStatusCode(ex)); // 400
}

```

Handle Missing Configurations

```c#
using Excalibur.Core.Exceptions;

throw new InvalidConfigurationException("DatabaseConnectionString");
```

🔹 *Ensures **structured error handling** for APIs.*

---

### 6. String Formatting & UUID Generation

#### Convert Strings to Different Formats

```c#
using Excalibur.Core.Extensions;

string camelCase = "MyString".ToCamelCase();
string kebabCase = "MyString".ToKebabCaseLower();
```

#### Generate a Unique UUID

```c#
using Excalibur.Core.Extensions;

string newUuid = Uuid7Extensions.GenerateGuid();

Console.WriteLine($"Generated UUID: {newUuid}");
```

#### Generate a Unique UUID (for ETags)

```c#
using Excalibur.Core.Extensions;

string newETag = Uuid7Extensions.GenerateString();

Console.WriteLine($"Generated ETag: {newETag}");
```

🔹 *Used in **ETag generation** & **distributed systems**.*

---

### 7. Pagination Support

#### Implement Pageable Results

```c#
using Excalibur.Core;

var users = new List<User> { /* Some users */ };
var pagedUsers = new PageableResult<User>(users, pageNumber: 1, pageSize: 10);

Console.WriteLine($"Total Pages: {pagedUsers.TotalPages}");
```

🔹 *Makes paginated API responses **cleaner & efficient**.*

---

### 8. Configuration Management

#### Retrieving Configuration Values

```c#
var appName = ApplicationContext.ApplicationName;

Console.WriteLine($"App Name: {appName}");
```

#### Expanding Placeholders

```c#
var environment = ApplicationContext.Expand("%ASPNETCORE_ENVIRONMENT%");
```

---

### 9. Registering Services Automatically

```c#
services.AddImplementations<IExampleService>(Assembly.GetExecutingAssembly(), ServiceLifetime.Scoped);
```

## Best Practices

✔ **Use `ValueStopwatch` instead of `Stopwatch`** for **low-memory** performance tracking.

✔ **Use `IETag`** to implement **optimistic concurrency control** in APIs.

✔ **Ensure all `ValueObject` types are immutable**.

✔ **Handle exceptions properly** using `ApiException`.

✔ **Use `ApplicationContext`** for environment-based configuration.

## Summary

| Feature                 | Description                                        |
| ----------------------- | -------------------------------------------------- |
| **Concurrency (ETags)** | Prevents data conflicts in APIs                    |
| **ValueStopwatch**      | High-performance execution timing                  |
| **Domain Events**       | Supports event-driven architecture                 |
| **Value Objects**       | Encapsulates immutable domain logic                |
| **Custom Exceptions**   | Handles API & config errors gracefully             |
| **String Formatting**   | Provides camelCase, snake_case, kebab-case helpers |
| **UUID Generation**     | Generates unique IDs (used for ETags)              |
| **Paging Helpers**      | Simplifies paginated API responses                 |

## Next Steps

✅ Install **Excalibur.Core** in your project.

✅ Implement **ETags** for concurrency control.

✅ Use **domain events** to **decouple business logic**.

✅ Leverage **Value Objects** for **rich domain models**.

✅ Integrate **pagination helpers** for clean API responses.

🎉 **With this setup, Excalibur.Core powers your entire system with efficient concurrency, DDD support, and structured error handling!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing

Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
