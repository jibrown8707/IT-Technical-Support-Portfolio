# DHCP Lease Recovery

## Incident Overview

A user reported being unable to access email, the company intranet, or websites after connecting their laptop to a docking station at a shared workstation.

## Step 1: Review the Reported Incident

Reviewed the incident to understand the circumstances surrounding the connectivity failure.

The user reported that the monitors were functioning and the network cable was connected, but network resources remained inaccessible.

![Incident Report](01-DHCP-Incident-Report.png)

## Step 2: Investigate the Connectivity Failure

Reviewed the browser error and Windows network connection status.

The browser displayed the following error:

`DNS_PROBE_FINISHED_NXDOMAIN`

Windows also displayed an unidentified network with no internet access.

Although the browser reported a DNS-related error, the network connection status indicated that further investigation of the underlying network configuration was necessary.

![Connectivity Failure](02-DHCP-Connectivity-Failure.png)

## Step 3: Examine the Network Configuration

Opened Windows Command Prompt and executed:

```cmd
ipconfig /all
```

This command displays detailed network adapter and TCP/IP configuration information.

The following settings were observed:

- Hostname: NL-LPT-PIPA
- DNS suffix: northline.corp
- DHCP enabled: Yes
- Autoconfiguration enabled: Yes
- IPv4 address: 169.254.23.11
- Subnet mask: 255.255.0.0
- Default gateway: Not assigned

The 169.254.x.x address indicated that the workstation was using Automatic Private IP Addressing (APIPA).

APIPA allows Windows to assign itself a link-local IP address when it cannot obtain an address from a DHCP server.

The APIPA address and missing default gateway indicated that the workstation had not obtained the required corporate network configuration.

![Initial Network Diagnostics](03-DHCP-Initial-Network-Diagnostics.png)

## Step 4: Restore the DHCP Configuration

Executed the following commands, as documented in the incident resolution notes:

```cmd
ipconfig /release
ipconfig /renew
```

The release command releases the current DHCP configuration, while the renew command requests a new DHCP lease.

The workstation successfully obtained the following configuration:

- IPv4 address: 10.20.14.88
- Subnet mask: 255.255.255.0
- Default gateway: 10.20.14.1

This restored the workstation's corporate network configuration without manually assigning a static IP address.

## Step 5: Verify Network Connectivity

Executed the following commands:

```cmd
ping 10.20.14.88
ping 10.20.14.1
```

The first command targeted the workstation's own IP address to verify local TCP/IP responsiveness.

The second command targeted the default gateway to verify that the workstation could communicate with its local gateway.

Both tests returned the following results:

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%
- Minimum response time: 3 ms
- Maximum response time: 4 ms
- Average response time: 3 ms

Successful communication with the default gateway confirmed local network reachability.

![Network Connectivity Verification](04-DHCP-Lease-Recovery.png)

## Step 6: Document the Resolution

Verified restored access to the internal company portal and documented the initial network configuration, DHCP lease recovery commands, and corrective results in the incident resolution notes.

![Resolution Notes](05-DHCP-Resolution-Notes.png)

## Resolution Summary

The workstation failed to obtain a valid DHCP configuration and assigned itself an APIPA address.

Releasing and renewing the DHCP lease restored the appropriate IP address, subnet mask, and default gateway.

Successful ping tests confirmed local TCP/IP responsiveness and default gateway reachability. Access to the internal company portal was also restored.

## Technical Skills Demonstrated

- Windows network troubleshooting
- TCP/IP configuration analysis
- IPv4 addressing
- APIPA identification
- DHCP lease recovery
- Default gateway verification
- ICMP connectivity testing
- Command-line diagnostics
- Incident resolution documentation

## Tools Used

- Windows Command Prompt
- ipconfig
- ping
- Windows network settings
- Web browser
- SysDesks simulated enterprise support environment
