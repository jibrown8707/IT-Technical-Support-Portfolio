# Intune Device Management

## Incident Overview

Ticket: INC6094726
Requester: Omar West
Environment: Simulated enterprise environment

A managed laptop (LT-209) had not checked in since an updated Wi-Fi configuration profile was assigned. The device was online, but its profile status remained pending.

## Investigation

- Reviewed LT-209 in the Microsoft Intune admin center.
- Identified the last check-in as 08:10 the previous day.
- Confirmed that the Field Wi-Fi v4 profile was assigned to the Field laptops group and remained pending.
- Documented the initial findings in the service desk case notes.

## Troubleshooting and Resolution

- Initiated a remote synchronization request for LT-209.
- Polled the device check-in and configuration profile status.
- Verified that the device checked in and the profile status changed to Succeeded.

## Follow-Up Request

A second online laptop (LT-210) showed a similar issue.

- Ran an initial test with the remote action set to None.
- Changed the remote action to Sync following the owner's approval.
- Retested and confirmed that the device checked in and reported its assigned profile.
- Reviewed an offline comparison device (LT-211) and confirmed that its check-in remained unchanged pending reconnection.

## Documentation

Attached the original test results, successful retest, and offline comparison to the service handoff. Saved the final resolution notes.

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
- Incident documentation and service handoff

## Screenshots

Screenshots are included in this directory to document the investigation, corrective actions, verification results, and resolution.
