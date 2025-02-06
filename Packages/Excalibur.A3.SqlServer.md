# Excalibur.A3.SqlServer

## Overview

**Excalibur.A3.SqlServer** extends **Excalibur.A3** by providing **Microsoft SQL Server** implementations for **authorization and auditing data access**. It includes optimized SQL queries for **activity groups and grants**, enabling seamless management of permissions and access control within a Microsoft SQL Server database.

---

### 📦 Installation

To install the **Excalibur.A3.SqlServer** package, run:

```sh
dotnet add package Excalibur.A3.SqlServer
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.A3.SqlServer
```

---

## How Excalibur.A3.SqlServer Works With Other Excalibur Packages

### 1. Extending Excalibur.A3's Authorization System

- Stores **grants, activity groups, and access control policies** in SQL Server.
- Enhances **query efficiency using SQL Server indexing and relational structures**.

### 2. Structured Request Handling with Excalibur.Application

- Uses **MediatR-based requests** for structured grant modifications.
- Ensures **transactional consistency** with Excalibur's domain-driven patterns.

### 3. Auditing Integration with Excalibur.Data

- Stores and retrieves **audit logs** for compliance and security analysis.
- Enables **querying of audit records for security monitoring**.

---

## Features

### 1. SQL Server-Specific Data Access

- Optimized **queries** for handling grants and activity logs.
- Supports **activity group management** with structured permission handling.
- Uses **Dapper** for high-performance, lightweight data access.

### 2. Structured Authorization Management

- Stores **fine-grained permission grants** in SQL Server tables.
- Efficiently manages **activity-based access control**.

### 3. Audit Logging

- Logs user **activity events** for compliance.
- Stores **who did what and when** for security analysis.

---

## Integration Guide

### Registering Services

To integrate Microsoft SQL Server implementations, register the **request providers** in your dependency injection setup:

```c#
services.AddExcaliburA3Services(SupportedDatabase.SqlServer);

services.AddSingleton<IActivityGroupRequestProvider, SqlServerActivityGroupRequestProvider>();
services.AddSingleton<IGrantRequestProvider, SqlServerGrantRequestProvider>();
```

> 🔗 **Note:** This setup ensures that **Excalibur.A3** utilizes **Microsoft SQL Server** as the data store for grants and authorization policies.

---

## Activity Group Management

### Creating an Activity Group

To create an **activity group**, use the `CreateActivityGroupRequest` class:

```c#
public async Task<int> CreateActivityGroupAsync(
    string tenantId, string name, string activityName, IDbConnection dbConnection, CancellationToken cancellationToken)
{
    var request = new CreateActivityGroupRequest(tenantId, name, activityName, cancellationToken);
    return await dbConnection.ResolveAsync(request);
}
```

### Checking If an Activity Group Exists

```c#
public async Task<bool> ActivityGroupExistsAsync(
    string activityGroupName, IDbConnection dbConnection, CancellationToken cancellationToken)
{
    var request = new ExistsActivityGroupRequest(activityGroupName, cancellationToken);
    return await dbConnection.ResolveAsync(request);
}
```

### Retrieving All Activity Groups

```c#
public async Task<Dictionary<string, object>> FindActivityGroupsAsync(
    IDbConnection dbConnection, CancellationToken cancellationToken)
{
    var request = new FindActivityGroupsRequest(cancellationToken);
    return await dbConnection.ResolveAsync(request);
}
```

### Deleting All Activity Groups

```c#
public async Task<int> DeleteAllActivityGroupsAsync(
    IDbConnection dbConnection, CancellationToken cancellationToken)
{
    var request = new DeleteAllActivityGroupsRequest(cancellationToken);
    return await dbConnection.ResolveAsync(request);
}
```

---

## Grant Management

### Inserting a Grant

```c#
public async Task<int> InsertGrantAsync(
    string userId, string fullName, string tenantId, string grantType,
    string qualifier, DateTimeOffset? expiresOn, string grantedBy,
    IDbConnection dbConnection, CancellationToken cancellationToken)
{
    var request = new InsertActivityGroupGrantRequest(
        userId, fullName, tenantId, grantType, qualifier, expiresOn, grantedBy, cancellationToken);
    return await dbConnection.ResolveAsync(request);
}
```

### Checking If a Grant Exists

```c#
public async Task<bool> GrantExistsAsync(
    string userId, string tenantId, string grantType, string qualifier,
    IDbConnection dbConnection, CancellationToken cancellationToken)
{
    var request = new ExistsGrantRequest(userId, tenantId, grantType, qualifier, cancellationToken);
    return await dbConnection.ResolveAsync(request);
}
```

### Retrieving User Grants

```c#
public async Task<Dictionary<string, object>> FindUserGrantsAsync(
    string userId, IDbConnection dbConnection, CancellationToken cancellationToken)
{
    var request = new FindUserGrantsRequest(userId, cancellationToken);
    return await dbConnection.ResolveAsync(request);
}
```

### Deleting a Grant

```c#
public async Task<int> DeleteGrantAsync(
    string userId, string tenantId, string grantType, string qualifier,
    string revokedBy, DateTimeOffset revokedOn,
    IDbConnection dbConnection, CancellationToken cancellationToken)
{
    var request = new DeleteGrantRequest(userId, tenantId, grantType, qualifier, revokedBy, revokedOn, cancellationToken);
    return await dbConnection.ResolveAsync(request);
}
```

### Deleting All Activity Group Grants

```c#
public async Task<int> DeleteAllActivityGroupGrantsAsync(
    string grantType, IDbConnection dbConnection, CancellationToken cancellationToken)
{
    var request = new DeleteAllActivityGroupGrantsRequest(grantType, cancellationToken);
    return await dbConnection.ResolveAsync(request);
}
```

### Retrieving Distinct User IDs for a Grant Type

```c#
public async Task<IEnumerable<string>> GetDistinctGrantUserIdsAsync(
    string grantType, IDbConnection dbConnection, CancellationToken cancellationToken)
{
    var request = new GetDistinctActivityGroupGrantUserIdsRequest(grantType, cancellationToken);
    return await dbConnection.ResolveAsync(request);
}
```

---

## Summary

- **Excalibur.A3.SqlServer** extends **Excalibur.A3** with SQL Server-specific implementations.
- **Uses structured database queries** to manage **grants and activity groups** efficiently.
- **Ensures compatibility with Excalibur.Application and MediatR-based request handling**.
- **Supports SQL Server-optimized DataRequest's for grant assignments and audits**.
- **Database Queries** leverage Dapper for efficient data access with **DataRequest** pattern for **structured SQL execution**.

## Conclusion

**Excalibur.A3.SqlServer** provides a **SQL Server-optimized implementation** for authorization and auditing. By leveraging structured database queries and **Dapper**, it enables high-performance grant management and access control within the **Excalibur.A3** ecosystem.

🎉 **Get started with Excalibur.A3.SqlServer today!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
