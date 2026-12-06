# DNS Cache Troubleshooting

## Incident Overview

A user reported being unable to access the internal company portal after a service outage had ended. Other employees were able to access the same portal, suggesting that the issue was specific to the user's workstation rather than an ongoing service outage.

## Step 1: Investigate the Network Configuration

Opened Command Prompt and executed the following command:

```cmd
ipconfig /all
```

This command displays detailed network adapter configuration, including IP addressing, DHCP status, subnet mask, default gateway, and DNS server information.

The workstation displayed the following configuration:

- IPv4 address: 10.20.14.88
- Subnet mask: 255.255.255.0
- Default gateway: 10.20.14.1
- DNS server: 10.40.8.53
- DHCP enabled: Yes
- DNS suffix: northline.corp

The workstation had a valid IP configuration, with a default gateway and DNS server assigned. This helped narrow the investigation toward DNS name resolution rather than a missing IP address or default gateway.

Next, executed:

```cmd
ipconfig /displaydns
```

This command displays the contents of the local DNS resolver cache.

The output contained an entry for `internal-portal.corp` with the following result:

```text
Name does not exist.
```

This identified a negative DNS cache entry, meaning the workstation had stored a previous unsuccessful attempt to resolve the portal's hostname.

Windows temporarily caches both successful and unsuccessful DNS lookup results. A cached unsuccessful result can prevent a workstation from resolving a hostname even after the underlying service or DNS issue has been corrected.

![DNS Cache Diagnostics](01-DNS-Cache-Diagnostics.png)

## Step 2: Clear the DNS Resolver Cache

Executed the following command:

```cmd
ipconfig /flushdns
```

The command returned:

```text
Successfully flushed the DNS Resolver Cache.
```

Clearing the DNS resolver cache removed previously stored DNS lookup results, including the negative entry associated with the internal portal.

This allows the workstation to perform a fresh DNS lookup instead of continuing to rely on the previously cached failure.

No changes to the workstation's IP address, default gateway, or DNS server configuration were necessary.

![Flushed DNS Resolver Cache](02-Flushed-DNS-Resolver.png)

## Step 3: Verify DNS Name Resolution

Executed the following command:

```cmd
nslookup internal-portal.corp
```

The command returned:

```text
Server:  UnKnown
Address: 10.40.8.53

Name:    internal-portal.corp
Address: 10.20.14.50
```

The configured DNS server successfully resolved the internal portal's hostname to the IP address 10.20.14.50.

The server name displayed as UnKnown because the DNS server's own hostname was not resolved. This did not prevent the requested hostname from resolving successfully.

This test confirmed that the DNS server could provide a valid IP address for the internal portal.

## Step 4: Verify Network Reachability

Executed the following command:

```cmd
ping internal-portal.corp
```

The hostname successfully resolved to 10.20.14.50, and the destination returned four successful replies.

Results:

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%
- Minimum response time: 3 ms
- Maximum response time: 4 ms
- Average response time: 3 ms
- Time to Live (TTL): 118

The successful ping confirmed that the workstation could resolve the hostname and communicate with the destination at the network level.

Using both nslookup and ping helped verify DNS server resolution and network reachability following the corrective action.

![DNS Resolution and Connectivity Verification](03-DNS-Resolution-Verification.png)

## Step 5: Document the Resolution

Documented the initial network configuration, identified DNS cache issue, corrective action, and verification results in the service desk ticket.

The resolution note included the commands executed, the successfully resolved IP address, the DNS server used, and the results of the connectivity test.

![DNS Resolution Notes](04-DNS-Resolution-Notes.png)

## Root Cause

A negative entry in the workstation's local DNS resolver cache prevented the internal portal's hostname from resolving correctly after the reported outage.

## Resolution Summary

- Reviewed the workstation's network configuration.
- Identified a negative DNS cache entry.
- Cleared the local DNS resolver cache.
- Verified successful hostname resolution.
- Confirmed network reachability with 0% packet loss.
- Documented the troubleshooting process and results.

## Technical Skills Demonstrated

- Windows network troubleshooting
- DNS name resolution
- DNS resolver cache diagnostics
- Negative DNS cache identification
- IPv4 configuration analysis
- Command Prompt administration
- Network connectivity verification
- Root cause identification
- Incident resolution and technical documentation

## Tools and Commands Used

- Windows Command Prompt
- ipconfig /all
- ipconfig /displaydns
- ipconfig /flushdns
- nslookup
- ping
- Simulated enterprise service desk
