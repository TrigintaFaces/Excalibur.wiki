# Excalibur.DataAccess

## Overview

**Excalibur.DataAccess** is a lightweight, high-performance **data access layer** built on top of `Excalibur.Core`. It provides **batch processing, data request handling, connection management, event processing, and in-memory queuing** to efficiently interact with relational databases such as **PostgreSQL and SQL Server**.

### Key Features

✅ **Batch Enumeration** - Fetch records in **batches asynchronously** with dynamic batch size adjustments.

✅ **Data Request Handling** - Define **structured queries** using `DataRequest<TModel>`.

✅ **Database Connection Management** - `Db` class manages **connection lifecycle** safely.

✅ **In-Memory Queues** - `InMemoryDataQueue<TRecord>` supports **bounded** data queues.

✅ **Ordered Event Processing** - `OrderedEventProcessor` ensures **sequential execution**.

✅ **Database-Specific Timeout Configurations** - Centralized timeout management for database queries.

### 📦 Installation

To install the **Excalibur.DataAccess** package, run:

```sh
dotnet add package Excalibur.DataAccess
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.DataAccess
```

---

## How Excalibur.DataAccess Works With Other Excalibur Packages

### 1. Data Security and Authorization

- **Excalibur.DataAccess** ensures structured SQL execution and **repository-based** data management.
- **Excalibur.A3** enforces **fine-grained access control policies** for queries and transactions.
- **Excalibur.Application** integrates **MediatR-based data requests** for structured execution flows.

### 2. Event-Driven Data Handling

- **Works with Excalibur.Data's outbox pattern** for reliable and asynchronous event-driven processing.
- **Structured data queries are exposed to Excalibur.Application for business logic execution.**

---

## Features

### Batch Processing

Efficient **batch enumeration** with dynamic batch size adjustment based on success/error rates.

### Database Request Abstraction

Use `DataRequest<TModel>` to encapsulate database queries **with predefined parameters**.

### Connection Handling

`Db` provides **lifecycle management** for `IDbConnection`, ensuring safe opening/closing.

### In-Memory Queuing

Process high-volume records in a **thread-safe, bounded queue** using `InMemoryDataQueue<TRecord>`.

### Event Processing

`OrderedEventProcessor` ensures **strict event ordering**.

### Timeout Management

`DbTimeouts` provides **standardized timeout settings** for **short, long, and extra-long operations**.

---

## Integration Guide

### 1.Fetching Data in Batches

Use **batch enumeration** to efficiently **process large datasets** in chunks.

#### Define a Batch Fetching Function

```c#
async Task<IEnumerable<User>> FetchUserBatch(CancellationToken cancellationToken)
{
    // Fetch users from database
    var request = new GetUsersRequest(cancellationToken);
    return await dbConnection.ResolveAsync(request);
}
```

#### Enumerate Batches Asynchronously

```c#
var batchEnumerator = new BatchEnumerator<User>(FetchUserBatch, batchSize: 100);

await foreach (var user in batchEnumerator.FetchAllAsync(complete: 0))
{
    Console.WriteLine($"Processing User: {user.Id}");
}
```

🔹 *Optimizes memory usage & prevents loading entire datasets into memory.*

---

### 2. Executing Database Requests with DataRequest

The **DataRequest<TModel>** class is a powerful abstraction that encapsulates **database queries** in a structured, reusable, and **testable** manner.

Instead of writing **inline SQL queries** scattered throughout your codebase, you can encapsulate them within **self-contained request objects** that define:

- The **SQL query**
- Any **parameters**
- The **execution strategy** (`ResolveAsync`)

---

### Why Use DataRequest?

✅ **Improves Testability** - Queries can be **mocked and unit tested** without an actual database.

✅ **Encapsulates SQL Logic** - Eliminates scattered raw queries and **centralizes query logic**.

✅ **Enhances Maintainability** - Query modifications **donâ€™t require codebase-wide changes**.

✅ **Encourages Reusability** - Queries can be **shared** across multiple services.

### Creating a Structured Data Request

