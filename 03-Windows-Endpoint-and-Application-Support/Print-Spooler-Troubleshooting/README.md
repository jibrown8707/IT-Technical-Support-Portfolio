# Print Spooler Troubleshooting

## Project Overview

This project demonstrates Windows print service troubleshooting, print queue remediation, service recovery, and incident documentation in a simulated enterprise IT support environment.

## Incident Details

- Incident ID: INC4776446
- Requester: Aisha Banks
- Asset: NL-L0520
- Operating System: Windows 11 Enterprise 23H2
- IP Address: 10.20.14.40
- Network Status: Connected

The requester reported that printing temporarily resumed after restarting the computer but stopped working again approximately one minute later. Four print jobs were reportedly stuck in a "Deleting" state.

![Print Spooler Incident](01-Print-Spooler-Incident.png)

## Troubleshooting Process

### Step 1: Inspect the Print Spooler Service

Opened Windows Services and located the Print Spooler service.

Initial findings:

- Service status: Stopped
- Startup type: Automatic

The Print Spooler manages queued print jobs and communication between Windows and printers. Its stopped state explained why printing was unavailable.

Because restarting the computer had only provided temporary relief, further investigation of the print queue was necessary.

![Print Spooler Service Stopped](02-Services-Print-Spooler-Stopped.png)

### Step 2: Investigate Queued Print Files

Opened File Explorer and navigated to the Windows print spool directory:

```
C:\Windows\System32\spool\PRINTERS
```

Identified six remaining spool files:

- FP00012.SHD
- FP00012.SPL
- FP00013.SHD
- FP00013.SPL
- FP00014.SHD
- FP00014.SPL

The .SHD files contain print job metadata, while the .SPL files contain spooled print data.

The remaining files indicated that print jobs had not been successfully cleared from the queue.

![Queued Print Files](03-File-Explorer-Queued-Print-Files.png)

### Step 3: Clear the Print Queue

Removed all six spool files while the Print Spooler service was stopped.

Verified that the PRINTERS directory was empty.

Clearing the queued files allowed the service to restart without attempting to process the potentially problematic print jobs again.

![Cleared Print Queue](04-File-Explorer-Cleared-Print-Queue.png)

### Step 4: Restart the Print Spooler Service

Opened Command Prompt and executed:

```cmd
net start spooler
```

Command output:

```
The Print Spooler service is starting.
The Print Spooler service was started successfully.
```

This confirmed that Windows successfully started the Print Spooler service after the queue was cleared.

### Step 5: Verify Service Recovery

Executed the following command to independently verify the service status:

```cmd
sc query spooler
```

Command output:

```
SERVICE_NAME: Spooler
TYPE               : 10 WIN32_OWN_PROCESS
STATE              : 4 RUNNING
WIN32_EXIT_CODE    : 0 (0x0)
SERVICE_EXIT_CODE  : 0 (0x0)
CHECKPOINT         : 0x0
WAIT_HINT          : 0x0
```

Verification confirmed that the Print Spooler service was running with no reported service errors at the time of testing.

![Print Spooler Service Recovery](05-Print-Spooler-Service-Recovery.png)

### Step 6: Document the Resolution

Recorded the initial findings, corrective actions, commands executed, and verified service status in the incident resolution notes.

The resolution note was successfully saved.

![Resolution Notes](06-Resolution-Notes.png)

## Resolution Summary

- Identified the stopped Print Spooler service.
- Investigated the Windows print spool directory.
- Removed six remaining spool files.
- Verified that the print queue directory was empty.
- Successfully restarted the Print Spooler service.
- Confirmed the service was running with zero reported exit errors.
- Documented the troubleshooting process and resolution.

Service recovery was verified. Successful physical printing and sustained service operation were not independently tested in the available lab evidence.

## Tools and Technologies

- Windows 11 Enterprise
- Windows Services
- Windows File Explorer
- Windows Command Prompt
- Windows Print Spooler
- Service Desk

## Skills Demonstrated

- Windows service troubleshooting
- Print queue investigation and remediation
- Command-line service administration
- Windows file system navigation
- Service recovery and verification
- Technical incident documentation
- Structured troubleshooting methodology
