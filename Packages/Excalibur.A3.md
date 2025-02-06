# Excalibur.A3

## Overview

**Excalibur.A3** is a security and auditing package designed to provide **authentication, authorization, and auditing** functionalities within the Excalibur ecosystem.

It contains three core functionalities:

1. **Authentication** - Manages user identity and session tokens.
2. **Authorization** - Implements fine-grained access control and policy enforcement.
3. **Auditing** - Logs and monitors system activities for compliance and security.

---

## 📦 Installation

To install the **Excalibur.A3** package, run:

```sh
dotnet add package Excalibur.A3
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.A3
```

---

## How Excalibur.A3 Works With Other Excalibur Packages

### 1. Authentication & Token Management

- Works with **Excalibur.Application** to manage user authentication workflows.
- Supports **JWT-based authentication** for secure token management.

### 2. Fine-Grained Authorization

- Integrates with **Excalibur.A3.Postgres & Excalibur.A3.SqlServer** to store and manage authorization rules.
- Implements **policy-based and claims-based access control**.

### 3. Auditing and Compliance Logging

- Uses **Excalibur.Data** for structured logging and event tracking.
- Supports compliance use cases with **audit log storage and querying**.

---

## Features

### 1. Authentication

- Supports **JWT-based authentication**.
- Manages **user identity and session tokens**.

### 2. Authorization

- Implements fine-grained access control policies.
- Supports **Open Policy Agent (OPA)** for **policy-based authorization**.

### 3. Auditing

- Logs **user activities** and **system changes**.
- Provides structured audit trails for compliance and analytics.
- Enables monitoring and debugging through **audit log storage and querying**.

---

## Integration Guide

### 1. Register Services in DI

```c#
services.AddExcaliburA3Services(SupportedDatabase.Postgres);
```

🔹 *Registers authentication, authorization, and auditing services.*

### 2. Authentication

Manages user authentication and JWT token handling.

``` c#
var token = new AuthenticationToken(jwtSecurityToken);
var isValid = !token.WillExpireBy(DateTime.UtcNow);
```

### 3. Using Authorization in Excalibur.Application

```c#
var hasGrant = accessToken.HasGrant("Activity", "DeleteOrder");
if (!hasGrant)
{
    throw new NotAuthorizedException("User does not have delete permission.");
}
```

### 4. Storing and Querying Audit Logs

```c#
var logs = await auditRepository.GetAll();
```

---

## Grant Management

Excalibur.A3 provides a structured approach to managing user permissions via grants. Grants allow applications to authorize users based on predefined policies.

### Grant Types

| **Grant Type**  | **Description**                                 | **Example Qualifiers**        |
| --------------- | ----------------------------------------------- | ----------------------------- |
| `Activity`      | Grants access to a specific action or feature.  | `"EditUser"`, `"DeleteOrder"` |
| `ActivityGroup` | Grants access to a group of related activities. | `"AdminPanelAccess"`          |

### Adding a Grant

Use `AddGrantCommand` to assign a grant to a user:

```c#
var command = new AddGrantCommand(
    userId: "12345",
    fullName: "John Doe",
    grantType: "ActivityGroup",
    qualifier: "AdminPanelAccess",
    expiresOn: DateTimeOffset.UtcNow.AddDays(30),
    correlationId: Guid.NewGuid()
);
await mediator.Send(command);
```

### Revoking a Grant

Use `RevokeGrantCommand` to remove a grant from a user:

```c#
var command = new RevokeGrantCommand(
    userId: "12345",
    grantType: "ActivityGroup",
    qualifier: "AdminPanelAccess",
    correlationId: Guid.NewGuid()
);
await mediator.Send(command);
```

### Querying User Grants

Retrieve all grants for a user:

```c#
var grants = await grantRepository.ReadAll("12345");
```

### Checking If a User Has a Grant

```c#
var hasGrant = accessToken.HasGrant("Activity", "DeleteOrder");
if (!hasGrant)
{
    throw new NotAuthorizedException("User does not have delete permission.");
}
```

---

## Auditing

Excalibur.A3 provides powerful auditing capabilities, automatically logging user activities and system events.

### How Auditing Works

- All auditable actions generate an `ActivityAudited` record.
- Audit logs include metadata such as timestamp, user details, request/response payloads, and exceptions.
- Stored audit logs can be queried for compliance, debugging, and analytics.

### Logging an Activity

Manually log an activity:

```c#
var audit = new ActivityAudit<SomeRequest, SomeResponse>(context, request);
await audit.DecorateAsync(() => Task.FromResult(response));
```

### Retrieving Audit Logs

Retrieve audit logs from the database:

```c#
var logs = await auditRepository.GetAll();
```

Filter logs by user, date range or activity:

```c#
var userLogs = await auditRepository.GetByUser("12345");

var dateRangeLogs = await auditRepository.GetByDateRange(
    startDate: DateTimeOffset.UtcNow.AddDays(-7),
    endDate: DateTimeOffset.UtcNow
);

var activityLogs = await auditRepository.GetByActivity("LoginAttempt");
```

