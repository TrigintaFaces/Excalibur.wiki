# Excalibur.Hosting.Web

## Overview

**Excalibur.Hosting.Web** extends **Excalibur.Hosting** to provide foundational middleware and services for Excalibur-based web applications. It integrates **global exception handling, API versioning, request context tracking, and dependency injection enhancements** to ensure a consistent and structured approach to building scalable web applications.

### 📦 Installation

To install the **Excalibur.Hosting.Web** package, run:

```sh
dotnet add package Excalibur.Hosting.Web
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.Hosting.Web
```

---

## How Excalibur.Hosting.Web Works With Other Excalibur Packages

### 1. Security and Authentication with Excalibur.A3

- **Enforces authentication and authorization** using built-in policies.
- **Logs requests and user actions** for audit compliance.

### 2. Structured API Processing with Excalibur.Application

- **Pipeline behaviors for logging, validation, and transaction handling**.
- **Ensures API requests follow a consistent structure** using MediatR.

### 3. Reliable Data Management with Excalibur.Data

- **Database connection lifecycle management**.
- **Centralized repository pattern** for API data access.
- **Outbox pattern for ensuring reliable event-driven workflows**.

---

## Features

✅ **Middleware** for tenant identification, correlation IDs, ETags, and client addresses.

✅ **Global exception handling** for structured error responses.

✅ **API versioning** to support backward compatibility.

✅ **Dependency injection (DI) extensions** for easy service registration.

## API Reference

### ApplicationBuilderExtensions

#### `UseExcaliburWebHost`

Registers **essential middleware** for Excalibur web applications:

```c#
public void Configure(IApplicationBuilder app)
{
    app.UseExcaliburWebHost();
}
```

**Enables middleware for:**

✅ **Exception handling** via `UseExceptionHandler()`

✅ **Tenant ID population** (`UseTenantIdMiddleware()`)

✅ **Correlation ID tracking** (`UseCorrelationIdMiddleware()`)

✅ **ETag processing** (`UseETagMiddleware()`)

✅ **Client IP address resolution** (`UseClientAddressMiddleware()`)

------

### ServiceCollectionExtensions

#### `AddExcaliburWebServices`

Registers **core web services**, including **exception handling, problem details, API versioning, and Excalibur services**:

```c#
public void ConfigureServices(IServiceCollection services, IConfiguration configuration)
{
    services.AddExcaliburWebServices(configuration, Assembly.GetExecutingAssembly());
}
```

**What this does:**

✅ Adds **structured error responses** with `AddProblemDetails()`.

✅ Registers **global exception handling** using `GlobalExceptionHandler`.

✅ Configures **API versioning** for backward compatibility.

✅ Adds **tenant ID, correlation ID, ETag, and client address** support.

#### API Versioning Configuration

Excalibur.Hosting.Web **supports API versioning**:

```c#
services
    .AddApiVersioning(options =>
    {
        options.AssumeDefaultVersionWhenUnspecified = true;
        options.DefaultApiVersion = new ApiVersion(1, 0);
        options.ReportApiVersions = true;
        options.ApiVersionReader = ApiVersionReader.Combine(
            new UrlSegmentApiVersionReader(),
            new QueryStringApiVersionReader("api-version"),
            new HeaderApiVersionReader("X-Api-Version")
        );
    })
    .AddApiExplorer(options =>
    {
        options.GroupNameFormat = "'v'VVV";
        options.SubstituteApiVersionInUrl = true;
    });
```

**Supported API versioning methods:**

- `/v1/resource`
- `?api-version=1.0`
- `X-Api-Version: 1.0`

---

## Global Exception Handling

### `GlobalExceptionHandler`

**Handles unhandled exceptions** by logging and returning structured `ProblemDetails` responses.

#### Register the Exception Handler

```c#
services.AddExceptionHandler<GlobalExceptionHandler>();
```

#### Example Error Response

```json
{
    "title": "Internal Server Error",
    "status": 500,
    "instance": "urn:myapp:error:123e4567-e89b-12d3-a456-426614174000",
    "traceId": "00-abc123",
    "errorCode": "SERVER_ERROR",
    "detail": "An unexpected error occurred."
}
```

## Middleware Details

### Tenant ID Middleware

Populates `ITenantId` from **request route parameters**:

```c#
private static IApplicationBuilder UseTenantIdMiddleware(this IApplicationBuilder app) => app
    .Use((httpContext, next) =>
    {
        httpContext.RequestServices
            .GetRequiredService<ITenantId>()
            .Value = httpContext.TenantId();

        return next();
    });
```

### Correlation ID Middleware

Ensures **all requests have a unique Correlation ID**:

```c#
private static IApplicationBuilder UseCorrelationIdMiddleware(this IApplicationBuilder app) => app
    .Use((httpContext, next) =>
    {
        httpContext.RequestServices
            .GetRequiredService<ICorrelationId>()
            .Value = httpContext.CorrelationId();

        return next();
    });
```

### ETag Middleware

Handles **incoming and outgoing ETags**:

```c#
private static IApplicationBuilder UseETagMiddleware(this IApplicationBuilder app) => app
    .Use(async (httpContext, next) =>
    {
        httpContext.RequestServices
            .GetRequiredService<IETag>()
            .IncomingValue = httpContext.ETag();

        httpContext.Response.OnStarting(() =>
        {
            var etag = httpContext.RequestServices
                .GetRequiredService<IETag>()
                .OutgoingValue;

            if (!string.IsNullOrEmpty(etag))
            {
                httpContext.Response.Headers.Append(HeaderNames.ETag, etag.Split(','));
            }

            return Task.CompletedTask;
        });

        await next().ConfigureAwait(false);
    });
```

### Client Address Middleware

Captures the **remote IP address** of the client:

```c#
private static IApplicationBuilder UseClientAddressMiddleware(this IApplicationBuilder app) => app
    .Use((httpContext, next) =>
    {
        httpContext.RequestServices
            .GetRequiredService<IClientAddress>()
            .Value = httpContext.RemoteIpAddress();

        return next();
    });
```

---

## Best Practices

✔ **Ensure middleware order is correct** (`UseExcaliburWebHost()` should be placed **before** MVC in `Configure`).

✔ **Use structured logging** with `ILogger` for better observability.

✔ **Implement versioning strategies** to support **backward compatibility**.

✔ **Leverage `GlobalExceptionHandler`** to standardize API error responses.

---

## Troubleshooting

| Issue                              | Solution                                                                                       |
| ---------------------------------- | ---------------------------------------------------------------------------------------------- |
| Tenant ID is missing in requests   | Ensure `UseExcaliburWebHost()` is registered before controllers.                               |
| API requests fail without version  | Configure `ApiVersionReader` for query string, headers, or URL segments.                       |
| Exceptions are not logged properly | Ensure `AddExceptionHandler<GlobalExceptionHandler>()` is registered in `ConfigureServices()`. |

---

## Conclusion

**Excalibur.Hosting.Web** simplifies **middleware setup, exception handling, and API versioning** for Excalibur-based web applications. By integrating **global exception handling, structured logging, and multi-tenant support**, it provides a solid foundation for building **resilient** and **scalable** web APIs.

🎉 **Get started with Excalibur.Hosting.Web today!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
