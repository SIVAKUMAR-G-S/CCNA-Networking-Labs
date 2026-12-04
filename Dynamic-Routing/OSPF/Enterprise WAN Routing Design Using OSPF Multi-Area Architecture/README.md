# Enterprise WAN Routing Design Using OSPF Multi-Area Architecture

## Project Overview

An enterprise-scale WAN routing lab designed and simulated using **Cisco
Packet Tracer**. The topology connects multiple departmental and branch
LANs through a redundant central backbone, using OSPFv2 multi-area
routing.

This project demonstrates OSPF neighbor formation, inter-area route
exchange, multiple locally significant OSPF process IDs, redundant
routing paths, and failover testing across a large multi-area network.

## Project Details

  Item                      Details
  ------------------------- ------------------------------------------------
  Tool                      Cisco Packet Tracer
  Routers                   24 (R1--R24)
  Switches                  10
  End devices               20 PCs
  OSPF areas                7 (Area 0, 10, 20, 30, 40, 55, 60)
  Routing protocol          OSPFv2
  OSPF process IDs          Multiple process IDs used on different routers
  Addressing                IPv4; /24 LANs and /30 point-to-point links
  Topology file             `lab.pkt`
  Configuration reference   `configuration.txt`
  Topology image            `topology.png`

## Network Topology Diagram

The diagram below shows the multi-area OSPF topology, including the
central Area 0 backbone, surrounding branch and departmental areas,
router-to-router links, access switches, and end devices.

![Enterprise WAN Multi-Area OSPF Topology](topology.png)

## Topology Summary

  -----------------------------------------------------------------------
  Area                    Network role            End devices shown
  ----------------------- ----------------------- -----------------------
  Area 0                  Central backbone with   Core transit area
                          multiple interconnected 
                          routers and redundant   
                          paths                   

  Area 10                 Right-side departmental PC8--PC11
                          network                 

  Area 20                 Upper-center            PC18--PC19
                          departmental network    

  Area 30                 Upper-left departmental PC0--PC3
                          network                 

  Area 40                 Lower-left branch       PC4--PC7
                          network                 

  Area 55                 Lower-center network    PC16--PC17

  Area 60                 Lower-right branch      PC12--PC15
                          network                 
  -----------------------------------------------------------------------

The topology uses multiple router-to-router links in the backbone and
branch sections to provide alternate routing paths where the physical
design permits.

## IP Addressing Plan

The topology uses `/24` subnets for LAN segments and `/30` subnets for
point-to-point router links. The network labels below are transcribed
from the topology diagram. Confirm interface-level assignments against
the actual Packet Tracer file before applying configurations.

### LAN Networks

  Area      Network / Department     Network address   Prefix
  --------- ---------------------- ----------------- --------
  Area 30   LAN 1                     `192.168.10.0`    `/24`
  Area 30   LAN 2                     `192.168.20.0`    `/24`
  Area 10   LAN 1                     `192.168.30.0`    `/24`
  Area 10   LAN 2                     `192.168.40.0`    `/24`
  Area 40   LAN 1                     `192.168.50.0`    `/24`
  Area 40   LAN 2                     `192.168.60.0`    `/24`
  Area 60   LAN 1                     `192.168.70.0`    `/24`
  Area 60   LAN 2                     `192.168.80.0`    `/24`
  Area 55   LAN                       `192.168.90.0`    `/24`
  Area 20   LAN                      `192.168.100.0`    `/24`

### Point-to-Point WAN Links

The topology diagram labels the following `/30` networks for router
interconnections:

  WAN link network     Prefix
  ------------------ --------
  `10.0.12.0`           `/30`
  `20.0.12.0`           `/30`
  `30.0.12.0`           `/30`
  `40.0.12.0`           `/30`
  `50.0.12.0`           `/30`
  `60.0.12.0`           `/30`
  `70.0.12.0`           `/30`
  `80.0.12.0`           `/30`
  `90.0.12.0`           `/30`
  `100.0.12.0`          `/30`
  `110.0.12.0`          `/30`
  `120.0.12.0`          `/30`
  `130.0.12.0`          `/30`
  `140.0.12.0`          `/30`
  `150.0.12.0`          `/30`
  `160.0.12.0`          `/30`
  `170.0.12.0`          `/30`
  `180.0.12.0`          `/30`
  `190.0.12.0`          `/30`
  `200.0.12.0`          `/30`
  `210.0.12.0`          `/30`
  `211.0.12.0`          `/30`
  `212.0.12.0`          `/30`
  `213.0.12.0`          `/30`

**Addressing note:** These are network labels, not a complete
interface-address table. Verify each router interface IP, subnet mask,
and neighboring endpoint in Packet Tracer.

## Multiple OSPF Process IDs

This project uses **multiple OSPF process IDs on different routers**. On
Cisco IOS, an OSPF process ID is locally significant to the router.
Neighboring routers do not need to use the same process ID to form an
OSPF adjacency.

The OSPF interfaces on both ends of a link must still have compatible
settings, including:

-   Matching area ID on the connected link.
-   Compatible subnet and interface addressing.
-   Matching Hello and Dead intervals.
-   Compatible authentication configuration.
-   Consistent area-type configuration where Stub or NSSA areas are
    used.

Keep a record of the process ID and router ID configured on each router
to make troubleshooting easier.

## Network Devices

  -----------------------------------------------------------------------
  Device / Group                      Role
  ----------------------------------- -----------------------------------
  Backbone routers                    Provide the central Area 0 routing
                                      infrastructure and alternate paths

  Area routers                        Connect departmental and branch
                                      networks to the OSPF domain

  Access switches                     Connect PCs to their local LANs

  PCs                                 Provide end-to-end connectivity
                                      test points

  Router-to-router links              Carry OSPF adjacency and routing
                                      information between routers
  -----------------------------------------------------------------------

