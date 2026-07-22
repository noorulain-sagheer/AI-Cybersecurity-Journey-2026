# Day 05 — ARP, Network Troubleshooting, Network Discovery & Reconnaissance

## Learning Focus

Today I learned about:

* MAC addresses
* ARP (Address Resolution Protocol)
* ARP cache
* ARP spoofing and MITM concept
* Network troubleshooting
* Network discovery
* Reconnaissance
* Passive vs Active reconnaissance
* Attack surface

I also practiced several networking commands on my own computer.

---

# 1. MAC Address

A MAC (Media Access Control) address is a unique hardware/network interface address used for communication within a local network.

While an IP address is used for logical addressing and routing, a MAC address is used for local network communication.

### Example

```text
IP Address:
192.168.1.10

MAC Address:
XX-XX-XX-XX-XX-XX
```

IP addresses help identify devices logically, while MAC addresses are used for communication at the local network level.

---

# 2. ARP — Address Resolution Protocol

ARP stands for **Address Resolution Protocol**.

Its main purpose is to resolve an IPv4 address into the corresponding MAC address on a local network.

For example, if my laptop wants to communicate with the router:

```text
Router IP:
192.168.1.1
```

My laptop needs to know the router's MAC address.

ARP helps find the mapping:

```text
192.168.1.1
      ↓
Router's MAC Address
```

Therefore:

```text
ARP:
IPv4 Address → MAC Address
```

ARP works within the local network.

---

# 3. ARP Cache

The ARP cache stores recently learned IP-to-MAC address mappings.

For example:

```text
192.168.1.1 → AA-BB-CC-DD-EE-FF
```

This means that the device with IP address `192.168.1.1` has the corresponding MAC address.

The computer does not need to perform a new ARP request every time it communicates with the same local device. It can use the information already stored in the ARP cache.

ARP cache entries are temporary and can expire or be updated.

---

# 4. ARP Practical Work

I used the following command to view my ARP cache:

```powershell
arp -a
```

I observed 8 entries in my ARP table.

I recognized:

* My laptop's IP address
* My router's IP address
* My router's MAC address

I also verified that my router/default gateway appeared in the ARP table.

I used:

```powershell
ipconfig
```

to identify my IPv4 address and default gateway.

I compared the information from `ipconfig` with `arp -a` and confirmed that my default gateway's IP address appeared in the ARP table with its corresponding MAC address.

This helped me understand how my laptop knows the MAC address needed to communicate with the router on the local network.

---

# 5. Clearing and Relearning ARP Information

I also practiced clearing the ARP cache using:

```powershell
arp -d *
```

After clearing the cache, I communicated with the router again and observed how the ARP information could be learned again.

The general process is:

```text
ARP Cache Cleared
       ↓
Laptop needs Router's MAC
       ↓
ARP Request
       ↓
Router responds
       ↓
MAC address is learned
       ↓
Information stored in ARP Cache
```

This practical exercise helped me understand ARP resolution more clearly.

---

# 6. ARP Spoofing and Man-in-the-Middle Concept

ARP can also be abused by attackers.

In an ARP spoofing attack, an attacker may try to send false ARP information to a device.

For example, the victim's computer may be tricked into believing:

```text
Router IP
192.168.1.1
      ↓
Attacker's MAC Address
```

instead of the legitimate mapping:

```text
Router IP
192.168.1.1
      ↓
Real Router's MAC Address
```

This can allow the attacker to position themselves between the victim and the router.

This situation is related to a **Man-in-the-Middle (MITM)** attack.

However, HTTPS encryption can protect the contents of web traffic from being easily read by an attacker. Therefore, an attacker cannot automatically read all traffic simply because ARP spoofing occurs.

---

# 7. Networking Commands Learned

## `ipconfig`

Displays basic network configuration information.

```powershell
ipconfig
```

Useful for checking:

* IPv4 address
* Default gateway
* Basic network configuration

---

## `ipconfig /all`

Displays detailed network configuration.

```powershell
ipconfig /all
```

Useful for finding:

* IPv4 address
* MAC address / Physical Address
* Default Gateway
* DNS Servers
* DHCP information

---

## `ping`

Tests network reachability.

```powershell
ping <IP-address>
```

Examples:

```powershell
ping 192.168.1.1
```

```powershell
ping 8.8.8.8
```

```powershell
ping google.com
```

I learned that `ping` can be used to test:

```text
Laptop → Router
```

```text
Laptop → Internet IP
```

and

```text
Laptop → Domain Name
```

A failed ping does not always mean the destination is unavailable because some systems may block ICMP traffic.

---

## `arp -a`

Displays the ARP cache.

```powershell
arp -a
```

It shows IP-to-MAC address mappings known to the computer.

---

## `arp -d *`

Clears ARP cache entries.

```powershell
arp -d *
```

This command may require administrator privileges.

---

## `tracert`

Shows the route or hops taken toward a destination.

```powershell
tracert google.com
```

I used `tracert` to observe how packets travel through multiple network hops before reaching a destination.

A hop represents an intermediate network device/router along the path.

A hop showing `*` does not necessarily mean the entire connection is broken because some routers may not respond to traceroute probes.

---

