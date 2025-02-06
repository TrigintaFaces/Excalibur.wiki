# Excalibur.Application

## Overview

**Excalibur.Application** provides structured, maintainable application logic using MediatR. It introduces robust validation, logging, transaction handling, and metric tracking. By leveraging Excaliburâ€™s design patterns, developers can create scalable, maintainable applications. This package introduces a standardized approach for processing commands, queries, notifications, and jobs using MediatR, alongside validation, logging, transactions, and metrics tracking.

---

## 📦 Installation

To install the **Excalibur.Application** package, run:

```sh
dotnet add package Excalibur.Application
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.Application
```

---

## How Excalibur.Application Works With Other Excalibur Packages

### 1. Processing Requests With MediatR

- **Excalibur.Application** provides an abstraction for handling **commands and queries**.
- **Excalibur.A3** ensures that all operations go through proper **authorization controls**.
- **Excalibur.Core** provides foundational **domain-driven design (DDD) patterns**.

### 2. Security and Authorization

- **Excalibur.A3** manages user authentication and grants.
- **Excalibur.Application** enforces policies at the application level.
- **Permissions and policies** are checked before executing commands or queries.

### 3. Logging and Transactions

- **Excalibur.Application** wraps MediatR requests in **transactional scopes**.
- Logging integrates seamlessly with **Serilog and OpenTelemetry**.

---

## Key Features

### 1. MediatR-Based Request Handling

- Supports **Commands, Queries, Jobs, and Notifications**.
- Uses **pipeline behaviors** for logging, validation, and transactions.

### 2. Request Pipeline Behaviors

Pipeline behaviors enhance MediatR request processing by adding logging, validation, transactions, and metrics.

| Behavior                                   | Description                                               |
| ------------------------------------------ | --------------------------------------------------------- |
| `LoggingBehavior<TRequest, TResponse>`     | Logs request execution details.                           |
| `MetricsBehavior<TRequest, TResponse>`     | Tracks request counts, errors, and execution duration.    |
| `TransactionBehavior<TRequest, TResponse>` | Wraps requests in a **TransactionScope** for consistency. |
| `ValidationBehaviour<TRequest, TResponse>` | Uses **FluentValidation** to enforce request rules.       |

### 3. Request Types

| Request Type           | Description                                                                         |
| ---------------------- | ----------------------------------------------------------------------------------- |
| `CommandBase`          | Represents a command that modifies state (e.g., create, update, delete operations). |
| `QueryBase<TResponse>` | Represents a query that retrieves data.                                             |
| `NotificationBase`     | Represents an event notification (used with MediatRâ€™s publish-subscribe model).   |
| `JobBase`              | Represents a background job.                                                        |

### 4. Validation Support

- Uses **FluentValidation** to enforce request validation.

- Supports **multi-tenant validation**, **correlation ID validation**, and **transaction settings validation**.

- Includes `ActivityValidator<TRequest>`, `CorrelationValidator<TRequest>`, and `MultiTenantValidator<TRequest>`.

### 5. Message Publishing

- `IMessagePublisher` provides an interface for publishing messages.
- Can be implemented to integrate with **MediatR**, message brokers, or event-driven systems.

### 6. Activity Context

Provides context tracking for:

- **Tenant ID**
- **Correlation ID**
- **ETag support**
- **Database connection tracking**

#### Example: Accessing Context Data

```c#
var correlationId = activityContext.Get<Guid>("CorrelationId", Guid.Empty);
```

---

## Integration Guide

### Registering Application Services

Add Excalibur.Application services to **Program.cs**:

```c#
services.AddExcaliburApplicationServices(Assembly.GetExecutingAssembly());
```

> 🔗 **Note:** This will automatically register MediatR handlers, validation behaviors, and necessary pipeline components.

---

## Request Processing Workflow

### 2. Creating a Command

#### Define the Command

```c#
public class CreateUserCommand : CommandBase<Guid>
{
    public string Name { get; }

    public CreateUserCommand(string name, Guid correlationId) : base(correlationId)
    {
        Name = name;
    }
}
```

