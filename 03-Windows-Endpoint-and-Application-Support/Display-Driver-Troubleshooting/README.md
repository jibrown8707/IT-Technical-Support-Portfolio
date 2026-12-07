# Display Driver Troubleshooting

## Overview

Investigated intermittent screen blackouts on a Windows 11 laptop following reported Windows updates.

## Incident Details

- Incident: INC3707612
- Requester: Priya Nair
- Priority: P3 Moderate
- Operating System: Windows 11 Enterprise 23H2
- Environment: Simulated enterprise environment

## Step 1: Review the Incident

The user reported that her screen briefly went black approximately once an hour before recovering automatically.

![Incident Report](01-Display-Driver-Incident.png)

## Step 2: Review Event Viewer

Navigated to Windows Logs > System in Event Viewer.

Identified multiple Display Event ID 4101 warnings indicating that the graphics driver stopped responding and recovered.

![Event Viewer](02-Display-Driver-Event-Log.png)

## Step 3: Inspect the Graphics Driver

Opened Device Manager and reviewed the display adapter's driver properties.

- Display Adapter: CoreWave(R) UHD Graphics 620
- Driver Version: 31.0.101.5590
- Driver Date: September 9, 2026

Confirmed that the Roll Back Driver option was available.

![Driver Properties](03-Display-Driver-Version-and-Date.png)

## Step 4: Roll Back the Driver

Selected Roll Back Driver and chose the reason:

"Previous version of the driver seemed more reliable."

Restored the previously installed driver as a corrective action for the reported display instability.

![Driver Rollback](04-Display-Driver-Rollback.png)

## Step 5: Document the Resolution

Recorded the event log findings, original driver version, and corrective action in the incident resolution notes.

![Resolution Notes](05-Resolution-Notes.png)

## Outcome

Identified recurring graphics driver failures and performed a driver rollback. Further monitoring would be needed to confirm that the screen blackouts no longer occur.

## Tools Used

- Windows Event Viewer
- Device Manager
- Windows 11
- Service Desk

## Skills Demonstrated

- Windows endpoint troubleshooting
- Event log analysis
- Driver troubleshooting and rollback
- Incident documentation
