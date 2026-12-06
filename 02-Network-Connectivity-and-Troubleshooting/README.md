# Network Connectivity and Troubleshooting

## Project Overview

This project demonstrates practical network troubleshooting through five simulated enterprise IT support scenarios. Each scenario focuses on identifying connectivity issues, investigating network configurations, implementing corrective actions, and verifying results using Windows networking tools.

## Project Objectives

- Diagnose network connectivity and configuration issues.
- Investigate IP addressing, subnet masks, and default gateways.
- Troubleshoot DNS resolution and cached DNS records.
- Restore appropriate network configurations.
- Investigate corporate and guest wireless network access.
- Verify corrective actions using command-line diagnostic tools.
- Document troubleshooting procedures and resolution results.

## Technical Environment

- SysDesks simulated enterprise support environment
- Windows 11
- Windows Command Prompt
- TCP/IP networking
- Dynamic Host Configuration Protocol (DHCP)
- Domain Name System (DNS)
- Wireless network configuration
- Incident management

## Support Scenarios

### 1. [DHCP Lease Recovery](DHCP-Lease-Recovery/)

Investigated a workstation experiencing network connectivity failure due to an invalid automatically assigned IP address. Renewed the DHCP lease, restored valid network configuration, and verified access to the internal portal.

This scenario demonstrates IP address diagnostics, Automatic Private IP Addressing (APIPA), DHCP lease recovery, and connectivity verification.

### 2. [DNS Cache Troubleshooting](DNS-Cache-Troubleshooting/)

Investigated an internal website resolution failure despite an apparently valid network configuration. Identified a negative DNS cache entry, cleared the DNS resolver cache, and verified successful hostname resolution and network reachability.

This scenario demonstrates DNS cache diagnostics, negative DNS caching, hostname resolution, and command-line troubleshooting.

### 3. [DNS Configuration Failure](DNS-Configuration-Failure/)

Investigated an internal website accessibility issue following a manual DNS configuration change. Compared external IP connectivity with internal hostname resolution, configured the appropriate DNS server, and verified successful DNS resolution.

This scenario demonstrates DNS server configuration, internal name resolution, and distinguishing connectivity failures from DNS-related issues.

### 4. [Default Gateway Troubleshooting](Default-Gateway-Troubleshooting/)

Investigated a statically configured workstation experiencing limited network connectivity. Examined the routing table, compared the configuration with approved network settings, restored the default gateway, and verified external IP reachability.

This scenario demonstrates static IP configuration, routing table analysis, subnet configuration, and default gateway troubleshooting.

### 5. [Wireless Network Troubleshooting](Wireless-Network-Troubleshooting/)

Investigated a staff laptop that could access public websites but could not resolve an internal corporate portal. Identified the guest wireless network configuration, selected the corporate wireless profile, and verified successful internal DNS resolution.

This scenario demonstrates wireless network diagnostics, corporate network access, wireless profile configuration, and internal DNS resolution.

## Command-Line Tools

- `ipconfig /all` - Review detailed network adapter configuration.
- `ipconfig /release` - Release the current DHCP lease.
- `ipconfig /renew` - Request a new DHCP lease.
- `ipconfig /displaydns` - Examine cached DNS records.
- `ipconfig /flushdns` - Clear the DNS resolver cache.
- `nslookup` - Query DNS servers and verify hostname resolution.
- `ping` - Test network reachability using ICMP.
- `route print` - Examine the local routing table.
- `netsh` - Configure network interfaces, DNS settings, and wireless profiles.
- `type` - Read configuration and support documentation files.

## Technical Skills Demonstrated

- Network connectivity troubleshooting
- IPv4 addressing and subnet configuration
- DHCP lease management
- DNS resolution troubleshooting
- DNS cache management
- Static IP configuration
- Default gateway configuration
- Routing table analysis
- Wireless network troubleshooting
- Command-line diagnostics
- Incident resolution documentation

## Troubleshooting Methodology

1. Review the reported incident and identify the affected service.
2. Examine the existing network configuration.
3. Establish a baseline using appropriate diagnostic tools.
4. Identify the configuration issue or probable cause.
5. Implement the appropriate corrective action.
6. Verify the results using relevant diagnostic tests.
7. Document the troubleshooting process and observed results.

## Documentation

Each scenario includes detailed troubleshooting procedures, technical explanations, diagnostic commands, screenshots, and resolution documentation.

All scenarios were performed within imulated enterprise support environment.
