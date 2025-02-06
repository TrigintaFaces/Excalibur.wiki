# Excalibur.DataAccess.SqlServer.Cdc

## Overview

**Excalibur.DataAccess.SqlServer.Cdc** extends **Excalibur.DataAccess.SqlServer** by providing **Change Data Capture (CDC) support** for SQL Server. It provides **a simple and powerful way** to process SQL Server **Change Data Capture (CDC) events** with **minimal configuration**. This package allows applications to **track, process, and respond** to database changes efficiently.

This library **automatically detects database changes**, queues them for **efficient processing**, and **routes them to table-specific handlers**—with just a few lines of code!

With **CDC support**, you can:

- **Track inserts, updates, and deletes** in SQL Server tables.
- **Process data changes asynchronously** and invoke handlers automatically.
- **Maintain CDC processing state** using log sequence numbers (LSNs).
- **Improved performance** with **batched event processing**.
- **Integrate CDC into .NET applications** using **dependency injection (DI)**.

### 📦 Installation

To install the **Excalibur.DataAccess.SqlServer.Cdc** package, run:

```sh
dotnet add package Excalibur.DataAccess.SqlServer.Cdc
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.DataAccess.SqlServer.Cdc
```

---

## How Excalibur.DataAccess.SqlServer.Cdc Works With Other Excalibur Packages

### 1. Event-Driven CDC Processing with Excalibur.Data

- **Outbox pattern integration** ensures CDC events are **persisted and published reliably**.
- **MediatR handlers process and dispatch CDC messages asynchronously**.

### 2. Business Logic Handling with Excalibur.Application

- **CDC messages trigger MediatR commands or queries** for **business rule enforcement**.
- **Transactional workflows ensure changes are processed in a structured and maintainable manner**.

---

## Features

### Change Data Capture (CDC) Processing

- Track database row changes using **log sequence numbers (LSNs)**.
- Detect **insert, update, and delete operations**.
- Retrieve **before & after values** for updates.

### Asynchronous CDC Processing

- Process CDC changes **in parallel**.
- Queue and batch **CDC events** for **high-performance processing**.

### CDC Processing State Management

- **Persist last processed LSNs** to track progress.
- **Automatically resume processing** after restarts.

### Dependency Injection Support

- **Register CDC processors & handlers** using DI.
- **Resolve handlers dynamically** for **table-specific** processing.

---

## Why Use This Library?

✅ **Auto-detects inserts, updates, and deletes** in CDC-enabled SQL Server tables.

✅ **No complex setup—just register handlers, and you're done!**

✅ **Processes CDC data asynchronously** for maximum performance.

✅ **Groups changes into `DataChangeEvent` objects** for easy handling.

✅ **Calls the appropriate `IDataChangeHandler`** for each table.

✅ **Uses dependency injection to manage handlers dynamically.**

✅ **Keeps track of processed events** and **resumes automatically** after restarts.

✅ **Integrates seamlessly with .NET Dependency Injection (DI).**

---

## Why Use `DataChangeEventProcessor` ?

| Feature                                    | `DataChangeEventProcessor` |
| ------------------------------------------ | -------------------------- |
| **Automatically maps changes to handlers** | ✅ Yes                      |
| **Minimal configuration required**         | ✅ Yes                      |
| **Handles batched processing**             | ✅ Yes                      |
| **Automatically tracks CDC state**         | ✅ Yes                      |

**Use `DataChangeEventProcessor` if you just want to handle CDC events with minimal effort!**
**Use `CdcProcessor` if you need lower-level control over event processing.**

---

## Integration Guide

### 1.Enable CDC in SQL Server

Run these commands to enable **Change Data Capture (CDC)** for your table:

```sql
EXEC sys.sp_cdc_enable_db;
EXEC sys.sp_cdc_enable_table
    @source_schema = 'dbo',
    @source_name = 'Users',
    @role_name = 'cdc_admin';
```

🔹 *This tells SQL Server to track changes for the `Users` table.*

---

