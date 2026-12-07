# Approved Software Installation

## Incident Overview

- Requester: James Okafor
- Asset: NL-L0602
- Device: Lenova ThinkPro P14s
- Operating System: Windows 11 Enterprise 23H2
- Environment: IT Support Simulation

## Step 1: Review the Incident

The requester reported that he was traveling for work on Monday and could not locate the VPN client on his laptop. He had almost downloaded a VPN client from an online search result but requested assistance installing the company-approved version.

I reviewed the incident to identify the required application and ensure that the software was obtained from an approved corporate source.

A Virtual Private Network (VPN) provides a secure connection to corporate network resources when employees are working remotely.

![Approved Software Incident](01-Approved-Software-Incident.png)

## Step 2: Review Installed Applications

I connected remotely to the user's workstation within the simulated support environment and navigated to:

Settings > Apps > Installed apps

The workstation displayed four installed applications:

- ArchiveZip 24.08
- Atar Browser
- Meetly Workplace
- WorkSuite 365 Apps

All four applications were marked as managed by Northline Corp.

The VPN client was not listed among the installed applications.

Reviewing the installed applications established a baseline and confirmed that the required software was missing before proceeding with installation.

![Installed Apps Baseline](02-Installed-Apps-Baseline.png)

## Step 3: Locate the Approved Software

I opened the Company Software Portal and located the Northline VPN Client.

The application details displayed:

- Application: Northline VPN Client
- Publisher: Northline IT
- Version: 4.10.07061
- Size: 52 MB
- Category: Security and network

Using the Company Software Portal ensured that the application was obtained from an organization-approved source rather than an unverified website.

This reduces the risk of installing unauthorized software, malicious applications, or incompatible software versions.

![Company Software Portal](03-Company-Software-Portal.png)

## Step 4: Launch the Setup Wizard

I downloaded the approved Northline VPN Client through the Company Software Portal and launched the setup wizard.

The wizard displayed the application version as 4.10.07061 and identified Northline IT as the publisher.

Downloading an installer does not automatically install the application. Running the setup wizard is necessary to complete the installation process.

![VPN Client Setup Wizard](04-VPN-Client-Setup-Wizard.png)

## Step 5: Review Installation Settings

I proceeded through the setup wizard and reviewed the installation settings.

The following settings were displayed:

- Installation directory: C:\Program Files\Northline VPN Client
- Required disk space: 52 MB
- Create a desktop shortcut: Enabled

I retained the default installation directory and desktop shortcut option before proceeding with installation.

Using the default installation directory maintains a standard application location, while the desktop shortcut makes the VPN client easier for the employee to locate.

![VPN Client Installation Settings](05-VPN-Client-Installation-Settings.png)

## Step 6: Verify Installation Completion

The setup wizard displayed the following confirmation:

Installation completed successfully.

The wizard confirmed that the Northline VPN Client had been installed in the selected Program Files directory and that a shortcut had been placed on the desktop.

This confirmed successful completion of the software installation.

![VPN Client Installation Complete](06-VPN-Client-Installation-Complete.png)

## Step 7: Document the Resolution

I documented and saved the resolution notes in the service desk ticket.

The documentation included:

- Remote workstation investigation
- Review of installed applications
- Confirmation that the VPN client was missing
- Identification of the company-approved software
- Download of Northline VPN Client version 4.10.07061
- Successful installation through the setup wizard

![Incident Resolution](07-Incident-Resolution.png)

## Resolution Summary

Confirmed that the required VPN client was missing from the employee's workstation. Located and downloaded the approved Northline VPN Client version 4.10.07061 through the Company Software Portal.

Completed the installation using the default installation settings and verified successful completion through the setup wizard.

The application was successfully installed. VPN authentication and remote network connectivity were not independently tested.

## Tools and Technologies

- Windows 11 Enterprise
- Windows Settings
- Installed Apps
- Company Software Portal
- Software Setup Wizard
- Virtual Private Network (VPN)
- Remote Desktop Support
- Service Desk

## Skills Demonstrated

- Remote workstation support
- Software inventory review
- Approved software installation
- Application version identification
- Software security awareness
- Installation configuration
- Installation verification
- Incident documentation