🔹 *Retrieve detailed activity logs for analytics and compliance.*

### Auditing Activities

#### ActivityAudited

Represents an audited user activity.

``` c#
var activity = new ActivityAudited
{
    ActivityName = "UserLogin",
    UserId = "12345",
    UserName = "JohnDoe",
    Timestamp = DateTimeOffset.UtcNow
};
```

---

## Building an Audit UI Component

The audit logs provide great detail which will help developers to create a robust UI to visualize audit logs and track system activities. This can be implemented in React, Angular, Blazor or your preferred client framework.

### Data Structure for Audit Logs

Audit logs typically contain:

- `UserId` and `UserName`
- `ActivityName`
- `Timestamp`
- `StatusCode`
- `ClientAddress`
- `Request` and `Response`

### Sample API Endpoint for Logs

Create an API to fetch audit logs:

```c#
[HttpGet("/api/audit/logs")]
public async Task<IActionResult> GetAuditLogs()
{
    var logs = await auditRepository.GetAll();
    return Ok(logs);
}
```

### React UI Example

```c#
import React, { useEffect, useState } from "react";

const AuditLogTable = () => {
  const [logs, setLogs] = useState([]);

  useEffect(() => {
    fetch("/api/audit/logs")
      .then((res) => res.json())
      .then((data) => setLogs(data));
  }, []);

  return (
    <table>
      <thead>
        <tr>
          <th>User</th>
          <th>Activity</th>
          <th>Timestamp</th>
          <th>Status</th>
        </tr>
      </thead>
      <tbody>
        {logs.map((log) => (
          <tr key={log.id}>
            <td>{log.userName}</td>
            <td>{log.activityName}</td>
            <td>{new Date(log.timestamp).toLocaleString()}</td>
            <td>{log.statusCode}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
};

export default AuditLogTable;
```

This UI provides a simple way to monitor user activities and track changes in real time.Components

### Auditing

| Component                            | Description                                 |
| ------------------------------------ | ------------------------------------------- |
| `ActivityAudited`                    | Stores audit information for an activity.   |
| `ActivityAudit<TRequest, TResponse>` | Captures request and response for auditing. |
| `AuditBehavior<TRequest, TResponse>` | Pipeline behavior for auditing activities.  |

### Authentication

| Component                     | Description                         |
| ----------------------------- | ----------------------------------- |
| `AuthenticationToken`         | Represents an authentication token. |
| `AuthenticationTokenProvider` | Retrieves authentication tokens.    |

### Authorization

| Component                                    | Description                                 |
| -------------------------------------------- | ------------------------------------------- |
| `AuthorizationBehavior<TRequest, TResponse>` | Handles request authorization.              |
| `AuthorizationPolicy`                        | Evaluates OPA-based policies.               |
| `AuthorizationPolicyProvider`                | Provides policies for authorization checks. |

---

## Advanced Topics

### 1. Using OPA for Policy Evaluation

OPA policies define access control rules. Example policy:

```rego
package authorization

default authorized = false

authorized {
    user_has_activity_grant
}

user_has_activity_grant {
    input.activity in data.userGrants
}
```

To evaluate a policy:

``` c#
var policy = new AuthorizationPolicy(opaPolicy, tenantId, userId);
bool isAuthorized = policy.IsAuthorized("EditUser", "ResourceId");
```

### 2. **Caching Authorization Data

Use distributed caching for improved performance.

``` c#
await cache.SetStringAsync(AuthorizationCacheKey.ForGrants(userId), JsonSerializer.Serialize(grants));
```

## Exception Handling

### NotAuthenticatedException

Thrown when authentication fails:

```c#
throw NotAuthenticatedException.BecauseMissingClaim("Email");
```

### NotAuthorizedException

Thrown when a user lacks required permissions:

```c#
throw NotAuthorizedException.BecauseForbidden(user, "DeleteUser", "UserId-12345");
```

👉 **Example:**

```c#
[ApiController]
public class SecureController : ControllerBase
{
    [HttpGet("secure-data")]
    public IActionResult GetSecureData()
    {
        try
        {
            // Authorization check
            if (!accessToken.IsAuthorized("ViewSensitiveData"))
            {
                throw NotAuthorizedException.BecauseForbidden(accessToken, "ViewSensitiveData");
            }

            return Ok("Secure Data Retrieved");
        }
        catch (NotAuthorizedException ex)
        {
            return Forbid(ex.Message);
        }
    }
}
```

## Summary

- **Grants** control access to resources.
- **Auditing** captures and logs user activities.
- **Audit UI** can be built using API data for visualization.
- **Exceptions** ensure robust error handling.

## Conclusion

**Excalibur.A3** is a powerful module providing robust auditing, authentication, and authorization. By leveraging OPA for policy enforcement and structured logging, it ensures secure and auditable application workflows.

🎉 **Get started with Excalibur.A3 today!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
