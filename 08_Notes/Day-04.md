# Day 04 – IP Addresses and NAT

## Objective

Today I learned about IP addresses, the difference between private and public IP addresses, and how NAT (Network Address Translation) allows multiple devices to share a single public IP address.

---

# What is an IP Address?

An IP (Internet Protocol) address is a unique numerical address assigned to a device on a network so that it can send and receive data.

It works like the postal address of a house. Without an IP address, devices would not know where to send or receive data.

Example:

192.168.1.10

142.250.202.238

---

# Source and Destination IP

Every data packet contains two important addresses:

- Source IP (Sender)
- Destination IP (Receiver)

Routers use these addresses to forward packets to the correct destination.

---

# Private IP Address

Private IP addresses are used inside local networks such as homes, schools, and offices.

Common private IP ranges are:

- 10.0.0.0 – 10.255.255.255
- 172.16.0.0 – 172.31.255.255
- 192.168.0.0 – 192.168.255.255

These addresses cannot be accessed directly from the Internet.

---

# Public IP Address

A public IP address is assigned by an Internet Service Provider (ISP).

It is used for communication over the Internet.

Every home router usually has one public IP address.

Example:

110.93.196.122

---

# NAT (Network Address Translation)

NAT is a technology used by routers to translate private IP addresses into a public IP address.

This allows multiple devices inside a home network to share a single public IP address.

Example:

Laptop → 192.168.1.10

Phone → 192.168.1.15

TV → 192.168.1.20

↓

Router (Public IP: 110.93.196.122)

↓

Internet

The router keeps track of outgoing connections and sends replies back to the correct internal device.

---

# Why NAT is Important

- Saves public IP addresses.
- Allows many devices to use one public IP.
- Makes home networking simple.
- Helps extend the life of IPv4.

---

# Key Takeaways

- Every device needs an IP address.
- Private IP addresses are used inside local networks.
- Public IP addresses are visible on the Internet.
- Routers use NAT to translate private IP addresses into one public IP.
- Google sees the router's public IP, not the private IP of devices inside the home network.