# Hands-On Practice: Full-Mesh Frame Relay WAN Configuration with RIPv2

## Overview

This lab is designed to practise configuring a **Full-Mesh Frame Relay WAN** in Cisco Packet Tracer. Four branch routers (R0, R1, R2 and R3) connect through a Frame Relay cloud. Six Permanent Virtual Circuits (PVCs) provide connectivity between every router pair, while **RIPv2** dynamically advertises the branch LAN networks.

> **Practice Lab:** This is a hands-on learning exercise to understand Frame Relay PVCs, DLCIs, WAN connectivity and dynamic routing with RIPv2.

## Objectives

- Understand the operation of a Full-Mesh Frame Relay topology.
- Configure Frame Relay encapsulation on router serial interfaces.
- Configure a Frame Relay switch and PVC mappings.
- Associate DLCIs with the correct PVCs.
- Configure IP addressing for WAN and LAN interfaces.
- Enable RIPv2 and disable automatic summarisation.
- Verify end-to-end connectivity between branch LANs.

## Topology

The following image shows the Full-Mesh Frame Relay WAN topology created for this practice.

![Full-Mesh Frame Relay WAN Topology](images/frame-relay-full-mesh-topology.jpeg)

### Topology Components

- 4 branch routers: R0, R1, R2 and R3
- 1 Frame Relay cloud / Frame Relay switch
- 4 LAN segments
- 8 PCs (2 PCs per LAN)
- 6 PVCs connecting every pair of routers

### Full-Mesh PVC Connections

| PVC | Router A | Router A DLCI | Router B | Router B DLCI |
|---|---|---:|---|---:|
| 1 | R0 | 51 | R1 | 51 |
| 2 | R0 | 52 | R2 | 51 |
| 3 | R0 | 53 | R3 | 51 |
| 4 | R1 | 52 | R2 | 52 |
| 5 | R1 | 53 | R3 | 52 |
| 6 | R2 | 53 | R3 | 53 |

**Note:** DLCIs are locally significant. The values above are the proposed mapping used in the accompanying configuration notes. Verify that they match your Packet Tracer Frame Relay switch configuration.

## IP Addressing Table

### Router Interfaces

| Router | WAN IP Address | LAN Gateway | LAN Network |
|---|---|---|---|
| R0 | 140.1.1.1/24 | 192.168.1.3 | 192.168.1.0/24 |
| R1 | 140.1.1.2/24 | 192.168.2.3 | 192.168.2.0/24 |
| R2 | 140.1.1.3/24 | 192.168.3.3 | 192.168.3.0/24 |
| R3 | 140.1.1.4/24 | 192.168.4.3 | 192.168.4.0/24 |

### PC Addressing

| Branch LAN | PC 1 | PC 2 | Default Gateway |
|---|---|---|---|
| R0 LAN | 192.168.1.1/24 | 192.168.1.2/24 | 192.168.1.3 |
| R1 LAN | 192.168.2.1/24 | 192.168.2.2/24 | 192.168.2.3 |
| R2 LAN | 192.168.3.1/24 | 192.168.3.2/24 | 192.168.3.3 |
| R3 LAN | 192.168.4.1/24 | 192.168.4.2/24 | 192.168.4.3 |

## Technologies and Concepts Practised

- Frame Relay WAN
- Full-Mesh Topology
- Permanent Virtual Circuits (PVCs)
- Data-Link Connection Identifiers (DLCIs)
- Frame Relay Encapsulation
- Cisco IOS Configuration
- RIPv2 Dynamic Routing
- IPv4 Addressing
- Network Connectivity Troubleshooting

## Configuration Workflow

1. Build the four-router topology and connect each router to the Frame Relay cloud.
2. Configure the Frame Relay switch interfaces and DLCI cross-connects.
3. Configure the WAN serial interfaces on R0, R1, R2 and R3.
4. Configure each router's LAN interface and connect the PCs.
5. Configure RIPv2 on all four routers.
6. Verify PVC status and routing-table entries.
7. Test communication between PCs in different branch LANs.

## Verification Commands

Use these commands on the routers, as supported by the Packet Tracer IOS image:

```bash
show ip interface brief
show frame-relay pvc
show frame-relay map
show ip route
show ip protocols
show running-config
```

On the Frame Relay switch, useful verification commands include:

```bash
show frame-relay pvc
show frame-relay route
show interfaces serial
show running-config
```

Test WAN connectivity with router-to-router pings, then test end-to-end connectivity between PCs in different LANs.

## Expected Learning Outcome

After completing this practice, you should be able to explain how a Full-Mesh Frame Relay WAN connects multiple branch routers using PVCs, how DLCIs identify virtual circuits, and how RIPv2 exchanges route information so that the branch LANs can communicate.

## Important Notes

- The configuration assumes a Frame Relay switch with four serial connections, one to each customer router. Adjust interface names to match your Packet Tracer device.
- The example uses `Serial2/0` for customer-router WAN interfaces and `Serial0/0` through `Serial0/3` for the Frame Relay switch. Your router model may use different interface names.
- Configure the clock rate on the DCE side where required.
- The DLCI plan in this README is a proposed mapping. Confirm that the switch cross-connects and router DLCI assignments match at both ends.
- Frame Relay switching commands and interface support vary by Packet Tracer router model and IOS image. Check available commands using `?`.
- If using point-to-point subinterfaces instead of a multipoint physical interface, use a separate IP subnet for each PVC and update the routing configuration accordingly. Do not mix the two addressing designs.

## Practice Challenge

Once all PVCs are active and RIPv2 has converged:

- Ping from a PC in the R0 LAN to PCs in the R1, R2 and R3 LANs.
- Check that all four LAN networks appear in the routing tables.
- If a ping fails, troubleshoot the physical interfaces, Frame Relay PVC status, DLCI mapping, IP addressing and RIP configuration.

---

**Environment:** Cisco Packet Tracer  
**Lab Type:** Networking Practice  
**Routing Protocol:** RIPv2  
**WAN Technology:** Frame Relay
