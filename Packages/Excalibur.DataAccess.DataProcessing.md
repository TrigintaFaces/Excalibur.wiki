# Excalibur.DataAccess.DataProcessing

## Overview

**Excalibur.DataAccess.DataProcessing** provides a robust framework for **data processing** in .NET applications. This package allows you to **define processors and handlers**, execute **structured data tasks**, and ensure **ordered execution** with automatic **dependency injection registration**.

With this package, you can:

- **Efficiently process large datasets** in a structured manner.
- **Define and manage data tasks** using an orchestration manager.
- **Ensure ordered processing**—tasks are executed sequentially.
- **Batch process data records** to optimize performance.
- **Handle missing, invalid, or multiple processors gracefully**.
- **Automatically register processors and handlers** using dependency injection.
- **Leverage built-in exception handling** for robust error management.

### 📦 Installation

To install the **Excalibur.DataAccess.DataProcessing** package, run:

```sh
dotnet add package Excalibur.DataAccess.DataProcessing
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.DataAccess.DataProcessing
```

---

## How Excalibur.DataAccess.DataProcessing Works With Other Excalibur Packages

### 1. Data Processing and Security

- **Excalibur.DataAccess.DataProcessing** provides structured **batch processing workflows**.
- **Excalibur.A3** ensures **secure data processing** by enforcing **user permissions**.
- **Excalibur.Application** provides **request pipelines** that integrate with processors.

### 2. Event-Driven Processing

- **Data processors** are designed to work with **Excalibur.Data's outbox messaging**.
- **MediatR-based notifications** ensure seamless interaction between data and services.

---

## Features

### Task-Based Data Processing

- Register and execute **custom data processing tasks**.
- **Ensure proper error handling** using custom exceptions.

### Batch Processing Support

- **Process large datasets** in batches using `BatchedDataProcessor<TRecord>`.
- **Fetch and queue records asynchronously**.

### Stateful Data Processing

- Uses **orchestration manager** to track processed records.
- Ensures **graceful retries** and **error handling**.

### Ordered Execution

- Uses `OrderedEventProcessor` to **process tasks sequentially**.
- Ensures **data integrity and ordered execution**.

- **Handles multiple data tasks concurrently** (while ensuring order per task).

### Performance Optimization

- Supports **configurable batch sizes and queues**.
- **Optimized task execution** while maintaining order.

### Dependency Injection Support

- **Register data processors & handlers dynamically by calling `AddDataProcessing()`**.
- **Resolve data processors at runtime**.
- No manual registration needed—just **define your processors and handlers**.

---

## Integration Guide

### 1.Configure Data Processing Settings

In `appsettings.json`, add the following configuration:

```json
{
  "DataProcessing": {
    "TableName": "DataProcessor.DataTaskRequests",
    "DispatcherTimeoutMilliseconds": 60000,
    "MaxAttempts": 3,
    "QueueSize": 500,
    "ProducerBatchSize": 50,
    "ConsumerBatchSize": 100
  }
}
```

🔹 *Modify these values to match your processing requirements.*

---

### 2. Add Processors and Handlers

### Defining a Custom Data Processor

To create a custom **data processor**, implement `BatchedDataProcessor<TRecord>`:

```c#
using Excalibur.DataAccess.DataProcessing;

public class UserProcessor : BatchedDataProcessor<UserRecord>
{
    public UserProcessor(
        IHostApplicationLifetime appLifetime,
        IOptions<DataProcessingConfiguration> config,
        IServiceProvider serviceProvider,
        ILogger<UserProcessor> logger)
        : base(appLifetime, config, serviceProvider, logger) { }

    protected override async Task<IEnumerable<UserRecord>> FetchBatchAsync(
        long skip, int batchSize, CancellationToken cancellationToken)
    {
        // Fetch user records from database
        return await Task.FromResult(new List<UserRecord> { new UserRecord("John Doe") });
    }
}
```

🔹 *Efficiently fetches records in batches for processing.*

---

### Implementing a Record Handler

A **record handler** processes individual records from the batch.

```c#
using Excalibur.DataAccess.DataProcessing;
using System.Threading;
using System.Threading.Tasks;

public class UserHandler : IRecordHandler<User>
{
    public async Task HandleAsync(User user, CancellationToken cancellationToken)
    {
        Console.WriteLine($"Processing User: {user.Id}");
        // Perform processing logic here
        await Task.CompletedTask;
    }
}
```

🔹 *Automatically resolves handlers using **dependency injection** — no manual wiring required!*

### 3. Register Data Processing Services

#### For `Program.cs` Setup

```c#
using Excalibur.DataAccess.DataProcessing;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);

// Register Data Processing services
builder.Services.AddDataProcessing<ProcessorDb, SourceDb>(
    builder.Configuration, "DataProcessing", typeof(UserProcessor).Assembly);

var app = builder.Build();
await app.RunAsync();
```

🔹 **Automatically discovers and registers data processors**.

#### For `Startup.cs` Setup

Modify `ConfigureServices()` to register services:

```c#
public void ConfigureServices(IServiceCollection services)
{
    services.AddDataProcessing<DataProcessorDb, DataToProcessDb>(
        Configuration, "DataProcessing", typeof(UserProcessor).Assembly);

    services.AddControllers();
}
```

🔹 **Ensures processors are correctly registered during startup.**

---

### 4. Using Data Processing Services

#### Adding a New Data Task

```c#
await dataOrchestrationManager.AddDataTaskForRecordType("User");
```

🔹 **Schedules a new data processing task for the `User` record type.**

#### Processing a Data Task

```c#
var dataOrchestrationManager = serviceProvider.GetRequiredService<IDataOrchestrationManager>();
await dataOrchestrationManager.ProcessDataTasks();
```

🔹 **Automatically executes all pending data tasks in order.**

---

## Best Practices

✔ **Use `AddDataProcessing()`** to automatically discover processors and handlers.

✔ **Use `BatchedDataProcessor<T>`** for efficient batch processing.

✔ **Implement `IRecordHandler<T>`** to define how each record is handled.

✔ **Keep handlers lightweight** to prevent bottlenecks.

✔ **Configure batch sizes** for optimal performance.

---

## Summary

| **Feature**                | **Description**                                         |
| -------------------------- | ------------------------------------------------------- |
| **Task-Based Processing**  | Handles structured data processing tasks.               |
| **Batch Processing**       | Processes large datasets efficiently.                   |
| **Data Orchestration**     | Manages and executes data processing tasks dynamically. |
| **Ordered Processing**     | Ensures tasks are executed sequentially.                |
| **Dependency Injection**   | Registers and resolves data processors dynamically.     |
| **Automatic Registration** | Registers processors and handlers automatically.        |
| **Optimized Performance**  | Supports configurable batch sizes and execution speeds. |
| **Flexible Architecture**  | Easily define custom processors and handlers.           |
| **State Management**       | Keeps track of processing progress.                     |

---

## Next Steps

✅ **Install Excalibur.DataAccess.DataProcessing**.

✅ **Configure data processing settings** in `appsettings.json`.

✅ **Define processors & handlers to process data**.

✅ **Register data processing services** in `Startup.cs` or `Program.cs`.

✅ **Run your application and start processing records!**

🎉 **Get started with Excalibur.DataAccess.DataProcessing today!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
