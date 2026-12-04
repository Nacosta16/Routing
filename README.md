# Cisco Routing Lab: Static Routing vs. Dynamic Routing

## Overview

This project demonstrates the configuration and verification of static and dynamic routing in Cisco Packet Tracer.

The lab consists of two separate network topologies, each containing three routers, three switches, and three end devices.

The objective is to understand how routers forward traffic between remote networks using manually configured routes and dynamically learned routes through OSPF.

## Objectives

- Configure router interfaces and IPv4 addressing.
- Establish connectivity between routers.
- Configure static routes to reach remote networks.
- Implement OSPF for dynamic route advertisement.
- Verify routing tables and connectivity.
- Compare static and dynamic routing behavior.

---
 Video Demonstration - [static](Insert video demonstration link here)
 Video Demonstration - [OSPF](Insert video demonstration link here)

## Network Topology

<img width="805" height="453" alt="Routing Topology" src="https://github.com/user-attachments/assets/164f00a0-2eaa-4d16-8858-42074ab3b24c" />

### Static Routing

Three routers connected in a linear topology:

Router1 — Router2 — Router3

Each router connects to its own LAN through a switch.

### Dynamic Routing

Three routers connected in a linear topology:

Router0 — Router4 — Router5

Each router connects to its own LAN through a switch.

---

# 1. Static Routing Lab

## IP Addressing

### LAN Addressing

| Device | Network | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC0 | 192.168.1.0/24 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | 192.168.2.0/24 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC2 | 192.168.3.0/24 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |

### Router Interface Addressing

### Router Interface Addressing

| Router | Interface | IP Address | Connected Network |
|---|---|---|---|
| Router1 | G0/0 | 192.168.1.1/24 | LAN 1 |
| Router1 | G0/1 | 10.0.12.1/30 | Router1–Router2 |
| Router2 | G0/0 | 192.168.2.1/24 | LAN 2 |
| Router2 | G0/1 | 10.0.12.2/30 | Router1–Router2 |
| Router2 | G0/2 | 10.0.23.1/30 | Router2–Router3 |
| Router3 | G0/0 | 192.168.3.1/24 | LAN 3 |
| Router3 | G0/1 | 10.0.23.2/30 | Router2–Router3 |

### Point-to-Point Networks

| Link | Network | Router A | Router B |
|---|---|---|---|
| Router1–Router2 | 10.0.12.0/30 | 10.0.12.1 | 10.0.12.2 |
| Router2–Router3 | 10.0.23.0/30 | 10.0.23.1 | 10.0.23.2 |

## Commands Used

| Command | Purpose |
|---|---|
| `interface` | Enter interface configuration mode |
| `ip address` | Assign interface IP addresses and subnet masks |
| `no shutdown` | Enable router interfaces |
| `ip route` | Manually configure routes to remote networks |
| `show ip route` | Inspect the routing table |
| `ping` | Test connectivity between devices |
| `traceroute` | Identify the Layer 3 path to a destination |

## Verification

- Confirm router interfaces are operational.
- Verify manually configured routes appear in the routing table.
- Confirm static routes are marked with `S`.
- Test connectivity between remote LANs.
- Verify successful end-to-end communication between PCs.

---

# 2. Dynamic Routing Lab – OSPF

## IP Addressing

### LAN Addressing

| Device | Network | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC3 | 192.168.4.0/24 | 192.168.4.10 | 255.255.255.0 | 192.168.4.1 |
| PC4 | 192.168.5.0/24 | 192.168.5.10 | 255.255.255.0 | 192.168.5.1 |
| PC5 | 192.168.6.0/24 | 192.168.6.10 | 255.255.255.0 | 192.168.6.1 |

### Router Interface Addressing

| Router | Interface | IP Address | Connected Network |
|---|---|---|---|
| Router0 | G0/0 | 192.168.4.1/24 | LAN 4 |
| Router0 | G0/1 | 10.0.45.1/30 | Router0–Router4 |
| Router4 | G0/0 | 192.168.5.1/24 | LAN 5 |
| Router4 | G0/1 | 10.0.45.2/30 | Router0–Router4 |
| Router4 | G0/2 | 10.0.56.1/30 | Router4–Router5 |
| Router5 | G0/0 | 192.168.6.1/24 | LAN 6 |
| Router5 | G0/1 | 10.0.56.2/30 | Router4–Router5 |

### Point-to-Point Networks

| Link | Network | Router A | Router B |
|---|---|---|---|
| Router0–Router4 | 10.0.45.0/30 | 10.0.45.1 | 10.0.45.2 |
| Router4–Router5 | 10.0.56.0/30 | 10.0.56.1 | 10.0.56.2 |

## Commands Used

| Command | Purpose |
|---|---|
| `interface` | Enter interface configuration mode |
| `ip address` | Assign interface IP addresses and subnet masks |
| `no shutdown` | Enable router interfaces |
| `router ospf` | Enable and enter OSPF configuration |
| `network` | Advertise connected networks and associate them with an OSPF area |
| `show ip ospf neighbor` | Verify OSPF neighbor relationships |
| `show ip route ospf` | Display OSPF-learned routes |
| `show ip protocols` | Review active routing protocols and configuration |
| `show ip route` | Inspect dynamically learned routes |
| `ping` | Test connectivity between devices |
| `traceroute` | Identify the Layer 3 path to a destination |

## Verification

- Confirm router interfaces are operational.
- Verify OSPF neighbor relationships reach FULL state.
- Confirm remote LANs are dynamically learned.
- Verify OSPF routes appear with the route code `O`.
- Test connectivity between remote LANs.
- Confirm end-to-end communication between PCs.

---

# 3. Connectivity Testing

## Static Routing

| Source | Destination | Expected Result |
|---|---|---|
| PC0 | 192.168.2.10 | Successful |
| PC0 | 192.168.3.10 | Successful |
| PC2 | 192.168.1.10 | Successful |

## Dynamic Routing

| Source | Destination | Expected Result |
|---|---|---|
| PC3 | 192.168.5.10 | Successful |
| PC3 | 192.168.6.10 | Successful |
| PC5 | 192.168.4.10 | Successful |

---

# 4. Static vs. Dynamic Routing

| Feature | Static Routing | Dynamic Routing |
|---|---|---|
| Route configuration | Manually configured | Automatically learned |
| Route updates | Administrator updates routes | OSPF updates routing information |
| Administrative overhead | Increases as network grows | Reduced manual route maintenance |
| Protocol overhead | No routing protocol exchanges | Routing protocol messages and processing |
| Route code | S | O |
| Best suited for | Small or predictable networks | Networks requiring automatic route learning and adaptation |

---

# 5. Troubleshooting

Common issues encountered during configuration:

- Incorrect IP address or subnet mask.
- Router interfaces administratively down.
- Incorrect next-hop address in static routes.
- Missing static routes or return routes.
- OSPF network statements with incorrect wildcard masks.
- OSPF neighbors failing to establish.
- Serial interfaces lacking clocking on the DCE side.
- Incorrect PC default gateway.
- Interface mismatch between configured and connected ports.

### Troubleshooting Commands

```cisco
show ip interface brief
show ip route
show running-config
show ip ospf neighbor
show ip protocols
ping
traceroute
```

# Skills Demonstrated

- IPv4 addressing and subnetting.
- Point-to-point network design.
- Cisco IOS interface configuration.
- Static route implementation.
- OSPF single-area configuration.
- Routing table interpretation.
- Dynamic route learning.
- Network troubleshooting.
- End-to-end connectivity verification.

