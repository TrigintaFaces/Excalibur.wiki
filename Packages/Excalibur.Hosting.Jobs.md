# Excalibur.Hosting.Jobs

## Overview

**Excalibur.Hosting.Jobs** provides infrastructure for configuring and managing **Excalibur-based job hosting**. It extends **Excalibur.Hosting** and **Excalibur.Jobs**, integrating **Quartz job scheduling**, **health checks**, and **OpenTelemetry support**. This package ensures that job execution is reliable, monitored, and configurable in real-time.

### 📦 Installation

To install the **Excalibur.Hosting.Jobs** package, run:

```sh
dotnet add package Excalibur.Hosting.Jobs
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.Hosting.Jobs
```

---

## How Excalibur.Hosting.Jobs Works With Other Excalibur Packages

### 1. Secure Job Execution with Excalibur.A3

- **Security policies** enforce job execution restrictions.
- **Audit logging for job execution** provides compliance tracking.

### 2. Structured Job Processing with Excalibur.Application

- **MediatR-based job request handling** ensures business logic consistency.
- **Pipeline behaviors enforce validation, logging, and transaction handling.**

### 3. Reliable Data Management with Excalibur.Data

- **Outbox pattern support** ensures reliable job execution even during failures.
- **Structured repository support** for job tracking and persistence.

---

## Features

✅ Job hosting setup with **OpenTelemetry** and **health checks**

✅ **Quartz** job scheduling integration with automatic execution

✅ **Configuration monitoring** for dynamic job updates

✅ Middleware extensions for application-level **job management**

✅ **Prometheus integration** for metrics and monitoring

## API Reference

### ServiceCollectionExtensions

#### AddExcaliburJobHost

Registers **Excalibur Job Host services**, including dependency injection (DI) for job execution.

``` c#
public void ConfigureServices(IServiceCollection services, IConfiguration configuration)
{
    services.AddExcaliburJobHost(configuration, Assembly.GetExecutingAssembly());
}
```

**What this does:**

✅ Registers **data services** from `Excalibur.Data`

✅ Registers **application services** from `Excalibur.Application`

✅ Adds support for **Tenant ID, Correlation ID, ETag, and Client Address resolution**

✅ Configures **job host dependencies**

### ApplicationBuilderExtensions

The following method adds job hosting capabilities to an ASP.NET Core application:

``` c#
public void Configure(IApplicationBuilder app)
{
    app.UseExcaliburJobHost();
}
```

**What this does:**

✅ **Enables OpenTelemetry Prometheus metrics scraping**

✅ **Registers Excalibur health checks** for job monitoring

#### AddQuartzWithJobs

Registers **Quartz job scheduling**, allowing jobs to be scheduled via **CRON expressions**.

``` c#
services.AddQuartzWithJobs(configurator =>
{
    //example requires Excalibur.Jobs.Quartz.Cdc
    CdcJob.ConfigureJob(configurator, configuration)
});
```

**Quartz Execution Model:**

✅ Quartz executes jobs **on a schedule defined in configuration** (`CronSchedule`).

✅ Jobs are resolved via **ASP.NET Core DI**.

✅ Supports **concurrent or sequential execution** (via `[DisallowConcurrentExecution]`).

#### AddJobWatcher

Job watchers monitor configuration changes and update job execution dynamically.

To register a job watcher:

``` c#
services.AddJobWatcher<MyJob, MyJobConfig>(configuration.GetSection("Jobs:MyJob"));
```

**How it works:**

✅ **Watches for configuration changes** (e.g., cron schedule updates).

✅ **Pauses, resumes, or updates jobs dynamically**.

✅ Prevents **restarting the application** for job changes.

---

## Best Practices

✔ Ensure jobs are **idempotent** to handle retries gracefully.

✔ Use **structured logging** (`ILogger`) for better observability.

✔ Monitor **health checks** to track job execution performance.

✔ **Leverage OpenTelemetry** for distributed tracing of job execution.

---

## Troubleshooting

| Issue                             | Solution                                                                         |
| --------------------------------- | -------------------------------------------------------------------------------- |
| Jobs are not executing            | Verify Quartz is correctly configured in `services.AddQuartzWithJobs()`          |
| Health checks show degraded state | Ensure `JobHealthCheck.Heartbeat(jobName);` is called after successful execution |
| Configuration changes not applied | Confirm `AddJobWatcher()` is registered and configuration is monitored           |

---

## Conclusion

**Excalibur.Hosting.Jobs** streamlines job hosting, configuration management, and monitoring. By integrating with Quartz and OpenTelemetry, it provides a robust solution for background job execution in Excalibur-based applications.

🎉 **Get started with Excalibur.Hosting.Jobs today!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
