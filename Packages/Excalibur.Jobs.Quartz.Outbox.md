# Excalibur.Jobs.Quartz.Outbox

## Overview

**Excalibur.Jobs.Quartz.Outbox** is a Quartz-based job for processing outbox messages in the Excalibur ecosystem. It ensures reliable message dispatch by reading, deserializing, and dispatching messages from an outbox. This job prevents message loss and maintains message integrity across distributed systems.

### 📦 Installation

To install the **Excalibur.Jobs.Quartz.Outbox** package, run:

```sh
dotnet add package Excalibur.Jobs.Quartz.Outbox
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.Jobs.Quartz.Outbox
```

---

## How Excalibur.Jobs.Quartz.Outbox Works With Other Excalibur Packages

### 1. Transactional Outbox Handling with Excalibur.Data

- **Stores events and commands in an outbox table** before dispatching.
- **Ensures atomic consistency between database writes and event processing**.

### 2. Job Execution with Excalibur.Jobs

- **Uses Quartz.NET to schedule and execute outbox message processing**.
- **Supports CRON-based execution policies** for configurable scheduling.

### 3. Event Dispatching with Excalibur.Application

- **Processes outbox messages as structured MediatR requests**.
- **Ensures transactional request execution with retry policies**.

### 4. Logging and Observability with Excalibur.DataAccess

- **Ensures structured tracking of outbox execution and failures**.
- **Uses OpenTelemetry for message dispatch tracing and diagnostics**.

---

## Features

- **Outbox Processing**: Reliable message dispatch using transactional outbox pattern.
- **Quartz Scheduling**: Uses Quartz.NET for job scheduling and execution.
- **Configurable Execution**: Cron-based scheduling for flexible execution timing.
- **Health Checks**: Monitors the job's execution state and ensures reliability.
- **Logging & Monitoring**: Uses structured logging with Serilog and integrates with OpenTelemetry.

---

## Integration Guide

### 1. Adding the Job to Quartz Scheduler

In **Program.cs** (or **Startup.cs**), register the **Outbox Job**:

```c#
services.AddQuartz(configurator => OutboxJob.ConfigureJob(configurator, configuration));
services.AddQuartzHostedService(q => q.WaitForJobsToComplete = true);
```

### 2. Adding Health Checks

Health checks help **monitor job execution** and alert when jobs:

- **Miss execution windows**
- **Run slower than expected**
- **Stop running completely**

To enable monitoring of job execution, configure health checks:

```c#
services.AddHealthChecks(healthChecks => OutboxJob.ConfigureHealthChecks(healthChecks, configuration, loggerFactory));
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

### 3. **Outbox Job Configuration

The **Outbox Job** requires a structured configuration within your application settings. It extends `JobConfig` and supports scheduling through Cron expressions.

In **appsettings.json**, define the **Outbox Job Configuration**:

```json
{
  "Jobs": {
    "OutboxJob": {
      "JobName": "OutboxProcessor",
      "JobGroup": "MessageDispatch",
      "CronSchedule": "0/30 * * * * ?", // Runs every 30 seconds
      "DegradedThreshold": "00:05:00",
      "UnhealthyThreshold": "00:10:00",
      "Disabled": false
    }
  }
}
```

This configures the **Data Processing Job** to run every minute (`CronSchedule`) and sets health thresholds for monitoring.

#### Job Configuration Model

The job configuration extends `JobConfig` and supports:

| Property             | Type       | Description                                      |
| -------------------- | ---------- | ------------------------------------------------ |
| `JobName`            | `string`   | Name of the job                                  |
| `JobGroup`           | `string`   | Group name for the job                           |
| `CronSchedule`       | `string`   | Cron expression defining job execution frequency |
| `DegradedThreshold`  | `TimeSpan` | Time before job is considered degraded           |
| `UnhealthyThreshold` | `TimeSpan` | Time before job is considered unhealthy          |
| `Disabled`           | `bool`     | Whether the job is disabled                      |

---

#### Retrieving Job Configuration in Code

```c#
var jobConfig = configuration.GetJobConfiguration<DataProcessingJobConfig>("Jobs:DataProcessingJob");
```

## Summary

| Feature                    | Description                                            |
| -------------------------- | ------------------------------------------------------ |
| **Outbox Processing**      | Reads and dispatches messages from the outbox.         |
| **Quartz Scheduling**      | Uses Quartz.NET for job scheduling.                    |
| **Configurable Execution** | Cron-based scheduling for flexible execution timing.   |
| **Health Checks**          | Ensures the job is running correctly.                  |
| **Logging & Monitoring**   | Uses Serilog and OpenTelemetry for structured logging. |

## Conclusion

**Excalibur.Jobs.Quartz.Outbox** ensures reliable message dispatching and prevents data loss in distributed systems. With configurable scheduling, robust health monitoring, and structured logging, it provides a production-ready solution for handling outbox processing efficiently. Ensures at-least-once delivery and prevents duplicate processing.

🎉 **Get started with Excalibur.Jobs.Quartz.Outbox today!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
