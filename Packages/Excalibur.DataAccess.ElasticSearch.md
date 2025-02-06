# Excalibur.DataAccess.ElasticSearch

## Overview

**Excalibur.DataAccess.ElasticSearch** provides seamless **Elasticsearch integration** for .NET applications by providing a structured and efficient way to interact with **Elasticsearch**. It enables robust **indexing, querying, updating, and deleting of documents**, ensuring efficient data management with minimal configuration.

With this package, you can:

- **Easily manage document operations** (`Add`, `Update`, `Delete`, `Search`).
- **Ensure index existence** before performing any operations.
- **Implement structured repositories** for Elasticsearch documents.
- **Leverage Dependency Injection** for repository and index initialization.

### 📦 Installation

To install the **Excalibur.DataAccess.ElasticSearch** package, run:

```sh
dotnet add package Excalibur.DataAccess.ElasticSearch
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.DataAccess.ElasticSearch
```

---

## How Excalibur.DataAccess.ElasticSearch Works With Other Excalibur Packages

### 1. Data Storage and Authorization

- **Excalibur.DataAccess.ElasticSearch** enables **structured Elasticsearch interactions**.
- **Excalibur.A3** ensures **only authorized users** can query or modify indices.
- **Excalibur.Data** enables **outbox messaging** for event-driven updates.

---

## Features

### Index Initialization

- Ensure **Elasticsearch indexes exist** before processing data.
- Implements `IInitializeElasticIndex` to allow seamless initialization.
- When implementing a repository, **you must provide index initialization logic**.
- The index is created **only if it does not already exist** at startup.
- Invoked using **`InitializeElasticsearchIndexesAsync()`**.

### Elasticsearch Repository Support

- Manage **documents** with CRUD operations (`GetById`, `AddOrUpdate`, `Delete`, `Search`).
- Provides a **base repository (**`ElasticRepositoryBase<TDocument>`**)** to manage document operations.
- Built-in support for **bulk operations**.
- Handles Elasticsearch API errors **gracefully**.

### Exception Handling

- Custom exceptions for **indexing, searching, updating, deleting, and retrieving** documents.
- Includes **detailed API call logs** for debugging.

### Dependency Injection Support

- Register **Elasticsearch services** with `.AddElasticsearchServices()`.
- Easily integrate **repositories** via `.AddRepository<TInterface, TImplementation>()`.

## Integration Guide

### 1.Configure Elasticsearch Settings

In `appsettings.json`, add the following configuration:

```json
{
  "ElasticSearch": {
    "Url": "http://localhost:9200",
    "Username": "elastic",
    "Password": "changeme",
    "ApiKey": null,
    "CertificateFingerprint": null
  }
}
```

🔹 *Modify these values to match your Elasticsearch setup.*

### 2. Implement an Elasticsearch Repository

To interact with Elasticsearch, create a repository that extends `ElasticRepositoryBase<TDocument>`.

```c#
using Excalibur.DataAccess.ElasticSearch;
using System.Threading;
using System.Threading.Tasks;
using Elastic.Clients.Elasticsearch;

public class UserRepository : ElasticRepositoryBase<UserDocument>
{
    public UserRepository(ElasticsearchClient client)
        : base(client, "users-index") { }

    public override async Task InitializeIndexAsync(CancellationToken cancellationToken = default)
    {
        var createIndexRequest = new CreateIndexRequest("users-index")
        {
            Settings = new IndexSettings { NumberOfShards = 1, NumberOfReplicas = 1 }
        };
        await InitializeIndexAsync(createIndexRequest, cancellationToken);
    }
}
```

🔹 *Ensures the `users-index` exists during startup before processing documents.*

### 3. Register Elasticsearch Services & Repositories

#### For** `Program.cs` Setup

```c#
using Excalibur.DataAccess.ElasticSearch;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);

// Register Elasticsearch services
builder.Services.AddElasticsearchServices(
    builder.Configuration,
    registry: services =>
    {
        services.AddRepository<IUserRepository, UserRepository>();
    });

var app = builder.Build();

// Initialize Elasticsearch indexes
await app.InitializeElasticsearchIndexesAsync();

await app.RunAsync();
```

🔹 **Automatically initializes the `users-index` before the app starts.**

#### For `Startup.cs` Setup

