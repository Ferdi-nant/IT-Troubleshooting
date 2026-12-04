# Ubuntu Server – Configuration Report

## 1. Overview

This document records the initial system assessment of my Ubuntu Server virtual machine.

The assessment covers operating system identification, virtual hardware, memory, storage and network configuration.

The practical work was completed in a VirtualBox virtual machine with AI-assisted guidance.

## 2. Operating System

| Property | Result |
|---|---|
| Operating System | Ubuntu Server |
| Version | 26.04.1 LTS |
| Hostname | ubuntu-server |
| Architecture | x86-64 |
| Kernel | Linux 7.0.0-43-generic |

## 3. Virtual Hardware

| Component | Result |
|---|---|
| Physical CPU | AMD Ryzen 5 5500 |
| Virtual CPUs allocated | 2 |
| Virtualization Platform | Oracle VirtualBox |
| Virtualization Environment | Virtual Machine |

## 4. Memory Assessment

Command used:

`free -h`

| Property | Result |
|---|---|
| Total RAM | 2.6 GiB |
| Used RAM | 366 MiB |
| Free RAM | 2.0 GiB |
| Available RAM | 2.2 GiB |
| Swap | 2.6 GiB |

## 5. Storage Assessment

Command used:

`df -h`

| Property | Result |
|---|---|
| Root partition size | 14 GB |
| Used space | 6.1 GB |
| Available space | 7 GB |

## 6. Network Configuration

Primary network interface: `enp0s3`

| Property | Result |
|---|---|
| Interface Status | UP |
| IPv4 Address | 10.0.2.15 |
| Subnet Prefix | /24 |
| Default Gateway | 10.0.2.2 |
| Network Mode | VirtualBox NAT |

### DNS Configuration

DNS servers identified using `resolvectl status`:

- 192.168.10.1
- fd17:625c:f037:2::3

### Network Interfaces

| Interface | Purpose | Status |
|---|---|---|
| lo | Loopback interface | UNKNOWN |
| enp0s3 | Virtual network interface | UP |

## 7. Connectivity Testing

Command:

`ping -c 4 8.8.8.8`

Results:

- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%

Result: Successful IPv4 connectivity.

## 8. DNS Testing

The following commands were used:

`getent hosts google.com`

`getent ahostsv4 google.com`

`getent ahostsv6 google.com`

Results:

- General DNS resolution: Successful
- IPv4 DNS resolution: Successful
- IPv6 DNS resolution: Successful

This confirms that the server can resolve domain names into both IPv4 and IPv6 addresses.

Note: IPv6 internet connectivity has not yet been independently tested.

## 9. Assessment Conclusion

The initial assessment confirmed that the Ubuntu Server virtual machine is operational.

The server has an active network interface, available memory and storage, successful IPv4 connectivity and functioning IPv4 and IPv6 DNS resolution.

Further practical exercises will investigate Linux administration, network troubleshooting, server security and automation.

## 10. Tools Used

- Ubuntu Server
- Oracle VirtualBox
- Linux Terminal
- GitHub
- AI-assisted learning and documentation

**Project:** IT Troubleshooting – Ubuntu Server Infrastructure Lab

**Author:** Ferdi