The following example demonstrates how to **insert** a record into the database using **DataRequest<int>**.

```c#
public class CreateActivityGroupRequest : DataRequest<int>
{
 public CreateActivityGroupRequest(string? tenantId, string name, string activityName, CancellationToken cancellationToken)
 {
  const string CommandText = """
                             INSERT INTO authz.activity_group (
                               tenant_id,
                               name,
                               activity_name
                             ) VALUES (
                               @TenantId,
                               @ActivityGroupName,
                               @ActivityName
                             );
                             """;

  // Define the SQL command and parameters
  Command = CreateCommand(
   CommandText,
   new DynamicParameters(new { TenantId = tenantId, ActivityGroupName = name, ActivityName = activityName }),
   commandTimeout: DbTimeouts.RegularTimeoutSeconds,
   cancellationToken: cancellationToken);

  // Define how the query should be executed
  ResolveAsync = async connection => await connection.ExecuteAsync(Command).ConfigureAwait(false);
 }
}
```

---

### Executing a Data Request

Once defined, the **CreateActivityGroupRequest** can be used within a service to execute the query.

```c#
public async Task<int> CreateActivityGroupAsync(string tenantId, string name, string activityName, IDbConnection dbConnection, CancellationToken cancellationToken)
{
    var request = new CreateActivityGroupRequest(tenantId, name, activityName, cancellationToken);
    return await dbConnection.ResolveAsync(request);
}
```

---

### Improved Testability

One of the biggest benefits of **DataRequest<TModel>** is **testability**. Since the query logic is encapsulated within a **request object**, it becomes **easy to mock and unit test**.

#### Unit Test Without a Real Database

Instead of requiring a real database connection, you can **mock** the execution of the request:

```c#
[Fact]
public async Task CreateActivityGroupRequest_ShouldExecuteCorrectCommand()
{
    // Arrange
    var mockDbConnection = A.Fake<IDbConnection>();
    var request = new CreateActivityGroupRequest("tenant123", "Admin Group", "ManageUsers", CancellationToken.None);

    // Capture the request execution
    CreateActivityGroupRequest? capturedRequest = null;

    A.CallTo(() => mockDbConnection.ResolveAsync(A<CreateActivityGroupRequest>.That.Matches(req =>
        {
            capturedRequest = req;
            return req.Command.CommandText.Contains("INSERT INTO authz.activity_group");
        })))
     .Returns(1);

    // Act
    var result = await mockDbConnection.ResolveAsync(request);

    // Assert
    result.Should().Be(1);

    // Ensure the captured request is correct
    capturedRequest.Should().NotBeNull();
    capturedRequest!.Command.Parameters.Should().NotBeNull();

    var parameters = capturedRequest.Command.Parameters as DynamicParameters;
    parameters.Should().NotBeNull();

    parameters!.Get<string>("TenantId").Should().Be("tenant123");
    parameters!.Get<string>("ActivityGroupName").Should().Be("Admin Group");
    parameters!.Get<string>("ActivityName").Should().Be("ManageUsers");
}
```

✅ **No real database needed** - The query logic is isolated in `DataRequest<TModel>`.

✅ **Ensures correctness** - You can verify **query execution without hitting the DB**.

✅ **Prevents flaky tests** - No dependency on **network, database state, or external factors**.

---

### Other Use Cases

Besides **inserts**, `DataRequest<TModel>` can also be used for **updates, deletes, and selects**.

#### Fetching a Single Record

```c#
public class GetUserByIdRequest : DataRequest<User>
{
    public GetUserByIdRequest(Guid userId)
    {
        Command = new CommandDefinition(
            "SELECT * FROM Users WHERE Id = @UserId",
            new { UserId = userId }
        );

        ResolveAsync = async connection => await connection.QueryFirstOrDefaultAsync<User>(Command);
    }
}
```

#### Updating Records

```c#
public class UpdateUserEmailRequest : DataRequest<int>
{
    public UpdateUserEmailRequest(Guid userId, string email)
    {
        Command = new CommandDefinition(
            "UPDATE Users SET Email = @Email WHERE Id = @UserId",
            new { UserId = userId, Email = email }
        );

        ResolveAsync = async connection => await connection.ExecuteAsync(Command);
    }
}
```

