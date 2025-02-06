# Excalibur.Jobs.Quartz.Cdc

## Overview

**Excalibur.Jobs.Quartz.Cdc** is a Quartz job implementation designed for **Change Data Capture (CDC)** processing in Microsoft SQL Server databases. It integrates **Quartz.NET** for job scheduling, **OpenTelemetry** for observability, and provides built-in **Change Data Capture (CDC)** support. This package is optimized for worker services and enables the scheduling and execution of jobs that monitor and process changes in databases, ensuring data synchronization and event-driven workflows.

### Key Features

- **Quartz Scheduling**: Uses Quartz.NET for job scheduling and execution.
- **Configurable Execution**: Cron-based scheduling for flexible execution timing.
- **Health Checks**: Monitors the job's execution state and ensures reliability.
- **Logging & Monitoring**: Uses structured logging with Serilog and integrates with OpenTelemetry.

### 📦 Installation

To install the **Excalibur.Jobs.Quartz.Cdc** package, run:

```sh
dotnet add package Excalibur.Jobs.Quartz.Cdc
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.Jobs.Quartz.Cdc
```

---

## How Excalibur.Jobs.Quartz.Cdc Works With Other Excalibur Packages

### 1. CDC Tracking with Excalibur.DataAccess.SqlServer.Cdc

- **Monitors SQL Server tables for inserts, updates, and deletes**.
- **Fetches CDC records and dispatches structured events**.

### 2. Job Execution with Excalibur.Jobs

- **Uses Quartz.NET to schedule CDC processing tasks**.
- **Enables CRON-based execution policies** for flexible scheduling.

### 3. Event Handling with Excalibur.Application

- **Processes CDC events as structured MediatR requests**.
- **Ensures transactional event execution with retry policies**.

### 4. Logging and Observability with Excalibur.Data

- **Ensures structured CDC event tracking and failure recovery**.
- **Uses OpenTelemetry for CDC job tracing and diagnostics**.

---

## Features

### 1. Quartz-based Job Execution

- Uses Quartz.NET to manage job scheduling and execution.
- Supports cron-based scheduling.

### 2. Change Data Capture (CDC) Processing

- Monitors and processes database changes.
- Supports multiple databases for CDC processing.

### 3. Health Monitoring

- Implements health checks via `IHealthCheck`.
- Supports automatic job state tracking.
- Logs execution and event processing details.
- Integrates with health checks to monitor job execution status.
- Tracks job heartbeats to detect degraded or unhealthy jobs.

## Integration Guide

### 1. Adding the Job to Quartz Scheduler

CDC (Change Data Capture) is a method of tracking database changes in near real-time. **Excalibur.Jobs.Quartz.Cdc** provides a CDC job that:

1. **Monitors database changes**
2. **Processes new records**
3. **Updates job health

In **Program.cs** (or **Startup.cs**), register the **CDC Job**:

```c#
services.AddQuartz(configurator => CdcJob.ConfigureJob(configurator, configuration));
services.AddQuartzHostedService(q => q.WaitForJobsToComplete = true);
```

### 2. Adding Health Checks

Health checks help **monitor job execution** and alert when jobs:

- **Miss execution windows**
- **Run slower than expected**
- **Stop running completely

To enable monitoring of job execution, configure health checks:

```c#
services.AddHealthChecks(healthChecks => CdcJob.ConfigureHealthChecks(healthChecks, configuration, loggerFactory));
```

If a job does not execute within its expected interval, it will be marked **degraded** or **unhealthy**.

### How Health Checks Work

- A **heartbeat** is recorded after each job execution.
- If the job **has not run** within the **DegradedThreshold**, a **warning** is raised.
- If the job **has not run** within the **UnhealthyThreshold**, an **error** is raised.

#### Viewing Health Status

Health check status can be viewed in **logs** or via an API endpoint if exposed:

```sh
GET /health
```

---

### 3. CDC Job Configuration

In **appsettings.json**, define the **CDC Job Configuration**:

```json
{
  "Jobs": {
    "CdcJob": {
      "JobName": "ChangeDataCaptureJob",
      "JobGroup": "CDC",
      "CronSchedule": "0 * * * * ?",
      "DegradedThreshold": "00:05:00",
      "UnhealthyThreshold": "00:10:00",
      "Disabled": false,
      "DatabaseConfigs": [
        {
          "DatabaseConnectionIdentifier": "MainDb",
          "StateConnectionIdentifier": "StateDb"
        }
      ]
    }
  }
}
```

## Job Configuration Model

The job configuration extends `JobConfig` and supports:

| Property             | Type                         | Description                                                 |
| -------------------- | ---------------------------- | ----------------------------------------------------------- |
| `JobName`            | `string`                     | Name of the job                                             |
| `JobGroup`           | `string`                     | Group name for the job                                      |
| `CronSchedule`       | `string`                     | Cron expression defining job execution frequency            |
| `DegradedThreshold`  | `TimeSpan`                   | Time before job is considered degraded                      |
| `UnhealthyThreshold` | `TimeSpan`                   | Time before job is considered unhealthy                     |
| `Disabled`           | `bool`                       | Whether the job is disabled                                 |
| `DatabaseConfigs`    | `Collection<DatabaseConfig>` | List of database configurations required for CDC processing |

This configures the **CDC job** to run every minute (`CronSchedule`) and sets health thresholds for monitoring.

### 4. Configuring Database Connections

Ensure that **DatabaseConnectionIdentifier** and **StateConnectionIdentifier** are mapped correctly in your **appsettings.json** or configuration provider.

Example:

```json
{
  "ConnectionStrings": {
    "MainDb": "Server=myServer;Database=myDB;User Id=myUser;Password=myPass;",
    "StateDb": "Server=myServer;Database=stateDB;User Id=myUser;Password=myPass;"
  }
}
```

## Exception Handling

Exceptions encountered during job execution are logged and handled according to Quartz best practices:

- **Logged to application logs**
- **Jobs do not rethrow exceptions**. If an error occurs during execution, it will be logged, and will not be rethrown to prevent an infinite retry loop.
- **Health checks alert on repeated failures

## Best Practices

✔ **Use Worker Services** - Background jobs should be **run inside a worker service**, not a web application.

✔ **Monitor Health Regularly** - Set up **alerts** based on degraded or unhealthy job states.

✔ **Optimize Cron Expressions** - Avoid **overlapping executions** by scheduling jobs at appropriate intervals.

✔ **Use Configuration for Dynamic Updates** - Modify `appsettings.json` **without recompiling** to adjust job execution frequency.

✔ **Ensure Database Connectivity** - Use **Excalibur.DataAccess.SqlServer** for managing database state in CDC jobs.

---

## Summary

- **CdcJob** periodically processes **Change Data Capture (CDC)** from configured databases.
- **Quartz.NET-based job scheduling** and **ASP.NET Core Health Checks** for monitoring job health.
- **Seamlessly integrates with Excalibur.DataAccess.SqlServer.Cdc for CDC event detection**.
- Allows **multi-database** configurations for CDC processing.
- **Health checks** monitor job execution and detect failures.
- **Exception handling** ensures resilience without immediate infinite retries.
- Jobs can be enabled/disabled dynamically using configuration.
- **Seamless integration with .NET Worker Services.**

---

## Conclusion

**Excalibur.Jobs.Quartz.Cdc** is a powerful tool for **Change Data Capture** job execution, providing a robust and scalable solution for monitoring and processing database changes efficiently within the Excalibur framework. By leveraging **Quartz.NET**, **health monitoring**, and **structured logging**, this package ensures seamless CDC execution with high reliability and observability.

**Happy coding! 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
