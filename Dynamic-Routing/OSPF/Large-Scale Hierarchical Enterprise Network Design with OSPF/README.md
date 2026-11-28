# Large-Scale Hierarchical Enterprise Network Design with OSPF

A large-scale hierarchical enterprise network designed and simulated using **Cisco Packet Tracer**. The topology interconnects multiple departmental and branch LANs, a redundant core network, headquarters, branch support, and a data center.

This project demonstrates **OSPFv2 (Open Shortest Path First)** in a single-area routing environment, with multiple interconnected core routers and alternate paths intended to provide routing resilience and dynamic route exchange across the enterprise.

---

## Topology

| **Item** | **Details** |
|---|---|
| Tool | Cisco Packet Tracer |
| Routers | 15 |
| Switches | 8 |
| End Devices | 21 PCs + 3 Servers |
| LAN Segments | 8 |
| Router-to-Router Links | 20 (12 core links + 8 LAN-edge links) |
| Routing Protocol | OSPFv2 |
| OSPF Area | Single Area 0 (lab design) |
| Addressing | IPv4 / VLSM |
| Topology File | `lab.pkt` |
| Configuration | `configuration.txt` |
| Screenshot | `topology.png` |

### Network Topology Diagram

![Large-Scale Hierarchical Enterprise Network Design with OSPF](topology.png)

---

## Topology Summary

- **Branch A – Sales:** Three PCs connected through an access switch and branch router.
- **Branch B – HR:** Three PCs connected through an access switch and branch router.
- **Branch C – Finance:** Three PCs connected through an access switch and branch router.
- **Branch D – IT:** Three PCs connected through an access switch and branch router.
- **Branch E – R&D:** Three PCs connected through an access switch and branch router.
- **Branch F – Support:** Three PCs connected through an access switch and branch router.
- **Headquarters (HQ):** Three PCs connected through an access switch and branch router.
- **Data Center:** Three servers connected through an access switch and router.
- **Core Network:** Seven core routers interconnected using multiple /30 point-to-point links, providing alternate paths between LANs and network segments.

---

## IP Addressing Plan

The topology uses variable-length subnet masks (VLSM), with different subnet sizes assigned to LANs and router links. The addressing shown in the diagram is summarized below; confirm the router interface addresses against the actual Packet Tracer configuration.

### LAN Networks

| **Network / Department** | **Network Address** | **Prefix** |
|---|---|---|
| Branch A – Sales | `192.168.10.0` | `/26` |
| Branch B – HR | `194.168.10.0` | `/27` |
| Branch C – Finance | `174.16.5.0` | `/27` |
| Branch D – IT | `172.16.5.0` | `/26` |
| Branch E – R&D | `175.16.5.0` | `/27` |
| Branch F – Support | `176.16.5.0` | `/27` |
| Headquarters (HQ) | `178.16.5.0` | `/24` |
| Data Center | `171.16.5.0` | `/24` |

### Core Network Point-to-Point Links

| **Connection / Label** | **Network** |
|---|---|
| Core link | `120.0.0.0/30` |
| Core link | `130.0.0.0/30` |
| Core link | `70.0.0.0/30` |
| Core link | `50.0.0.0/30` |
| Core link | `60.0.0.0/30` |
| Core link | `90.0.0.0/30` |
| Core link | `100.0.0.0/30` |
| Core link | `110.0.0.0/30` |
| Core link | `80.0.0.0/30` |
| Core link | `20.0.0.0/30` |
| Core link | `30.0.0.0/30` |
| Core link | `40.0.0.0/30` |

### Branch / Edge Router Links

| **Connection / Label** | **Network** |
|---|---|
| Core – Branch A edge | `10.0.0.0/30` |
| Core – Branch B edge | `172.16.6.0/30` |
| Core – Branch C edge | `192.168.12.0/30` |
| Core – Branch D edge | `173.16.5.0/30` |
| Core – Branch E edge | `193.168.10.0/30` |
| Core – Branch F edge | `170.16.4.0/30` |
| Core – HQ edge | `195.168.10.0/30` |
| Core – Data Center edge | `169.16.2.0/30` |

> **Addressing note:** Network labels in this README are transcribed from the topology diagram. Validate the complete addressing and interface assignment plan before using the configuration, particularly the edge-link labels and the endpoint addresses.

---

## Network Devices

| **Device / Group** | **Role** |
|---|---|
| Core routers | Interconnect the enterprise backbone and provide alternate routing paths |
| Branch routers | Connect departmental LANs to the core network |
| HQ router | Connect the headquarters LAN |
| Data Center router | Connect server resources |
| Access switches | Provide LAN connectivity for end devices |
| PCs | Departmental and office end-user devices |
| Servers | Data Center services |

---

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- OSPFv2 Dynamic Routing
- Single-Area OSPF (Area 0)
- IPv4 Addressing
- Variable-Length Subnet Masking (VLSM)
- `/24`, `/26`, `/27`, and `/30` subnetting
- Redundant core links
- Route advertisement and path selection
- Network convergence and troubleshooting

---

## Configuration and Verification

- Configure IPv4 addresses on router interfaces.
- Enable interfaces using `no shutdown`.
- Configure OSPF using `router ospf <process-id>`.
- Set router IDs where appropriate.
- Advertise connected networks into Area 0.
- Verify OSPF neighbor relationships using `show ip ospf neighbor`.
- Review routing tables using `show ip route`.
- Check OSPF-learned routes using `show ip route ospf`.
- Review protocol information using `show ip protocols`.
- Check interface status using `show ip interface brief`.
- Test end-to-end connectivity using `ping` and `traceroute`.

---

## Connectivity and Failover Testing

Connectivity can be tested between PCs in different departments and between PCs and data center servers.

Example:

```bash
ping 171.16.5.10
```

### Redundancy Testing

1. Confirm end-to-end connectivity across the topology.
2. Record the route to a remote LAN using `traceroute`.
3. Shut down one of the redundant core links for testing.
4. Check the OSPF routing table and observe path recalculation.
5. Test connectivity while the link is down.
6. Restore the link and verify network convergence.

---

## Project Structure

```text
Large-Scale-Hierarchical-Enterprise-Network-OSPF/
│
├── README.md
├── topology.png
├── configuration.txt
└── lab.pkt
```

---

## How to Use

1. Download the `lab.pkt` file.
2. Open it using Cisco Packet Tracer.
3. Review the topology and IP addressing plan.
4. Refer to `configuration.txt` for router configurations.
5. Verify OSPF neighbors and learned routes.
6. Test communication between departments and the data center.
7. Perform failover tests using redundant core links.

---

## Learning Outcomes

- Designing a hierarchical enterprise network topology.
- Configuring OSPFv2 across multiple routers.
- Understanding OSPF neighbor formation and route advertisement.
- Practising IPv4 subnetting and VLSM.
- Understanding redundant routing paths and route selection.
- Observing OSPF convergence after link failures.
- Verifying and troubleshooting end-to-end connectivity.
- Documenting a network lab for a portfolio.

---

**Project:** Large-Scale Hierarchical Enterprise Network Design with OSPF  
**Routing Protocol:** OSPFv2  
**OSPF Area:** Area 0  
**Tool:** Cisco Packet Tracer  
**Project Status:** Lab Simulation