## `nslookup`

Used to query DNS and test domain name resolution.

```powershell
nslookup google.com
```

Basic process:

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

This command is useful for troubleshooting DNS-related problems.

---

# 8. Basic Network Troubleshooting

I learned a basic troubleshooting process:

### Step 1 — Check network configuration

```powershell
ipconfig /all
```

Check:

* IPv4 address
* Default gateway
* DNS server

### Step 2 — Test the local router

```powershell
ping <default-gateway>
```

If this works, the laptop can communicate with the local gateway.

### Step 3 — Test Internet connectivity

```powershell
ping 8.8.8.8
```

This tests whether the computer can reach an external IP address.

### Step 4 — Test DNS resolution

```powershell
nslookup google.com
```

This checks whether DNS can resolve the domain.

### Step 5 — Test a domain

```powershell
ping google.com
```

### Step 6 — Investigate the route

```powershell
tracert google.com
```

This can help investigate routing and connectivity issues.

---

# 9. Reconnaissance

Reconnaissance means gathering information about a target.

In cybersecurity, reconnaissance is often an early stage of understanding a target environment.

Information may include:

* Domains
* IP addresses
* Network information
* Technologies
* Publicly available information
* Devices and services

Reconnaissance can be performed for both defensive security and security testing.

It is important to perform active reconnaissance only on systems that I own or have explicit permission to test.

---

# 10. Passive Reconnaissance

Passive reconnaissance means gathering information without directly interacting with the target's systems.

Examples include:

* Searching public websites
* Reading public documentation
* Finding publicly available information
* Reviewing public company information
* Checking publicly available DNS information

Example:

```text
Public Website
      ↓
Public Domain
      ↓
Public Technology Information
      ↓
Information Collected
```

Passive reconnaissance is generally less intrusive because it relies on publicly available information.

---

# 11. Active Reconnaissance

Active reconnaissance involves directly interacting with a target system or network to gather information.

Examples may include:

* Sending network requests
* Checking whether an IP responds
* Discovering active devices
* Identifying open ports
* Identifying available services

Active reconnaissance should only be performed on systems where I have proper authorization.

---

# 12. Network Discovery

Network discovery is the process of identifying devices and systems present on a network.

For example:

```text
Router
   │
   ├── Laptop
   ├── Phone
   ├── Tablet
   └── Server
```

A security professional may want to know:

* What devices exist?
* What IP addresses are assigned?
* Which devices are active?
* Are there unknown or unauthorized devices?

Network discovery is important for both security monitoring and network management.

---

# 13. Attack Surface

An attack surface is the collection of possible points through which an attacker could potentially interact with or attempt to compromise a system.

For example:

```text
Server
│
├── Port 22 → SSH
├── Port 80 → HTTP
├── Port 443 → HTTPS
└── Port 3306 → MySQL
```

An open port does not automatically mean that a system is vulnerable.

It simply means that a service may be available for network communication.

The security of that service depends on factors such as:

* Configuration
* Authentication
* Software version
* Security patches
* Access controls

---

# 14. Reconnaissance and Network Discovery Flow

I learned the following general progression:

```text
Reconnaissance
      ↓
Network Discovery
      ↓
Device Discovery
      ↓
Port Discovery
      ↓
Service Discovery
      ↓
Understand Attack Surface
```

This shows how cybersecurity professionals can gradually build an understanding of a network.

---

# 15. Key Learning

The most important concepts I learned today are:

* MAC addresses are used for local network communication.
* ARP maps IPv4 addresses to MAC addresses on a local network.
* ARP cache stores recently learned IP-to-MAC mappings.
* My laptop uses ARP to learn the MAC address of the router/default gateway.
* ARP spoofing can be abused in Man-in-the-Middle attacks.
* HTTPS encryption helps protect the contents of web traffic.
* `ipconfig` and `ipconfig /all` help inspect network configuration.
* `ping` helps test network reachability.
* `arp -a` displays the ARP cache.
* `tracert` shows network hops toward a destination.
* `nslookup` helps test DNS resolution.
* Network troubleshooting should be performed systematically.
* Reconnaissance means gathering information about a target.
* Passive reconnaissance uses publicly available information.
* Active reconnaissance directly interacts with systems and requires authorization.
* Network discovery helps identify devices and systems on a network.
* An unknown device is a potential security concern that should be investigated, not automatically assumed to be a hacker.
* An open port does not automatically mean a vulnerability.
* Security professionals must understand the attack surface of their networks.

---

# 🎯 Day 05 Summary

Today I moved from basic networking concepts toward cybersecurity-focused networking.

I learned how devices use IP addresses and MAC addresses, how ARP connects the two on a local network, and how ARP information is stored in the ARP cache.

I also performed practical experiments on my own computer using networking commands and observed my router's IP-to-MAC mapping.

Finally, I learned the foundations of reconnaissance, network discovery, and attack surfaces. I now understand that cybersecurity professionals need to know what devices, services, and systems exist in an environment in order to protect them effectively.

## Learning Cycle

```text
Learn
  ↓
Understand
  ↓
Practice
  ↓
Document
  ↓
Commit
  ↓
Push to GitHub
```

Day 05 completed successfully.
