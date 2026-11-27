# Enterprise Network Architecture with Redundant Routing Using Single-Area OSPF

A complex enterprise network designed and simulated using **Cisco Packet Tracer**. The topology connects multiple branch offices, a redundant core network, a remote office, a data center, and a DMZ network through interconnected routers.

This project demonstrates the implementation of **OSPFv2 (Open Shortest Path First Version 2)** using a single-area architecture (**Area 0**) to enable dynamic route exchange, path selection, redundant connectivity, and network convergence.

---

## Topology

| **Item** | **Details** |
|---|---|
| Tool | Cisco Packet Tracer |
| Routers | 14 |
| Switches | 7 |
| End Devices | 18 PCs + 6 Servers |
| LAN Segments | 8 |
| Router-to-Router Links | 16 |
| Routing Protocol | OSPFv2 |
| OSPF Area | Single Area 0 |
| Addressing | IPv4 Subnetting |
| LAN Subnets | /24 |
| Point-to-Point Links | /30 |
| Topology File | `lab.pkt` |
| Configuration | `configuration.txt` |
| Screenshot | `topology.png` |

### Network Topology Diagram

![Enterprise Network Architecture with Redundant Routing Using Single-Area OSPF](topology.png)

---

## Topology Summary

- **Sales Branch:** Connected to a dedicated router with three PCs.
- **HR Branch:** Connected to a dedicated router with three PCs.
- **Finance Branch:** Connected to a dedicated router with three PCs.
- **IT Branch:** Connected to a dedicated router with three PCs.
- **Remote Office:** Connected through a separate router with three PCs.
- **Branch Office:** Connected through a separate router with three PCs.
- **Data Center:** Connected to a dedicated router with three servers.
- **DMZ Network:** Connected to a dedicated router with three servers.
- **Core Network:** Six interconnected routers provide multiple redundant paths between different network segments.

---

## IP Addressing Plan

The network uses IPv4 subnetting with /24 networks for LAN segments and /30 networks for point-to-point router links.

### LAN Networks

| **Network** | **Gateway IP** | **End Device IP Range** | **Subnet Mask** |
|---|---|---|---|
| Sales Branch | 192.168.10.1 | 192.168.10.10 – 192.168.10.12 | 255.255.255.0 |
| HR Branch | 192.168.20.1 | 192.168.20.10 – 192.168.20.12 | 255.255.255.0 |
| Finance Branch | 192.168.30.1 | 192.168.30.10 – 192.168.30.12 | 255.255.255.0 |
| IT Branch | 192.168.40.1 | 192.168.40.10 – 192.168.40.12 | 255.255.255.0 |
| Remote Office | 192.168.50.1 | 192.168.50.10 – 192.168.50.12 | 255.255.255.0 |
| Branch Office | 192.168.60.1 | 192.168.60.10 – 192.168.60.12 | 255.255.255.0 |
| Data Center | 192.168.70.1 | 192.168.70.10 – 192.168.70.12 | 255.255.255.0 |
| DMZ Network | 192.168.80.1 | 192.168.80.10 – 192.168.80.12 | 255.255.255.0 |

### Core Network WAN Links

| **Connection** | **Network** | **IP Address 1** | **IP Address 2** |
|---|---|---|---|
| Router1 – Router0 | 10.0.12.0/30 | 10.0.12.1 | 10.0.12.2 |
| Router0 – Router2 | 20.0.12.0/30 | 20.0.12.1 | 20.0.12.2 |
| Router1 – Router2 | 30.0.12.0/30 | 30.0.12.1 | 30.0.12.2 |
| Router1 – Router3 | 40.0.12.0/30 | 40.0.12.1 | 40.0.12.2 |
| Router3 – Router4 | 50.0.12.0/30 | 50.0.12.1 | 50.0.12.2 |
| Router3 – Router5 | 60.0.12.0/30 | 60.0.12.1 | 60.0.12.2 |
| Router5 – Router4 | 70.0.12.0/30 | 70.0.12.1 | 70.0.12.2 |
| Router2 – Router4 | 80.0.12.0/30 | 80.0.12.1 | 80.0.12.2 |

### Core-to-Branch and Server Links