## Technologies and Concepts Used

-   Cisco Packet Tracer
-   Cisco IOS CLI
-   OSPFv2 multi-area routing
-   Multiple OSPF process IDs
-   Backbone Area 0
-   Area Border Router (ABR) operation
-   IPv4 addressing and subnetting
-   `/24` LAN and `/30` point-to-point networks
-   Redundant links and OSPF path selection
-   Stub-area and NSSA concepts
-   OSPF authentication, where configured
-   Route redistribution concepts, where configured
-   OSPF convergence and failover testing

## Configuration and Verification

The accompanying `configuration.txt` provides initial OSPF configuration
examples for these selected routers:

-   R15
-   R2
-   R10
-   R3
-   R13
-   R5
-   R23
-   R18
-   R24

The file is a starting reference for these nine routers; it is not a
complete configuration for all 24 routers. Check the
interface-to-network and area mapping against the live Packet Tracer
topology before applying commands.

### Suggested Configuration Workflow

1.  Assign IPv4 addresses to all router interfaces and PCs.
2.  Enable router interfaces using `no shutdown`.
3.  Verify directly connected router links.
4.  Configure the selected OSPF process ID and a unique router ID on
    each router.
5.  Advertise each connected network in its correct OSPF area.
6.  Verify ABR operation and ensure Area 0 remains a contiguous
    backbone.
7.  Apply Stub or NSSA settings only where intended, and consistently on
    all routers in that area.
8.  Configure authentication or redistribution if included in the lab
    implementation.
9.  Verify end-to-end connectivity between PCs in different areas.

### Verification Commands

``` cisco
show ip interface brief
show ip protocols
show ip ospf neighbor
show ip ospf interface brief
show ip route
show ip route ospf
show ip ospf database
```

Connectivity tests:

``` cisco
ping <destination-ip>
traceroute <destination-ip>
```

## Connectivity and Failover Testing

Test connectivity between PCs located in different OSPF areas. Confirm
that routers learn remote LAN routes and that traffic follows the
expected path.

### Failover Path Testing

The redundant links in the central backbone and branch sections are
intended to provide alternate paths where a second valid route exists.

1.  Select two PCs in different OSPF areas and verify connectivity with
    `ping`.

2.  On the source router, inspect the route to the destination network:

    ``` cisco
    show ip route <destination-network>
    show ip ospf neighbor
    ```

3.  Record the current next hop and outgoing interface.

4.  Start continuous ping traffic between the PCs.

5.  Identify a redundant router-to-router link that is part of the
    active path.

6.  Shut down one end of the selected link:

    ``` cisco
    configure terminal
    interface <interface-id>
     shutdown
    end
    ```

7.  Check OSPF neighbor changes and route recalculation:

    ``` cisco
    show ip ospf neighbor
    show ip route <destination-network>
    show ip route ospf
    ```

8.  Verify whether traffic resumes over an alternate path. Record packet
    loss and the new next hop.

9.  Restore the interface:

    ``` cisco
    configure terminal
    interface <interface-id>
     no shutdown
    end
    ```

10. Wait for OSPF to reconverge and verify that the adjacency and route
    are restored.

### Failover Observation Table

  --------------------------------------------------------------------------------
  Test       Source PC  Destination   Failed     Original   Alternate   Result
             / LAN      PC / LAN      link       next hop   next hop    
  ---------- ---------- ------------- ---------- ---------- ----------- ----------
  1                                                                     

  2                                                                     

  3                                                                     
  --------------------------------------------------------------------------------

**Important:** Do not assume a particular backup router. The actual
failover path depends on interface addressing, OSPF costs, area design,
and the links that remain operational. Use the routing table and
`traceroute` before and after each failure to identify the path.

## Project Structure

``` text
Enterprise-WAN-Routing-OSPF-Multi-Area/
│
├── README.md
├── topology.png
├── configuration.txt
└── lab.pkt
```

Keep `topology.png`, `configuration.txt`, and `lab.pkt` in the same
repository folder as `README.md` so that the relative image link and
file references work on GitHub.

## How to Use

1.  Download or clone the project repository.
2.  Open `lab.pkt` using Cisco Packet Tracer.
3.  Review the topology and IP addressing plan.
4.  Check interface addressing before applying any configuration.
5.  Use `configuration.txt` as a reference for the selected routers.
6.  Verify OSPF neighbors and learned routes.
7.  Test communication between PCs in different areas.
8.  Perform failover tests using redundant links.

## Learning Outcomes

-   Designing a large enterprise WAN topology.
-   Implementing OSPFv2 across multiple areas.
-   Understanding locally significant OSPF process IDs.
-   Understanding OSPF neighbor formation and ABR operation.
-   Practising IPv4 addressing and `/30` point-to-point subnetting.
-   Understanding route selection and redundant paths.
-   Observing OSPF convergence after link failures.
-   Verifying and troubleshooting end-to-end connectivity.
-   Documenting a network engineering lab for a technical portfolio.

## Project Information

  -----------------------------------------------------------------------
  Field                               Value
  ----------------------------------- -----------------------------------
  Project                             Enterprise WAN Routing Design Using
                                      OSPF Multi-Area Architecture

  Routing protocol                    OSPFv2

  OSPF areas                          0, 10, 20, 30, 40, 55, 60

  OSPF process IDs                    Multiple, locally significant

  Tool                                Cisco Packet Tracer

  Project type                        Enterprise WAN routing lab
                                      simulation
  -----------------------------------------------------------------------