If your project is using `Startup.cs`, follow these steps:

Modify `ConfigureServices()` to register Elasticsearch services and repositories:

```c#
using Excalibur.DataAccess.ElasticSearch;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

public void ConfigureServices(IServiceCollection services)
{
    services.AddElasticsearchServices(
        Configuration,
        registry: serviceCollection =>
        {
            serviceCollection.AddRepository<IUserRepository, UserRepository>();
        });

    services.AddControllers();
}
```

------

Modify `Configure()` to **initialize indices at application startup**:

```c#
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }
    else
    {
        app.UseExceptionHandler("/Home/Error");
        app.UseHsts();
    }

    app.UseHttpsRedirection();
    app.UseStaticFiles();
    app.UseRouting();
    app.UseAuthorization();

    // Initialize Elasticsearch Indexes
    app.UseElasticsearchIndexInitialization();

    app.UseEndpoints(endpoints =>
    {
        endpoints.MapControllers();
    });
}
```

🔹 *Ensures indices exist before processing any requests.*

### 4.**Using Repository CRUD Methods

**Retrieve and use the repository:**

```c#
using Microsoft.Extensions.DependencyInjection;

var userRepository = serviceProvider.GetRequiredService<IUserRepository>();
```

🔹 *Easily interact with documents* through your repository! 🚀

#### Adding or Updating a Document

```c#
await userRepository.AddOrUpdateAsync("123", new UserDocument { Id = "123", Name = "John Doe" });
```

🔹 *Creates or updates the document in Elasticsearch.*

#### Retrieving a Document by ID

```c#
var user = await userRepository.GetByIdAsync("123");
```

🔹 *Fetches a document from Elasticsearch by its ID.*

#### Deleting a Document

```c#
bool deleted = await userRepository.RemoveAsync("123");
```

🔹 *Deletes a document from Elasticsearch.*

#### Executing a Search Query

```c#
var searchResponse = await userRepository.SearchAsync(new SearchRequest<UserDocument>
{
    Query = new MatchQuery { Field = "name", Query = "John" },
    Size = 10
});
```

🔹 *Performs a full-text search on the `name` field for documents containing "John".*

#### Bulk Add or Update

```c#
var users = new List<UserDocument>
{
    new() { Id = "124", Name = "Jane Doe" },
    new() { Id = "125", Name = "Alice Smith" }
};

await userRepository.BulkAddOrUpdateAsync(users);
```

🔹 *Efficiently adds or updates multiple documents in bulk.*

## Understanding `InitializeElasticsearchIndexesAsync`

When calling:

```c#
await app.InitializeElasticsearchIndexesAsync();
```

- **This method retrieves all registered repositories** that implement `IInitializeElasticIndex`.
- **Each repository's `InitializeIndexAsync()` method is executed**.
- **Indices are created only if they do not already exist.**
- This happens **once at startup** to avoid unnecessary re-initialization.

🔹 *Ensures indices are ready before application logic executes.*

## Best Practices

✔ **Always implement `InitializeIndexAsync()`** in repository classes.

✔ **Call `InitializeElasticsearchIndexesAsync()`** during app startup.

✔ **Use dependency injection** to manage repositories cleanly.

✔ **Configure Elasticsearch settings in `appsettings.json`**.

✔ **Handle API exceptions gracefully** with built-in exception handling.

## Summary

| **Feature**                  | **Description**                                          |
| ---------------------------- | -------------------------------------------------------- |
| **Elasticsearch Repository** | Base class for structured document operations.           |
| **Exception Handling**       | Provides detailed exceptions for API failures.           |
| **Dependency Injection**     | Registers Elasticsearch services & repositories.         |
| **Index Initialization**     | Ensures indices exist before application logic executes. |

## Next Steps

✅ **Install Excalibur.DataAccess.ElasticSearch**.

✅ **Configure Elasticsearch settings** in `appsettings.json`.

✅ **Implement an `ElasticRepositoryBase<TDocument>` repository**.

✅ **Register repositories in `Program.cs`**.

✅ **Call `InitializeElasticsearchIndexesAsync()` to ensure index readiness**.

✅ **Start indexing, searching, updating, and deleting documents**.

🎉 **Get started with Excalibur.DataAccess.ElasticSearch in ypur .NET project today!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