| **Connection** | **Network** | **IP Address 1** | **IP Address 2** |
|---|---|---|---|
| Core – Sales | 192.168.11.0/30 | 192.168.11.1 | 192.168.11.2 |
| Core – HR | 192.168.12.0/30 | 192.168.12.1 | 192.168.12.2 |
| Core – Finance | 192.168.13.0/30 | 192.168.13.1 | 192.168.13.2 |
| Core – IT | 192.168.14.0/30 | 192.168.14.1 | 192.168.14.2 |
| Core – Remote Office | 192.168.15.0/30 | 192.168.15.1 | 192.168.15.2 |
| Core – Branch Office | 192.168.16.0/30 | 192.168.16.1 | 192.168.16.2 |
| Core – Data Center | 192.168.17.0/30 | 192.168.17.1 | 192.168.17.2 |
| Core – DMZ | 192.168.18.0/30 | 192.168.18.1 | 192.168.18.2 |

*Note: Point-to-point link addressing and interface assignments should match the final Packet Tracer configuration.*

---

## Network Devices

| **Device** | **Role** |
|---|---|
| Core Routers | Interconnecting networks and providing redundant routing paths |
| Branch Routers | Routing traffic between branch LANs and the core network |
| Remote Office Router | Connecting the remote office LAN to the enterprise network |
| Data Center Router | Connecting the server network |
| DMZ Router | Connecting the DMZ server network |
| Switches | LAN connectivity for PCs and servers |
| PCs | End-user devices across multiple branches |
| Servers | Services hosted in the Data Center and DMZ |

---

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- OSPFv2 Dynamic Routing
- Single-Area OSPF (Area 0)
- IPv4 Addressing and Subnetting
- /24 LAN Subnetting
- /30 Point-to-Point Subnetting
- Redundant Routing
- Network Convergence
- LAN and WAN Connectivity
- Network Troubleshooting

---

## Configuration and Verification

- Configuring IPv4 addresses on router interfaces.
- Enabling interfaces using `no shutdown`.
- Implementing OSPF using `router ospf 1`.
- Assigning all participating OSPF interfaces to Area 0.
- Advertising connected LAN and router-to-router networks.
- Verifying OSPF neighbors using `show ip ospf neighbor`.
- Verifying routing tables using `show ip route`.
- Checking OSPF-learned routes using `show ip route ospf`.
- Checking protocol configuration using `show ip protocols`.
- Checking interface status using `show ip interface brief`.
- Testing end-to-end connectivity using `ping`.

---

## Connectivity Testing

Connectivity was tested between end devices located in different LAN networks.

**Example:**

```bash
ping 192.168.20.10
```

Connectivity testing includes communication between:

- Sales and HR.
- Sales and Finance.
- Branch networks and IT.
- Branch networks and Remote Office.
- Branch networks and Data Center servers.
- Branch networks and DMZ servers.

### Redundancy and Failover Testing

- Disconnect a core router link temporarily.
- Observe how OSPF recalculates routes.
- Verify the alternate path in the routing table.
- Test end-to-end connectivity during the failure.
- Restore the link and observe OSPF convergence.

---

## Project Structure

```text
Enterprise-Network-Architecture-Single-Area-OSPF/
│
├── README.md
├── topology.png
├── configuration.txt
└── lab.pkt
```

---

## How to Use

1. Download the `lab.pkt` file.
2. Open the project using Cisco Packet Tracer.
3. Review the topology and IP addressing plan.
4. Refer to `configuration.txt` for router configurations.
5. Verify OSPF neighbor relationships on all routers.
6. Check routing tables to confirm routes are learned dynamically.
7. Test connectivity between branches, remote office and servers.
8. Perform link-failure testing on redundant core links.

---

## Learning Outcomes

- Designing a complex enterprise network topology.
- Configuring OSPFv2 in a single area.
- Understanding OSPF neighbor relationships.
- Learning dynamic route advertisement and route selection.
- Implementing IPv4 subnetting for LAN and point-to-point networks.
- Understanding redundant paths in enterprise networks.
- Observing routing convergence after link failures.
- Verifying and troubleshooting end-to-end connectivity.
- Building and documenting a network infrastructure using Cisco Packet Tracer.

---

**Project:** Enterprise Network Architecture with Redundant Routing Using Single-Area OSPF

**Routing Protocol:** OSPFv2

**OSPF Area:** Area 0

**Tool:** Cisco Packet Tracer

**Project Status:** Completed / Lab Simulation

