# Windows Performance Troubleshooting

## Incident Overview

- Incident ID: INC3500493
- Requester: Sofia Alvarez
- Environment: IT Support Simulation

The requester reported that multiple applications launched automatically after signing in, causing a delay of more than five minutes before the desktop became usable.

![Incident Report](01-Windows-Performance-Incident.png)

## Step 1: Review System Performance

Opened Task Manager and reviewed CPU, memory, disk, and network utilization to identify applications consuming system resources.

![Performance Baseline](02-Task-Manager-Performance-Baseline.png)

## Step 2: Investigate Startup Applications

Navigated to Startup apps in Task Manager and identified 17 enabled startup entries out of 20.

Reviewed startup impact and identified nonessential applications that could be disabled.

![Startup Apps Baseline](03-Startup-Apps-Baseline.png)

## Step 3: Optimize Startup Configuration

Disabled six approved startup applications:

- Spotify
- Zoom Workplace
- Steam Client Bootstrapper
- Adobe Acrobat Startup Utility
- iTunesHelper
- Epic Games Launcher

Retained corporate applications, security agents, and hardware-related utilities.

Verified that the number of enabled startup entries decreased from 17 to 11 without uninstalling any applications.

![Startup Optimization](04-Startup-Apps-Optimization.png)

## Step 4: Document the Resolution

Recorded the initial findings, configuration changes, and verification results in the service desk incident.

![Resolution Notes](05-Resolution-Notes.png)

## Resolution Summary

Reduced unnecessary startup activity while preserving installed applications and essential corporate services.

Verified the updated startup configuration. Actual sign-in performance was not timed.

## Tools Used

- Windows 11
- Task Manager
- Service Desk

## Skills Demonstrated

- Windows performance troubleshooting
- Resource utilization analysis
- Startup application management
- Configuration verification
- Incident documentation
