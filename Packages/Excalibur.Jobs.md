# Excalibur.Jobs

## Overview

**Excalibur.Jobs** provides a flexible, configurable, and health-monitored job execution system. It allows defining and scheduling jobs with configurable settings, integrates with **Quartz.NET**, and supports **health monitoring and structured logging** to ensure reliability and observability.

### 📦 Installation

To install the **Excalibur.Jobs** package, run:

```sh
dotnet add package Excalibur.Jobs
```

Or via NuGet Package Manager:

```sh
Install-Package Excalibur.Jobs
```

---

## How Excalibur.Jobs Works With Other Excalibur Packages

### 1. Secure Job Execution with Excalibur.A3

- **Enforces authentication and authorization policies** for background tasks.
- **Ensures job logs and audit trails align with security policies**.

### 2. Job Management with Excalibur.Application

- **MediatR-based command and notification handling for job execution**.
- **Pipeline behaviors for job validation, logging, and state tracking**.

### 3. Data Management with Excalibur.Data

- **Outbox pattern support for reliable event-driven job execution**.
- **Database-backed job state tracking and logging**.

---

## Features

- **Configurable Job Scheduling**: Supports CRON-based scheduling and dynamic configuration.
- **Job Configuration Management**: Allows defining job settings via configuration files.
- **Health Monitoring**: Provides job health checks based on execution timing.
- **Job Watcher Service**: Automatically adjust job execution without restarting services in response to configuration changes.

---

## Integration Guide

### Adding Job Configuration

Excalibur.Jobs allows configuring jobs via `appsettings.json`:

```json
{
  "Jobs": {
    "ExampleJob": {
      "JobName": "ExampleJob",
      "JobGroup": "Default",
      "CronSchedule": "0 0 * * *",
      "DegradedThreshold": "00:05:00",
      "UnhealthyThreshold": "00:10:00",
      "Disabled": false
    }
  }
}
```

### Retrieving Job Configuration

You can retrieve job configuration settings using the provided extension methods:

```c#
var jobConfig = configuration.GetJobConfiguration<JobConfig>("Jobs:ExampleJob");
```

---

## Job Configuration API

### Job Configuration Structure

#### `JobConfig` Class

| Property             | Type       | Description                                            |
| -------------------- | ---------- | ------------------------------------------------------ |
| `JobName`            | `string`   | Unique identifier of the job.                          |
| `JobGroup`           | `string`   | The group to which the job belongs.                    |
| `CronSchedule`       | `string`   | CRON expression defining the execution schedule.       |
| `DegradedThreshold`  | `TimeSpan` | Threshold after which the job is considered degraded.  |
| `UnhealthyThreshold` | `TimeSpan` | Threshold after which the job is considered unhealthy. |
| `Disabled`           | `bool`     | If `true`, disables job execution.                     |

#### Example

```c#
public class JobConfig : IJobConfig
{
    public string JobName { get; init; }
    public string JobGroup { get; init; }
    public string CronSchedule { get; init; }
    public TimeSpan DegradedThreshold { get; init; }
    public TimeSpan UnhealthyThreshold { get; init; }
    public bool Disabled { get; init; }
}
```

---

## Job Execution and Management

### Creating a Configurable Job

Implement `IConfigurableJob<TConfig>` to define a job with configuration settings:

```c#
public class ExampleJob : IConfigurableJob<JobConfig>
{
    public async Task ExecuteAsync(JobConfig config, CancellationToken cancellationToken)
    {
        Console.WriteLine($"Executing {config.JobName}");
        await Task.Delay(1000, cancellationToken);
    }
}
```

### Watching Configuration Changes

The `JobConfigHostedWatcherService<TJob, TConfig>` monitors job configuration changes and updates jobs accordingly.

```c#
services.AddHostedService<JobConfigHostedWatcherService<ExampleJob, JobConfig>>();
```

---

## Job Health Monitoring

### Adding a Job Health Check

Excalibur.Jobs provides a **heartbeat mechanism** to track job health.

```c#
public class JobHealthCheck : IHealthCheck
{
    public static void Heartbeat(string jobName)
    {
        LastHeartbeats[jobName] = DateTime.UtcNow.ToBinary();
    }
}
```

---

## Job Factory Service

The `JobConfigHostedWatcherServiceFactory` dynamically creates job watchers for managing job execution based on configuration settings.

### Usage

```c#
var watcherService = await jobFactory.CreateAsync<ExampleJob, JobConfig>();
```

---

## Summary

- **Excalibur.Jobs** provides a robust and configurable job execution framework.
- **Health checks** ensure job reliability and status monitoring.
- **CRON scheduling** enables flexible execution timing.
- **Dynamic configuration** allows real-time job updates.
- **Job watcher service** automatically applies configuration changes.

By integrating **Excalibur.Jobs**, developers can streamline job scheduling, enhance monitoring, and ensure robust execution workflows.

🎉 **Get started with Excalibur.Jobs today!** 🚀

---

## 💡 Need More Help?

Check out our **[Wiki](https://github.com/TrigintaFaces/Excalibur/wiki)** or open an **[Issue](https://github.com/TrigintaFaces/Excalibur/issues)**. 🚀

🤝 Contributing
Want to improve Excalibur? Feel free to contribute by opening issues or pull requests in our [GitHub Repository](https://github.com/TrigintaFaces/Excalibur).
