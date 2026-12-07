# Intune Device Management

## Incident Overview

Ticket: INC6094726
Requester: Omar West
Environment: SysDesks simulated enterprise environment

A managed laptop (LT-209) had not checked in since an updated Wi-Fi configuration profile was assigned. The device was online, but its profile status remained pending.

![Incident](01-Intune-Device-Management-Incident.png)

## Investigation

Accessed the Microsoft Intune admin center to review the managed device.

![Intune Admin Center](02-Microsoft-Intune-Admin-Center.png)

Identified the last device check-in as 08:10 the previous day and documented the finding.

![Last Check-In](03-Intune-Last-Check-In-Documentation.png)

Confirmed that the Field Wi-Fi v4 configuration profile was assigned to the Field laptops group and remained pending.

![Device Configuration](04-Intune-Device-Configuration-Baseline.png)

Documented the assigned profile in the service desk case notes.

![Assigned Profile](05-Intune-Assigned-Profile-Documentation.png)

## Troubleshooting and Resolution

Initiated a remote synchronization request for LT-209.

![Sync Request](06-Intune-Device-Sync-Request.png)

Configured a client check to poll the device check-in and profile status.

![Client Check](07-Intune-Client-Check-Configuration.png)

Verified that LT-209 checked in after the synchronization request and that Field Wi-Fi v4 reported Succeeded.

![Sync Verification](08-Intune-Device-LT209-Sync-Verification.png)

## Follow-Up Request

Reviewed a second online laptop (LT-210) experiencing a similar issue.

![Follow-Up Work Order](09-LT210-Follow-Up-Work-Order.png)

Ran an initial test with the remote action set to None. The profile report continued to show the previous evaluation time.

![Original Sample Result](10-LT210-Original-Sample-Result.png)

Changed the remote action from None to Sync following the owner's approval. Retesting confirmed that the device checked in and reported its assigned profile.

![Remote Sync Configuration](11-LT210-Remote-Sync-Configuration.png)

## Offline Device Verification

Reviewed LT-211 as an independent comparison device.

![LT211 Work Order](13-LT211-Work-Order.png)

Confirmed that the device was offline and its last check-in remained unchanged pending reconnection. No changes were made to the device.

![Offline Device Verification](14-LT211-Offline-Device-Verification.png)

## Service Handoff and Documentation

Attached the original test result, successful LT-210 retest, and offline device comparison to the service handoff.

![Service Handoff](15-Service-Handoff-Documentation.png)

Documented the troubleshooting steps and saved the final resolution notes.

![Resolution Notes](16-Resolution-Notes.png)

## Tools and Technologies

- Microsoft Intune admin center
- Northline Service Desk
- Device configuration profiles
- Remote device synchronization

## Skills Demonstrated

- Endpoint device management
- Configuration profile troubleshooting
- Remote device synchronization
- Device status verification
- Incident documentation
- Service handoff
