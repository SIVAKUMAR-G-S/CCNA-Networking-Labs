# Enterprise Network Configuration Using OSPF in Cisco Packet Tracer

A multi-network enterprise routing lab designed and simulated using **Cisco Packet Tracer**. The project demonstrates dynamic routing with **OSPFv2 in a single area (Area 0)**, using a core network with redundant router-to-router paths and multiple LANs representing enterprise departments and services.

---

## Topology

| Item | Details |
|---|---|
| Simulation Tool | Cisco Packet Tracer |
| Routing Protocol | OSPFv2 |
| OSPF Area | Area 0 (Single Area) |
| Core Routers | Router0–Router5 |
| LAN Networks | Sales, Finance, IT, Headquarters, Data Center |
| Addressing | IPv4 |
| Configuration File | `configuration.txt` |
| Topology Image | `topology.png` |
| Packet Tracer File | `lab.pkt` |

### Network Topology Diagram

![Enterprise Network Topology](topology.png)

---

## Network Overview

The lab contains a core network with multiple paths between routers to practise dynamic route learning, route selection, and connectivity recovery. LANs are assigned to the core routers as documented in the configuration file.

- **Sales:** LAN for the Sales department.
- **Finance:** LAN for the Finance department.
- **IT:** LAN for the IT department.
- **Headquarters:** LAN for HQ workstations.
- **Data Center:** LAN hosting three servers.
- **Core Network:** Interconnected routers provide multiple paths between network segments.

---

## IP Addressing Plan

### LAN Networks

| Network | Network Address | Gateway | Subnet Mask |
|---|---|---|---|
| Sales | `197.198.199.0/28` | `197.198.199.1` | `255.255.255.240` |
| Finance | `198.199.200.0/28` | `198.199.200.1` | `255.255.255.240` |
| IT | `171.172.0.0/25` | `171.172.0.1` | `255.255.255.128` |
| Headquarters | `172.173.0.0/25` | `172.173.0.1` | `255.255.255.128` |
| Data Center | `110.0.0.0/16` | `110.0.0.1` | `255.255.0.0` |

### Core/WAN Links

| Link | Network | Endpoint 1 | Endpoint 2 |
|---|---|---|---|
| Router0–Router1 | `10.0.0.0/16` | `10.0.0.2` | `10.0.0.1` |
| Router0–Router2 | `20.0.0.0/16` | `20.0.0.1` | `20.0.0.2` |
| Router1–Router2 | `30.0.0.0/16` | `30.0.0.1` | `30.0.0.2` |
| Router1–Router3 | `40.0.0.0/16` | `40.0.0.1` | `40.0.0.2` |
| Router2–Router4 | `50.0.0.0/16` | `50.0.0.1` | `50.0.0.2` |
| Router3–Router4 | `60.0.0.0/16` | `60.0.0.1` | `60.0.0.2` |
| Router1–Router4 | `70.0.0.0/16` | `70.0.0.1` | `70.0.0.2` |
| Router3–Router5 | `80.0.0.0/16` | `80.0.0.1` | `80.0.0.2` |
| Router2–Router3 | `90.0.0.0/16` | `90.0.0.1` | `90.0.0.2` |
| Router4–Router5 | `100.0.0.0/16` | `100.0.0.1` | `100.0.0.2` |

*The WAN subnet masks are kept as shown in the configuration plan (`/16`). For point-to-point links in production designs, smaller subnets such as `/30` or `/31` are commonly used.*

---

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- OSPFv2 (Single Area 0)
- IPv4 addressing and subnetting
- Dynamic routing and route propagation
- Redundant core links
- Connectivity and failover testing

---

## Configuration and Verification

The lab includes:

- Assigning IPv4 addresses to router interfaces.
- Enabling router interfaces with `no shutdown`.
- Configuring OSPF process 1 and advertising connected networks in Area 0.
- Configuring end-device IP addresses and default gateways.
- Verifying OSPF neighbors and learned routes.
- Testing connectivity between LANs.
- Practising route recovery after a core link failure.

### Verification Commands

```cisco
show ip interface brief
show ip ospf neighbor
show ip route
show ip route ospf
show ip protocols
```

### Connectivity Tests

From an end device, use:

```text
ping <destination-IP>
tracert <destination-IP>
```

To practise redundancy, shut down one configured core link, test connectivity and route changes, then restore the interface using `no shutdown`.

---

## Project Files

```text
OSPF-Enterprise-Network-Lab/
├── README.md
├── topology.png
├── configuration.txt
└── lab.pkt
```

---

## How to Use

1. Download and open `lab.pkt` in Cisco Packet Tracer.
2. Review the topology and IP addressing plan.
3. Use `configuration.txt` as a configuration reference.
4. Configure router interfaces and OSPF Area 0.
5. Configure IP addresses and gateways on PCs and servers.
6. Verify OSPF neighbor relationships and routing tables.
7. Test end-to-end connectivity and redundant path recovery.

---

## Learning Outcomes

- Practised OSPFv2 configuration in a single-area network.
- Understood OSPF neighbor formation and route exchange.
- Worked with IPv4 subnetting and default gateways.
- Observed route selection and redundant path behaviour.
- Practised network verification and troubleshooting using Cisco IOS commands.

---

**Project Status:** Lab / Practice Project  
**Routing Protocol:** OSPFv2  
**OSPF Area:** Area 0  
**Tool:** Cisco Packet Tracer