### 2. Create a DataChangeEvent Handler

With **this library, handling database changes is as easy as implementing one method**:

```c#
using Excalibur.DataAccess.SqlServer.Cdc;

public class UserTableChangeHandler : IDataChangeHandler
{
    public string[] TableNames => [ "dbo.Users" ];

    public async Task Handle(DataChangeEvent changeEvent, CancellationToken cancellationToken)
    {
        foreach (var change in changeEvent.Changes)
        {
            Console.WriteLine($"Column '{change.ColumnName}' changed: {change.OldValue} → {change.NewValue}");
        }

        await Task.CompletedTask;
    }
}
```

🔹 *Automatically triggers when **CDC detects changes** in the `Users` table.*

✅ **Handles inserts, updates, and deletes!**

✅ **Only needs a few lines of code!**

---

### 3. Register & Start Processing Events

No need to manually track LSNs or handle batching—the **DataChangeEventProcessor** does it for you!

```c#
using Microsoft.Extensions.DependencyInjection;
using Excalibur.DataAccess.SqlServer.Cdc;

var services = new ServiceCollection();

// Register the CDC Processor & Handlers
services.AddCdcProcessor(typeof(UserTableChangeHandler).Assembly);

// Build the service provider
var serviceProvider = services.BuildServiceProvider();

// Start processing CDC changes
var processor = serviceProvider.GetRequiredService<IDataChangeEventProcessor>();
await processor.ProcessCdcChangesAsync(CancellationToken.None);
```

🔹 *Registers **CDC handlers** dynamically via **dependency injection** (DI).*

**And thatâ€™s it!** Now your application will **automatically detect and process database changes** without extra setup!

---

## Advanced Configuration

By default, **CDC processing resumes automatically** after restarts.
If you need custom settings, modify `DatabaseConfig`:

```c#
var dbConfig = new DatabaseConfig
{
    DatabaseName = "MyDatabase",
    DatabaseConnectionIdentifier = "MainDb",
    CaptureInstances = new[] { "dbo.Users" },
    ConsumerBatchSize = 50 // Process 50 events at a time
};
```

---

## Retrieve the last processed CDC position

```c#
using Excalibur.DataAccess.SqlServer.Cdc;

var cdcStateStore = new CdcStateStore(sqlConnection);
var lastState = await cdcStateStore.GetLastProcessedPositionAsync("MyDatabaseConnection", "MyDatabase", CancellationToken.None);
```

🔹 *Tracks the **last processed LSN & sequence number** to resume CDC processing efficiently.*

---

## Best Practices

✔ **Enable CDC in SQL Server** before using this package.

✔ **Use `ProcessCdcChangesAsync()`** to consume CDC changes asynchronously.

✔ **Store & track LSNs** to prevent duplicate processing.

✔ **Register handlers via DI** to ensure proper resolution.

---

## Summary

| **Feature**                      | **Description**                                                                               |
| -------------------------------- | --------------------------------------------------------------------------------------------- |
| **CDC Processing**               | Tracks database inserts, updates, and deletes.                                                |
| **Dependency Injection Support** | Registers CDC handlers dynamically.                                                           |
| **Table-Specific Handlers**      | Routes changes to **per-table handlers**. No manual tracking—just write a handler!            |
| **Automatic CDC Processing**     | Tracks database inserts, updates, and deletes.                                                |
| **Efficient Batching**           | Queues CDC events for high-performance processing with event queuing.                         |
| **Minimal Configuration**        | Register & start processing in just 3 steps!                                                  |
| **Full LSN Tracking**            | Automatically keeps track of processed changes and stores last processed log sequence number. |

---

## Next Steps

✅ **Enable CDC in your SQL Server database.**

✅ **Register your CDC event handlers.**

✅ **Install & configure `CdcProcessor` to track database changes.**

✅ **Implement & register CDC handlers for your tables.**

✅ **Start processing events with `DataChangeEventProcessor`.**

🎉 **With just a few lines of code, you can start processing CDC events in SQL Server!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
