# Default Gateway Troubleshooting

## Incident Overview

- Incident ID: INC6905983
- Requester: Bea Owens
- Device: Kiosk K34
- Operating System: Windows 11
- Environment: SysDesks IT Support Simulation

## Step 1: Review the Incident

The requester reported that kiosk K34 was being returned to service after a rebuild. The kiosk's setup screen opened successfully, but the offsite service timed out.

The requester also indicated that the kiosk had its own assigned IP address.

![Gateway Incident](01-Gateway-Incident.png)

## Step 2: Inspect the Routing Table

I opened Command Prompt and ran:

`route print`

The routing table displayed the following:

- IPv4 address: 10.20.14.88
- Local network: 10.20.14.0
- Subnet mask: 255.255.255.0
- Default gateway: 0.0.0.0

The results indicated that the kiosk had a local network route but was missing a usable default gateway.

A default gateway allows a device to communicate with destinations outside its local network.

![Missing Default Gateway](02-Missing-Default-Gateway.png)

## Step 3: Review the Approved Network Configuration

I ran the following command to review the kiosk's documented network settings:

`type C:\Support\Kiosk34.txt`

The file displayed the following approved configuration:

- Static IP address: 10.20.14.88
- Subnet mask: 255.255.255.0
- Default gateway: 10.20.14.1

I compared the approved settings with the existing routing table and identified the missing default gateway.

Reviewing the documented configuration ensured that I could correct the issue without changing the kiosk's assigned IP address.

![Approved Network Settings](03-Approved-Network-Settings.png)

## Step 4: Restore the Default Gateway

I ran the following command:

`netsh interface ipv4 set address name=Ethernet static 10.20.14.88 255.255.255.0 gateway=10.20.14.1`

The command returned "Ok.", indicating that the configuration change was accepted.

This restored the default gateway while retaining the assigned static IP address and subnet mask.

![Default Gateway Configuration](04-Default-Gateway-Configuration.png)

## Step 5: Verify the Updated Routing Table

I ran:

`route print`

The updated routing table confirmed the following:

- IPv4 address: 10.20.14.88
- Subnet mask: 255.255.255.0
- Default gateway: 10.20.14.1

The results confirmed that the default gateway was successfully configured and the local network route remained unchanged.

![Default Gateway Verification](05-Default-Gateway-Verification.png)

## Step 6: Verify External Network Connectivity

I ran:

`ping 8.8.8.8`

The test returned the following results:

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%
- Minimum response time: 3 ms
- Maximum response time: 4 ms
- Average response time: 3 ms

All four ping requests received successful replies, confirming external IP connectivity.

Testing an IP address directly allowed me to verify network connectivity without relying on DNS name resolution.

![External Network Connectivity Verification](06-External-Network-Connectivity-Verification.png)

## Step 7: Document the Resolution

I documented and saved the resolution notes in the service desk ticket, including the identified issue, approved network settings, corrective action, and connectivity test results.

![Resolution Notes](07-Resolution-Notes.png)

## Resolution Summary

Identified a missing default gateway on kiosk K34 and restored the approved gateway address of 10.20.14.1 while preserving the assigned static IP address and subnet mask.

Verified the updated routing table and confirmed external network connectivity with four successful ping replies and zero packet loss.

The specific offsite service was not independently tested.

## Tools and Technologies

- Windows 11
- Windows Command Prompt
- TCP/IP
- IPv4
- Netsh
- Ping
- SysDesks Service Desk

## Skills Demonstrated

- Network connectivity troubleshooting
- Routing table analysis
- Root cause identification
- Static IP configuration
- Default gateway configuration
- Network connectivity verification
- Incident documentation