🔹 *Encapsulates query logic, promotes reuse, and improves testability.*

---

### 3. Managing Database Connections

Use `Db` to **ensure proper connection management**.

#### Define a Database Connection Class

```c#
public class MyDatabase : Db
{
    public MyDatabase(IDbConnection connection) : base(connection) { }
}
```

#### Open & Close Connection

```c#
var db = new MyDatabase(new SqlConnection("YourConnectionString"));

db.Open();
Console.WriteLine("Database connection opened.");
db.Close();
Console.WriteLine("Database connection closed.");
```

🔹 *Ensures safe database connection handling & prevents leaks.*

---

### 4. Handling In-Memory Queues

Use `InMemoryDataQueue<TRecord>` for **asynchronous data processing**.

#### Create a Queue and Enqueue Data

```c#
var queue = new InMemoryDataQueue<User>(capacity: 100);

await queue.EnqueueAsync(new User { Id = Guid.NewGuid(), Name = "John Doe" });
Console.WriteLine("User added to queue.");
```

#### Process Data from Queue

```c#
await foreach (var user in queue.DequeueAllAsync())
{
    Console.WriteLine($"Processing user: {user.Name}");
}
```

🔹 *Efficient for high-volume, memory-constrained data processing.*

---

### 5. Processing Events in Order

Use `OrderedEventProcessor` for **sequential event handling**.

#### Process a Collection of Events

```c#
var processor = new OrderedEventProcessor();
await processor.ProcessEventsAsync(events, async (evt) =>
{
    Console.WriteLine($"Processing Event: {evt}");
    await Task.Delay(100); // Simulate processing
});
```

🔹 *Ensures that events are processed **in the exact order** they arrive.*

---

### 6. Implementing Timeout Policies

Use `DbTimeouts` for **consistent timeout settings**.

```c#
CommandDefinition cmd = new CommandDefinition(
    "SELECT * FROM Orders",
    commandTimeout: DbTimeouts.RegularTimeoutSeconds
);
```

🔹 *Prevents queries from **hanging indefinitely** due to slow database operations.*

---

## Best Practices

✔ **Use `BatchEnumerator<T>`** for large datasets to **reduce memory footprint**.

✔ **Use `DataRequest<TModel>`** for structured query encapsulation.

✔ **Ensure `Db` handles connections properly** - always **open before use & close after completion**.

✔ **Process events sequentially** using `OrderedEventProcessor` to **avoid race conditions**.

✔ **Implement queue-based processing** with `InMemoryDataQueue<TRecord>` for **scalable workflows**.

✔ **Use `DbTimeouts`** to prevent long-running queries from **blocking resources indefinitely**.

---

## Summary

| Feature                    | Description                                                                                     |
| -------------------------- | ----------------------------------------------------------------------------------------------- |
| **Batch Enumeration**      | Process large datasets efficiently in chunks                                                    |
| **Data Requests**          | Encapsulate database queries with strong typing. Centralizes SQL logic, making code **cleaner** |
| **Improved Testability**   | Queries can be mocked and unit tested                                                           |
| **Reusable Components**    | Queries are modular and reusable across services                                                |
| **Separation of Concerns** | Keeps query logic separate from business logic                                                  |
| **Connection Handling**    | Safe & structured `IDbConnection` management                                                    |
| **In-Memory Queues**       | Async processing with bounded memory allocation                                                 |
| **Ordered Processing**     | Guarantees event execution in strict order                                                      |
| **Timeout Management**     | Prevents long-running database queries                                                          |

---

## Next Steps

✅ Install **Excalibur.DataAccess** in your project.

✅ Implement **batch processing** to **optimize database queries**.

✅ Use **structured data requests** for **cleaner, reusable queries**.

✅ Integrate **event processing** for **sequential execution**.

✅ Utilize **in-memory queues** for **asynchronous workflows**.

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
