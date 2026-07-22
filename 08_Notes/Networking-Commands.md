# Networking Commands

This file contains important networking commands learned during my AI + Cybersecurity learning journey.

---

## 1. `ipconfig`

### Purpose

Displays basic IP configuration information for the computer.

### Command

```powershell
ipconfig
```

### Useful for

* Checking the computer's IPv4 address
* Checking the default gateway
* Basic network troubleshooting

### Example

```text
IPv4 Address: 192.168.1.10
Default Gateway: 192.168.1.1
```

---

## 2. `ipconfig /all`

### Purpose

Displays detailed information about all network adapters.

### Command

```powershell
ipconfig /all
```

### Useful for

* Finding IPv4 address
* Finding MAC address (Physical Address)
* Finding Default Gateway
* Finding DNS Servers
* Checking DHCP configuration
* Troubleshooting network configuration

### Important information to look for

```text
IPv4 Address
Physical Address
Default Gateway
DNS Servers
DHCP Enabled
```

---

## 3. `ping`

### Purpose

Tests whether a destination is reachable over a network.

### Command

```powershell
ping <IP-address>
```

or

```powershell
ping <domain-name>
```

### Examples

```powershell
ping 192.168.1.1
```

```powershell
ping 8.8.8.8
```

```powershell
ping google.com
```

### Useful for

* Testing connectivity to the local router
* Testing connectivity to an Internet IP address
* Checking whether a domain name can be resolved and reached

### Example troubleshooting process

```text
ping 192.168.1.1
        ↓
Tests local network connectivity

ping 8.8.8.8
        ↓
Tests connectivity to an external IP

ping google.com
        ↓
Tests domain name resolution + connectivity
```

### Important note

A failed `ping` does not always mean the destination is unavailable. Some devices or servers may block ICMP/ping traffic.

---

## 4. `arp -a`

### Purpose

Displays the computer's current ARP cache.

### Command

```powershell
arp -a
```

### Useful for

* Viewing IP-to-MAC address mappings
* Checking devices known to the computer on the local network
* Understanding ARP behavior
* Troubleshooting local network communication

### Example

```text
Internet Address      Physical Address
192.168.1.1           AA-BB-CC-DD-EE-FF
```

This means:

```text
192.168.1.1
      ↓
AA-BB-CC-DD-EE-FF
```

The computer knows that the device with IPv4 address `192.168.1.1` has the corresponding MAC address.

If `192.168.1.1` is the router, this represents the router's IP-to-MAC mapping.

---

## 5. `arp -d *`

### Purpose

Clears ARP cache entries.

### Command

```powershell
arp -d *
```

### Useful for

* Testing ARP behavior
* Troubleshooting ARP-related problems
* Observing how ARP entries are learned again

### Practical learning process

```text
ARP Cache
    ↓
Clear ARP Cache
    ↓
Ping Router
    ↓
ARP Resolution Happens
    ↓
Router's MAC Address is Learned
    ↓
ARP Cache is Updated
```

### Important note

This command may require running PowerShell or Command Prompt as Administrator.

---

## 6. `tracert`

### Purpose

Shows the path (hops) that packets take from your computer toward a destination.

### Command

```powershell
tracert <domain-name>
```

### Example

```powershell
tracert google.com
```

### Useful for

* Understanding network paths
* Seeing intermediate routers (hops)
* Troubleshooting routing problems
* Observing latency at different hops

### Example concept

```text
Your Computer
      ↓
Home Router
      ↓
ISP Network
      ↓
More Routers
      ↓
Google
```

Each step in the path is called a **hop**.

### Important note

A hop may show `*` or fail to respond without meaning that the entire connection is broken. Some routers or network devices do not respond to traceroute probes.

---

## 7. `nslookup`

### Purpose

Queries DNS to find information about a domain name.

### Command

```powershell
nslookup <domain-name>
```

### Example

```powershell
nslookup google.com
```

### Useful for

* Testing DNS resolution
* Finding the IP address associated with a domain
* Troubleshooting DNS problems
* Identifying which DNS server is responding to the query

### Basic concept

```text
Domain Name
google.com
      ↓
DNS Query
      ↓
DNS Server
      ↓
IP Address
```

For example:

```text
google.com
      ↓
142.250.xxx.xxx
```

The exact IP address returned may change depending on location and Google's infrastructure.

---

# Quick Networking Troubleshooting Guide

## Problem: My Internet is not working

### Step 1 — Check network configuration

```powershell
ipconfig /all
```

Check:

* IPv4 Address
* Default Gateway
* DNS Servers

---

### Step 2 — Test the local router

```powershell
ping <your-default-gateway>
```

Example:

```powershell
ping 192.168.1.1
```

If this fails, investigate the local network connection.

---

### Step 3 — Test Internet connectivity using an IP

```powershell
ping 8.8.8.8
```

If this fails, investigate Internet connectivity, routing, ISP, or firewall-related issues.

---

### Step 4 — Test DNS resolution

```powershell
nslookup google.com
```

If this fails while Internet connectivity works, investigate DNS configuration or DNS availability.

---

### Step 5 — Test a domain

```powershell
ping google.com
```

Remember that a failed ping does not always indicate that the website itself is down because ICMP traffic may be blocked.

---

### Step 6 — Investigate the network path

```powershell
tracert google.com
```

This can help identify where connectivity or routing problems may occur.

---

# Command Cheat Sheet

| Command         | Main Purpose                        |
| --------------- | ----------------------------------- |
| `ipconfig`      | View basic IP configuration         |
| `ipconfig /all` | View detailed network configuration |
| `ping`          | Test network reachability           |
| `arp -a`        | View ARP cache                      |
| `arp -d *`      | Clear ARP cache                     |
| `tracert`       | Trace the path to a destination     |
| `nslookup`      | Test/query DNS resolution           |

---

# Key Concepts Learned

### DNS

Converts domain names into IP addresses.

```text
google.com → IP Address
```

### IP Address

Provides logical addressing for network communication.

### MAC Address

Used for communication on the local network.

### ARP

Resolves an IPv4 address to a MAC address on the local network.

```text
IPv4 Address → MAC Address
```

### Default Gateway

Usually the router that forwards traffic from the local network toward other networks.

### NAT

Translates private IP addresses to public IP addresses, allowing multiple devices on a private network to share a public IP address.

### ISP

Internet Service Provider that provides connectivity to the Internet.

### Traceroute / Tracert

Shows the path and intermediate hops toward a destination.

---

# My Learning Principle

I do not need to memorize every networking command immediately.

The most important thing is to understand:

1. What the command does
2. When to use it
3. What information it provides
4. How to interpret the result

With repeated practical use, the commands will become easier to remember naturally.