#### Handling the Command

```c#
public class CreateUserCommandHandler : IRequestHandler<CreateUserCommand, Guid>
{
    private readonly IUserRepository _userRepository;

    public CreateUserCommandHandler(IUserRepository userRepository)
    {
        _userRepository = userRepository;
    }

    public async Task<Guid> Handle(CreateUserCommand request, CancellationToken cancellationToken)
    {
        var user = new User { Id = Guid.NewGuid(), Name = request.Name };
        await _userRepository.AddAsync(user);
        return user.Id;
    }
}
```

#### Dispatching a Command Using MediatR

```c#
var result = await mediator.Send(new CreateUserCommand("John Doe", Guid.NewGuid()));
```

#### Applying FluentValidation to a Command

```c#
public class CreateUserValidator : AbstractValidator<CreateUserCommand>
{
  public CreateUserValidator()
  {
      RuleFor(x => x.Name).NotEmpty().WithMessage("User name cannot be empty.");
  }
}
```

### 3. Creating a Query

#### Define the Query

```c#
public class GetUserByIdQuery : QueryBase<UserDto>
{
    public Guid UserId { get; }
    public GetUserByIdQuery(Guid userId, Guid correlationId) : base(correlationId)
    {
        UserId = userId;
    }
}
```

#### Handling a Query

```c#
public class GetUserByIdQueryHandler : IRequestHandler<GetUserByIdQuery, UserDto>
{
    private readonly IUserRepository _repository;

    public GetUserByIdQueryHandler(IUserRepository repository)
    {
        _repository = repository;
    }

    public async Task<UserDto> Handle(GetUserByIdQuery request, CancellationToken cancellationToken)
    {
        var user = await _repository.GetByIdAsync(request.UserId);
        return new UserDto(user.Id, user.Name);
    }
}
```

### 4. Handling Notifications (Events)

#### Define the Notification

```c#
public class UserCreatedNotification : NotificationBase
{
    public Guid UserId { get; }

    public UserCreatedNotification(Guid userId, Guid correlationId) : base(correlationId)
    {
        UserId = userId;
    }
}
```

#### Handling Notifications with MediatR

```c#
public class UserCreatedHandler : INotificationHandler<UserCreatedNotification>
{
    public Task Handle(UserCreatedNotification notification, CancellationToken cancellationToken)
    {
        Console.WriteLine($"User created: {notification.UserId}");
        return Task.CompletedTask;
    }
}
```

### 5. Executing a Job

#### Define the Job

```c#
public class ProcessDataJob : JobBase
{
    public ProcessDataJob(Guid correlationId) : base(correlationId) { }
}
```

#### Handling a Job

```c#
public class ProcessDataJobHandler : JobHandlerBase<ProcessDataJob>
{
    public override async Task<JobResult> Handle(ProcessDataJob request, CancellationToken cancellationToken)
    {
        // Job processing logic here
        return JobResult.OperationSucceeded;
    }
}
```

## Summary

| Feature                        | Description                                                           |
| ------------------------------ | --------------------------------------------------------------------- |
| **MediatR Request Processing** | Handles **commands, queries, jobs, and notifications**.               |
| **Pipeline Behaviors**         | Provides **logging, metrics tracking, transactions, and validation**. |
| **Activity Tracking**          | Manages **multi-tenancy, correlation IDs, and transactions**.         |
| **Message Publishing**         | Supports **event-driven communication** with `IMessagePublisher`.     |
| **FluentValidation**           | Ensures **structured request validation**.                            |

## **Next Steps**

✅ **Install Excalibur.Application**

✅ **Define Commands, Queries, and Notifications**

✅ **Register services in** `**Program.cs**`

✅ **Use MediatR for request processing**

✅ **Leverage validation, logging, and transactions**

🎉 **With Excalibur. Application, you have a fully structured, secure, and event-driven application!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).

