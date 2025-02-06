# Excalibur.Jobs.Quartz.DataProcessing

## Overview

**Excalibur.Jobs.Quartz.DataProcessing** is a Quartz job implementation designed for orchestrating data processing tasks using `IDataOrchestrationManager`. This package integrates **structured scheduling, health monitoring, logging, and job observability** to ensure scalable and reliable data processing workflows.

### Key Features

- **Quartz Scheduling**: Uses Quartz.NET for job scheduling and execution.
- **Configurable Execution**: Cron-based scheduling for flexible execution timing.
- **Health Checks**: Monitors the job's execution state and ensures reliability.
- **Logging & Monitoring**: Uses structured logging with Serilog and integrates with OpenTelemetry.

### 📦 Installation

To install the **Excalibur.Jobs.Quartz.DataProcessing** package, run:

```sh
dotnet add package Excalibur.Jobs.Quartz.DataProcessing
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.Jobs.Quartz.DataProcessing
```

---

## How Excalibur.Jobs.Quartz.DataProcessing Works With Other Excalibur Packages

### 1. Batch Data Processing with Excalibur.DataAccess.DataProcessing

- **Handles structured batch processing tasks using IDataProcessor**.
- **Ensures ordered execution and parallel processing support**.

### 2. Job Execution with Excalibur.Jobs

- **Uses Quartz.NET to schedule and execute data processing jobs**.
- **Supports CRON-based execution policies** for configurable scheduling.

### 3. Event Handling with Excalibur.Application

- **Processes data processing tasks as structured MediatR requests**.
- **Ensures transactional request execution with retry policies**.

### 4. Logging and Observability with Excalibur.Data

- **Ensures structured tracking of batch execution and failures**.
- **Uses OpenTelemetry for job tracing and diagnostics**.

---

## Integration Guide

### 1. Adding the Job to Quartz Scheduler

In **Program.cs** (or **Startup.cs**), register the **Data Processing Job**:

```c#
services.AddQuartz(configurator => DataProcessingJob.ConfigureJob(configurator, configuration));
services.AddQuartzHostedService(q => q.WaitForJobsToComplete = true);
```

---

### 2. Adding Health Checks

The job includes a health check that tracks its execution using the `JobHealthCheck` mechanism.

Health checks help **monitor job execution** and alert when jobs:

- **Miss execution windows**
- **Run slower than expected**
- **Stop running completely**

To enable monitoring of job execution, configure health checks:

```c#
services.AddHealthChecks(healthChecks => DataProcessingJob.ConfigureHealthChecks(healthChecks, configuration, loggerFactory));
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

### 3. Data Processing Job Configuration

The **Data Processing Job** requires a structured configuration within your application settings. It extends `JobConfig` and supports scheduling through Cron expressions.

In **appsettings.json**, define the **Data Processing Job Configuration**:

```json
{
  "Jobs": {
    "DataProcessingJob": {
      "JobName": "DataProcessingJob",
      "JobGroup": "DataProcessingGroup",
      "CronSchedule": "0 * * * * ?",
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

#### Retrieving Job Configuration in Code

```c#
var jobConfig = configuration.GetJobConfiguration<DataProcessingJobConfig>("Jobs:DataProcessingJob");
```

## Summary

- **Quartz Integration**: The job is managed using Quartz.NET.
- **Configurable Scheduling**: Supports Cron expressions.
- **Health Monitoring**: Uses `JobHealthCheck` to track execution.
- **Seamlessly integrates with Excalibur.DataAccess.DataProcessing for structured task handling**.
- **Dependency Injection Ready**: Seamlessly integrates with ASP.NET Core services.
- **MediatR-based event handling with Excalibur.Application for structured execution**.
- **Supports OpenTelemetry-based logging and health checks for job monitoring**.

## Conclusion

**Excalibur.Jobs.Quartz.DataProcessing** simplifies scheduled data processing through Quartz, ensuring reliability and observability via health checks and configurable scheduling.

🎉 **Get started with Excalibur.Jobs.Quartz.DataProcessing today!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
