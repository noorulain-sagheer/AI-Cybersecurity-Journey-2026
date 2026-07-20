# Day 03 – Networking Fundamentals

## Objective

Today I learned how data travels from my laptop to a website on the Internet. I also learned the role of DNS, Router, ISP, packets, hops, and the `tracert` command.

---

# What Happens When We Type www.google.com?

The journey of a request is:

Keyboard
↓
Browser (Chrome/Edge/Firefox)
↓
Browser Cache
↓
Windows Cache
↓
DNS (Domain Name System)
↓
Home Router
↓
ISP (Internet Service Provider)
↓
Internet (Network of Networks)
↓
Google Network
↓
Google Server
↓
Response Returns to Browser

---

# Browser Cache

The browser stores recently visited website IP addresses.

Purpose:
- Makes websites open faster.
- Reduces unnecessary DNS requests.

---

# Windows Cache

If the browser does not know the IP address, Windows checks its own DNS cache before contacting a DNS server.

---

# DNS (Domain Name System)

DNS translates human-readable domain names into IP addresses.

Example:

www.google.com

↓

142.250.202.238

Humans remember names, while computers communicate using IP addresses.

Without DNS, users would need to remember the IP address of every website.

---

# Router

A router connects my local network to other networks.

Responsibilities:
- Receives data packets.
- Reads the destination IP address.
- Uses a routing table to decide where to send the packet.
- Forwards packets toward the next network.

The router acts like a traffic manager for network communication.

---

# ISP (Internet Service Provider)

An ISP provides Internet connectivity.

Examples:
- PTCL
- Nayatel
- StormFiber
- Jazz
- Zong

Without an ISP, devices can communicate only inside the local network and cannot access the Internet.

---

# Internet

The Internet is not one giant computer.

It is a network of networks connected together across the world.

Packets travel through multiple routers before reaching their destination.

---

# Packet

A packet is a small unit of data sent across a network.

Each packet contains:
- Source IP
- Destination IP
- Actual data

---

# Hop

Each router that forwards a packet is called a hop.

Example:

Laptop
↓
Router (Hop 1)
↓
ISP Router (Hop 2)
↓
Another Router (Hop 3)
↓
Google Server

---

# Traceroute (tracert)

Command:

tracert google.com

Purpose:
Shows every router (hop) that a packet passes through before reaching its destination.

It is commonly used for:
- Network troubleshooting
- Finding delays
- Identifying routing problems

---

# My Practical Activity

Command executed:

tracert google.com

Observations:
- Total hops: 12
- First hop was my home router (192.168.1.1).
- Then the packet traveled through multiple ISP routers.
- Finally, it reached Google's network and server.
- Response time generally increased as the packet traveled farther.
- One hop showed '*' because some routers do not respond to traceroute requests, which is normal.

---

# Important Concepts Learned

- Browser cache stores recently visited IP addresses.
- DNS converts domain names into IP addresses.
- Routers use routing tables to forward packets.
- ISPs connect local networks to the Internet.
- The Internet is a network of networks.
- Data travels through multiple hops.
- If one path fails, another route can often be used.
- Redundancy keeps the Internet reliable.

---

# Key Takeaways

- Humans use domain names, while computers use IP addresses.
- Every website request travels through multiple routers before reaching the destination.
- Traceroute allows us to observe the packet's journey.
- Networking forms the foundation of cybersecurity, cloud computing, AI systems, and modern software engineering.`