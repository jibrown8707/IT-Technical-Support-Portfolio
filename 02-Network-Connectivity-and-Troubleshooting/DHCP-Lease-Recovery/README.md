# DHCP Lease Recovery

## Incident Overview

A user reported being unable to access the internal company portal due to a network connectivity issue.

## Step 1: Review the Reported Incident

Reviewed the incident to identify the affected service and understand the reported connectivity issue before making changes to the workstation.

![DHCP Incident Report](01-DHCP-Incident-Report.png)

## Step 2: Investigate the Connectivity Failure

Examined the reported connectivity failure to establish a baseline before performing network diagnostics.

Establishing a baseline helps determine whether subsequent troubleshooting actions successfully address the original issue.

![Connectivity Failure](02-DHCP-Connectivity-Failure.png)

## Step 3: Examine the Network Configuration

Opened Windows Command Prompt and executed the following command:

```cmd
ipconfig /all
```

This command displays detailed network adapter information, including IP addresses, subnet masks, default gateways, DNS servers, and DHCP configuration.

The following configuration was observed:

- DHCP enabled: Yes
- IPv4 address: 169.254.23.11
- Subnet mask: 255.255.0.0
- Default gateway: Not assigned

The 169.254.x.x address indicated that the workstation was using Automatic Private IP Addressing (APIPA).

Windows assigns an APIPA address when a DHCP-enabled network adapter cannot obtain an IP address from a DHCP server.

Without a valid corporate network configuration and default gateway, the workstation could not communicate normally with the required network resources.

![Initial Network Diagnostics](03-DHCP-Initial-Network-Diagnostics.png)

## Step 4: Release and Renew the DHCP Lease

Executed the following commands:

```cmd
ipconfig /release
ipconfig /renew
```

The release command releases the current DHCP configuration, while the renew command requests a new configuration from the DHCP server.

Following the renewal, the workstation received the following network configuration:

- IPv4 address: 10.20.14.88
- Subnet mask: 255.255.255.0
- Default gateway: 10.20.14.1

The new configuration confirmed that the workstation had successfully obtained a valid DHCP lease.

## Step 5: Verify Network Configuration and Connectivity

Executed the following command:

```cmd
ping 10.20.14.88
```

The results showed:

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%

Because this command targeted the workstation's own IP address, it verified local TCP/IP responsiveness rather than connectivity to an external network device.

The internal company portal was subsequently accessed successfully through the web browser, confirming that the originally reported service was accessible.

![DHCP Lease Recovery](04-DHCP-Lease-Recovery.png)

## Step 6: Document the Resolution

Documented the initial network configuration, identified DHCP lease issue, corrective actions, and successful restoration of internal portal access in the incident resolution notes.

![Resolution Notes](05-DHCP-Resolution-Notes.png)

## Resolution Summary

The workstation was using an APIPA address instead of a valid corporate network configuration. Releasing and renewing the DHCP lease restored the appropriate IP address, subnet mask, and default gateway.

Successful access to the internal company portal confirmed that the reported connectivity issue was resolved.

## Technical Skills Demonstrated

- Windows network troubleshooting
- TCP/IP configuration analysis
- IPv4 addressing
- Subnet mask identification
- APIPA identification
- DHCP lease recovery
- Default gateway identification
- Command-line diagnostics
- Connectivity verification
- Incident resolution documentation

## Tools Used

- Windows Command Prompt
- ipconfig
- ping
- Web browser
- SysDesks simulated enterprise support environment
