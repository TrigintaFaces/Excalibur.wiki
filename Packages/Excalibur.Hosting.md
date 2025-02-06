# Excalibur.Hosting

## Overview

**Excalibur.Hosting** is a package designed to simplify hosting, health checks, logging, and observability within the **Excalibur** ecosystem. It provides robust middleware and service configurations for ASP.NET Core applications, ensuring scalability, monitoring, and ease of deployment.

### 📦 Installation

To install the **Excalibur.Hosting** package, run:

```sh
dotnet add package Excalibur.Hosting
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.Hosting
```

---

## How Excalibur.Hosting Works With Other Excalibur Packages

### 1. Secure Hosting with Excalibur.A3

- **Enforces authentication and authorization** using built-in policies.
- **Logs requests and user actions** for audit compliance.

### 2. Application-Level Monitoring with Excalibur.Application

- **Pipeline behaviors for logging, validation, and transaction handling**.
- **Ensures API requests follow a consistent structure** using MediatR.

### 3. Reliable Data Management with Excalibur.Data

- **Database connection lifecycle management**.
- **Centralized repository pattern** for API data access.
- **Outbox pattern for ensuring reliable event-driven workflows**.

---

## Features

### 1. Health Checks

- Provides endpoints for **liveness** and **readiness probes**.
- Configures JSON serialization for structured health check responses.
- Includes built-in memory usage health checks.

### 2. Logging

- Uses **Serilog** with **OpenTelemetry** support.
- Enriches logs with application metadata.
- Supports **structured logging** for better analysis.

### 3. Metrics & Tracing

- Uses **OpenTelemetry** to capture application metrics.
- Exports metrics to **Prometheus**.
- Enables distributed tracing for **ASP.NET Core** and **HTTP clients**.

### 4. Application Context Configuration

- Automatically sets up **application context** from configuration.
- Ensures standardized **system naming conventions**.

---

## Integration Guide

### 1. Registering Health Checks

Add **Excalibur health checks** in `Program.cs`:

```c#
builder.Services.AddExcaliburHealthChecks(healthChecks =>
{
    healthChecks.AddMemoryHealthChecks();
});
```

This registers built-in memory monitoring and prepares endpoints for health checks.

### 2. Configuring Health Check Endpoints

Expose **liveness** and **readiness** probes:

```c#
app.UseExcaliburHealthChecks();
```

This enables:

- **`/.well-known/ready`** - Readiness probe.
- **`/.well-known/live`** - Liveness probe.
- **`/healthcheck-ui`** - Health Check UI.

### 3. Configuring Logging

Enable **structured logging** with Serilog:

```c#
builder.ConfigureExcaliburLogging();
```

🔹 *Ensures logs are enriched with ApplicationName, Environment, and request metadata.*

### 4. Enabling OpenTelemetry Metrics

Configure **metrics and exporters**:

```c#
builder.ConfigureExcaliburMetrics(meter =>
{
    meter.AddHttpClientInstrumentation();
    meter.AddAspNetCoreInstrumentation();
});
```

This enables:

- **ASP.NET Core request metrics**.
- **HTTP client request metrics**.
- **Prometheus exporter**.

### 5. Enabling OpenTelemetry Tracing

Configure **tracing providers**:

```c#
builder.ConfigureExcaliburTracing(tracer =>
{
    tracer.AddAspNetCoreInstrumentation();
    tracer.AddConsoleExporter();
});
```

This enables distributed tracing with:

- **ASP.NET Core instrumentation**.
- **Console tracing**.

---

## API Reference

### 1. Health Check Serialization

Health check JSON serialization is managed via:

```c#
var settings = HealthCheckJsonSerializerSettings.Default;
```

This ensures structured JSON responses for **Kubernetes** and **monitoring systems**.

### 2. Health Check JSON Converters

Custom converters exist for **structured** health reports:

- `HealthReportEntryJsonConverter`
- `HealthReportJsonConverter`

Example usage:

```c#
JsonSerializer.Serialize(healthReport, HealthCheckJsonSerializerSettings.Default);
```

### 3. Application Context Initialization

Initialize application context with environment settings:

```c#
builder.ConfigureApplicationContext();
```

This sets application metadata for logging and diagnostics.

---

## Summary

- **Health Checks** - Readiness and liveness probes for monitoring.
- **Enables OpenTelemetry-based monitoring and structured logging**.
- **Supports health checks for application readiness and dependency tracking**.
- **Application Context** - Auto-configured naming and metadata.

---

## Conclusion

**Excalibur.Hosting** provides essential infrastructure services for **ASP.NET Core applications**. By integrating **health monitoring, logging, metrics, and tracing**, it ensures observability and reliability in modern **cloud-native deployments**.

🎉 **Get started with Excalibur.Hosting today!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
