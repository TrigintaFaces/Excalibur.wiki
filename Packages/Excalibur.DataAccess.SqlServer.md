# Excalibur.DataAccess.SqlServer

## Overview

**Excalibur.DataAccess.SqlServer** extends **Excalibur.DataAccess** by providing **SQL Server-specific** database utilities, including:

- **SQL Connection Management** (via `SqlConnection` & `SqlDb`)
- **Health Checks** for SQL Server
- **Dependency Injection Extensions** (for `IServiceCollection` & `IServiceProvider`)
- **Dapper Custom Type Handlers**

This package simplifies **database connectivity** and **ensures robust error handling**, making it easy to work with **SQL Server** in Excalibur-based applications.

### 📦 Installation

To install the **Excalibur.DataAccess.SqlServer** package, run:

```sh
dotnet add package Excalibur.DataAccess.SqlServer
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.DataAccess.SqlServer
```

---

## How Excalibur.DataAccess.SqlServer Works With Other Excalibur Packages

### 1. Structured Data Management with Excalibur.Data

- **Utilizes repository patterns** for data consistency and reusability.
- **Supports the outbox pattern** for event-driven, transactional data handling.

### 2. Business Logic Handling with Excalibur.Application

- **Triggers MediatR-based workflows** from SQL query results.
- **Executes structured command and query handlers** for business logic enforcement.

---

## Features

### SQL Connection Management

- Retrieve an **open `SqlConnection`** using configuration settings.
- Manage SQL database instances with **`SqlDb`** abstraction.

### SQL Health Checks

- Easily add **SQL Server health checks** to **ASP.NET Core health monitoring**.

### Dependency Injection Support

- **Register SQL services** & configure **Dapper type handlers** in **`IServiceCollection`**.
- **Resolve connections dynamically** via **`IServiceProvider`**.

### Dapper Type Handlers

- **Pre-configured type handlers** for `DateOnly`, `TimeOnly`, `Money`, and more.
- Ability to **register additional custom handlers**.

---

## Integration Guide

### 1.Retrieve & Use a SQL Connection

Get an **open `SqlConnection`** from **`IConfiguration`**:

Modify `appsettings.json` to configure the SQL Server connection:

```json
{
    "ConnectionStrings": {
        "DefaultConnection": "Server=myServer;Database=myDB;User Id=myUser;Password=myPass;"
    }
}
```

```c#
using Excalibur.DataAccess.SqlServer;
using Microsoft.Extensions.Configuration;

IConfiguration config = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json")
    .Build();

using SqlConnection connection = config.GetSqlConnection("DefaultConnection");
```

🔹 *Ensures a **valid and open** connection based on the configured connection string.*

---

### 2. Manage SQL Database Connections

Use `SqlDb` for **database connection abstraction**:

```c#
using Excalibur.DataAccess.SqlServer;

var sqlDbFactory = config.GetSqlDb("DefaultConnection");
using var sqlDb = sqlDbFactory(); // Creates a new SqlDb instance

sqlDb.Open();
```

🔹 *Encapsulates **connection handling**, reducing boilerplate code.*

---

### 3. SQL Health Checks for ASP.NET Core

#### Register a SQL Server health check

```c#
using Excalibur.DataAccess.SqlServer;
using Microsoft.Extensions.Diagnostics.HealthChecks;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHealthChecks()
    .AddSqlHealthCheck(builder.Configuration, "DefaultConnection", TimeSpan.FromSeconds(5));
```

🔹 *Monitors **database availability** & prevents downtime.*

---

### 4. Register SQL Services & Configure Dapper

#### Enable SQL services & custom Dapper handlers

```c#
using Excalibur.DataAccess.SqlServer;
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddExcaliburSqlServices();
```

🔹 *Automatically registers built-in **Dapper type handlers** for seamless ORM integration.*

---

### 5. Retrieve a Connection via Dependency Injection

Retrieve an **open connection** using `IServiceProvider`:

```c#
using Excalibur.DataAccess.SqlServer;
using Microsoft.Extensions.DependencyInjection;

var serviceProvider = services.BuildServiceProvider();
using SqlConnection connection = serviceProvider.BuildConnection("DefaultConnection");
```

🔹 *Supports **IoC and DI patterns** for testability & flexibility.*

---

## Best Practices

✔ **Use `GetSqlConnection()`** to ensure connections are **opened and managed properly**.

✔ **Wrap `SqlDb` in a `using` statement** to **prevent connection leaks**.

✔ **Register health checks** in ASP.NET Core to monitor **database health**.

✔ **Leverage `IServiceProvider` for dependency injection** to avoid **hardcoded connections**.

✔ **Extend Dapper with custom type handlers** for improved **data conversion**.

---

## Summary

| **Feature**                        | **Description**                                           |
| ---------------------------------- | --------------------------------------------------------- |
| **SQL Connection Management**      | Retrieves & manages `SqlConnection` instances.            |
| **SQL Database Wrapper (`SqlDb`)** | Abstracts `IDbConnection` for improved usability.         |
| **Health Checks**                  | Monitors SQL Server health in ASP.NET Core.               |
| **Dependency Injection**           | Registers SQL services & allows DI-based retrieval.       |
| **Dapper Type Handlers**           | Preconfigured type handlers for `DateOnly`, `Money`, etc. |

---

## Next Steps

✅ Install **Excalibur.DataAccess.SqlServer**.

✅ Use **`GetSqlConnection()`** for managing connections.

✅ Register **SQL health checks** in **ASP.NET Core**.

✅ Implement **Dapper type handlers** for custom data types.

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
