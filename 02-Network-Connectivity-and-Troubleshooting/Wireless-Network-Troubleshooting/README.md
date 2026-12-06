# Wireless Network Troubleshooting

## Incident Overview

- Incident ID: INC5412140
- Requester: Vera Noel
- Operating System: Windows 11
- Environment: SysDesks IT Support Simulation

## Step 1: Review the Incident

The requester reported that her laptop could access public websites while setting up staff check-in in the lobby but could not access the internal employee portal.

Since public websites were accessible, I investigated whether the laptop was connected to the appropriate wireless network for accessing corporate resources.

![Wireless Network Incident](01-Wireless-Network-Incident.png)

## Step 2: Identify the Wireless Network Configuration

I opened Command Prompt and ran:

`type C:\Support\wlan-status.txt`

The file displayed the following information:

- Active wireless network: Northline-Guest
- Installed corporate wireless profile: Northline-Corp
- Wired dock: Disconnected

The results indicated that the laptop was connected to the guest wireless network instead of the corporate wireless network.

Although the corporate wireless profile was already installed, it was not the active network connection.

## Step 3: Investigate DNS Resolution

I ran the following command to determine whether the laptop could resolve the internal employee portal:

`nslookup internal-portal.corp`

The results showed:

- DNS server: 8.8.8.8
- Requested hostname: internal-portal.corp
- Result: Non-existent domain

The public DNS server could not resolve the internal employee portal.

This explained why public websites were accessible while the internal corporate resource was unavailable.

![Wireless Network Investigation](02-Wireless-Network-Diagnostics.png)

## Step 4: Select the Corporate Wireless Profile

I ran the following command to select the approved corporate wireless profile:

`netsh wlan connect name=Northline-Corp`

The command returned:

Connection request was completed successfully.

Using the existing corporate wireless profile allowed me to request the appropriate network connection without manually changing DNS settings or creating a new wireless profile.

## Step 5: Verify Internal DNS Resolution

I repeated the following command:

`nslookup internal-portal.corp`

The results showed:

- DNS server: 10.20.14.10
- Hostname: internal-portal.corp
- Resolved IP address: 10.20.14.50

The corporate DNS server successfully resolved the internal employee portal to its IP address.

Comparing the original and updated results confirmed that internal DNS resolution was restored after selecting the corporate wireless profile.

![Corporate WiFi and DNS Verification](03-Corporate-WiFi-and-DNS-Verification.png)

## Step 6: Document the Resolution

I documented and saved the resolution notes in the service desk ticket, including the incorrect wireless network, failed DNS lookup, corrective action, and successful DNS verification.

![Wireless Connectivity Resolution](04-Wireless-Connectivity-Resolution-Notes.png)

## Resolution Summary

Identified that the laptop was connected to the guest wireless network instead of the corporate wireless network.

Used the existing corporate wireless profile to request the correct network connection and verified that the corporate DNS server successfully resolved the internal employee portal.

Internal DNS resolution was restored without manually modifying DNS settings. Browser access to the employee portal was not independently verified.

## Tools and Technologies

- Windows 11
- Windows Command Prompt
- Wireless networking
- Domain Name System (DNS)
- Nslookup
- Netsh WLAN
- Corporate wireless profiles
- SysDesks Service Desk

## Skills Demonstrated

- Wireless network troubleshooting
- Guest and corporate network identification
- DNS troubleshooting
- Wireless profile configuration
- Internal DNS resolution verification
- Root cause identification
- Incident documentation
