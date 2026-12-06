# DNS Configuration Failure

## Incident Overview

A user reported being able to access public websites such as Google but could not access the company intranet at `intranet.northwind.example`.

The user had manually changed a DNS setting after reading an online forum and could not remember the original configuration.

The objective was to identify the incorrect network setting and restore internal hostname resolution.

## Step 1: Review the Incident

Reviewed the service desk ticket to understand the reported symptoms and identify recent configuration changes.

The user's ability to access public websites suggested that general network connectivity was available. The recent DNS configuration change provided an important starting point for the investigation.

![Incident Report](01-DNS-Configuration-Incident.png)

## Step 2: Investigate the Name Resolution Failure

Reviewed the browser error displayed when attempting to access an internal company resource.

The browser displayed:

`ERR_NAME_NOT_RESOLVED`

This indicated that the browser could not resolve the internal hostname to an IP address.

The browser screenshot showed `internal-portal.corp`, while the hostname specifically reported in the incident was `intranet.northwind.example`.

The reported hostname was subsequently tested through Command Prompt.

![DNS Name Resolution Failure](02-DNS-Name-Resolution-Failure.png)

## Step 3: Examine the Network Configuration

Opened Command Prompt and executed:

```cmd
ipconfig /all
```

This command displays detailed network adapter configuration, including IP addressing, DHCP status, default gateway, and DNS servers.

The Ethernet adapter displayed the following configuration:

- DHCP Enabled: Yes
- IPv4 Address: 10.20.14.88
- Subnet Mask: 255.255.255.0
- Default Gateway: 10.20.14.1
- DNS Server: 8.8.8.8
- DNS Suffix: northline.corp

The workstation had a valid private IP address and a configured default gateway. However, it was configured to use Google's public DNS server instead of the company's internal DNS server.

Public DNS servers generally cannot resolve private corporate DNS records.

![DNS Configuration Diagnostic](03-DNS-Configuration-Diagnostic.png)

## Step 4: Test External Network Connectivity

Executed:

```cmd
ping 8.8.8.8
```

This command tested external IP connectivity without relying on DNS hostname resolution.

Results:

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%
- Minimum response time: 3 ms
- Maximum response time: 4 ms
- Average response time: 3 ms

The successful replies confirmed that the workstation could communicate with an external IP address.

This helped narrow the investigation from a general connectivity problem to a potential name resolution issue.

![External Connectivity Test](04-External-Connectivity-Test.png)

## Step 5: Test Internal Hostname Resolution

Executed:

```cmd
ping intranet.northwind.example
```

The command returned:

```text
Ping request could not find host intranet.northwind.example.
Please check the name and try again.
```

Unlike the successful external IP connectivity test, the internal hostname could not be resolved.

The failure occurred during hostname resolution, before ICMP echo requests could be sent to the destination.

Combined with the network configuration findings and the user's reported DNS change, this supported the diagnosis of an incorrect DNS server configuration.

![Intranet Ping Failure](05-Intranet-Ping-Failure.png)

## Step 6: Correct the DNS Configuration

Reconfigured the Ethernet adapter to use the company's internal DNS server.

Executed:

```cmd
netsh interface ip set dns name=Ethernet static 10.40.8.53
```

The `netsh` command allows administrators to view and modify Windows network configuration.

This command specifically changed the DNS server assigned to the Ethernet adapter without modifying the workstation's IP address or default gateway.

To verify the corrected DNS configuration, executed:

```cmd
nslookup intranet.northwind.example
```

Results:

```text
Server:  UnKnown
Address: 10.40.8.53

Name:    intranet.northwind.example
Address: 10.40.12.20
```

The internal DNS server successfully resolved the intranet hostname to its corresponding IP address.

The server name appearing as `UnKnown` did not indicate a failed lookup, as the requested hostname was successfully resolved.

![DNS Configuration Fix and Verification](06-DNS-Configuration-Fix.png)

## Step 7: Document the Resolution

Documented the diagnostic findings, corrective action, commands executed, and successful DNS resolution in the service desk ticket.

Saved the resolution note to maintain a record of the troubleshooting process.

![Resolution Service Note](07-Resolution-Service-Note.png)

## Root Cause

The workstation was configured to use a public DNS server that could not resolve the company's private intranet hostname.

## Resolution Summary

- Reviewed the reported connectivity issue and recent DNS configuration change.
- Examined the workstation's network configuration.
- Confirmed external IP connectivity.
- Identified an internal hostname resolution failure.
- Reconfigured the Ethernet adapter to use the corporate DNS server.
- Verified successful internal hostname resolution using nslookup.
- Documented and saved the resolution notes.

Internal DNS resolution was successfully restored. Browser-level access following the correction was not captured in the available screenshots.

## Technical Skills Demonstrated

- Windows network troubleshooting
- DNS configuration and name resolution
- TCP/IP fundamentals
- Command Prompt administration
- Network adapter configuration
- External connectivity testing
- Root cause identification
- Resolution verification
- IT service desk documentation

## Tools and Commands Used

- Windows Command Prompt
- ipconfig /all
- ping
- netsh
- nslookup
- SysDesks incident management

## Lab Environment

This scenario was completed in Simulated enterprise IT support environment.
