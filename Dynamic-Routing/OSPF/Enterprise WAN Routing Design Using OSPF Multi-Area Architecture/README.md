# Enterprise WAN Routing Design Using OSPF Multi-Area Architecture

## Project Overview

This project is an advanced Cisco Packet Tracer routing lab that
demonstrates the design and implementation of a large enterprise network
using **OSPFv2 multi-area routing**.

The topology contains 24 routers, multiple redundant router-to-router
links, end-user LANs, and seven OSPF areas. The objective is to build a
scalable hierarchical routing environment, establish OSPF adjacencies,
advertise internal networks, and test routing convergence when links
fail.

## Topology

The lab is divided into the following OSPF areas:

  OSPF Area   Role / Network Zone                     Area type / objective
  ----------- --------------------------------------- -----------------------
  Area 0      Backbone and central routing core       OSPF backbone
  Area 10     Department / branch LANs on the right   Inter-area routing
  Area 20     Upper-center LAN and router group       Inter-area routing
  Area 30     Department / branch LANs on the left    Inter-area routing
  Area 40     Lower-left branch network               Stub area challenge
  Area 55     Lower-center network                    NSSA challenge
  Area 60     Lower-right branch network              Inter-area routing

**Topology scale:** 24 routers (R1--R24), multiple switches, PCs,
redundant point-to-point links, and multiple LAN segments.

> Area types such as Stub and NSSA must be configured consistently on
> every router participating in the respective area. Confirm the
> intended area type and ABR placement in your Packet Tracer file before
> applying those commands.

## Addressing Plan

The topology uses `/30` subnets for point-to-point WAN links and `/24`
subnets for LAN segments.

### LAN networks visible in the addressing diagram

  OSPF Area   LAN network          Example end devices
  ----------- -------------------- ---------------------
  Area 30     `192.168.10.0/24`    PC0, PC1
  Area 30     `192.168.20.0/24`    PC2, PC3
  Area 20     `192.168.100.0/24`   PC18, PC19
  Area 10     `192.168.30.0/24`    PC8, PC9
  Area 10     `192.168.40.0/24`    PC10, PC11
  Area 40     `192.168.50.0/24`    PC4, PC5
  Area 40     `192.168.60.0/24`    PC6, PC7
  Area 60     `192.168.70.0/24`    PC12, PC13
  Area 60     `192.168.80.0/24`    PC14, PC15
  Area 55     `192.168.90.0/24`    PC16, PC17

### Point-to-point WAN networks

The diagram labels the following `/30` networks for router
interconnections:

`10.0.12.0/30`, `20.0.12.0/30`, `30.0.12.0/30`, `40.0.12.0/30`,
`50.0.12.0/30`, `60.0.12.0/30`, `70.0.12.0/30`, `80.0.12.0/30`,
`90.0.12.0/30`, `100.0.12.0/30`, `110.0.12.0/30`, `120.0.12.0/30`,
`130.0.12.0/30`, `140.0.12.0/30`, `150.0.12.0/30`, `160.0.12.0/30`,
`170.0.12.0/30`, `180.0.12.0/30`, `190.0.12.0/30`, `200.0.12.0/30`,
`210.0.12.0/30`, `211.0.12.0/30`, `212.0.12.0/30`, and `213.0.12.0/30`.

Use the Packet Tracer diagram and each router's
`show ip interface brief` output to confirm which endpoint addresses
belong to each interface. The network list alone does not specify every
router-to-router endpoint mapping.

### Multiple OSPF Process IDs

This project intentionally uses multiple OSPF process IDs on different
routers. The process ID is a locally significant identifier used by the
router to distinguish its OSPF process; it is **not** exchanged in OSPF
Hello packets and does not have to match between neighboring routers.

For successful neighbor relationships, verify that the connected
interfaces use compatible OSPF settings, including the same area ID,
matching hello/dead timers, compatible authentication, and compatible
network/subnet configuration. Ensure that every router participating in
a given area has a consistent area type (for example, Stub or NSSA).

Record the process ID used on each router in your lab notes so that the
configuration remains easy to troubleshoot and maintain.

## Technologies and Concepts Practised

-   OSPFv2 multi-area routing
-   Backbone Area 0 and inter-area routing
-   Area Border Router (ABR) operation
-   OSPF router IDs and neighbor adjacency
-   `/30` point-to-point addressing and `/24` LAN addressing
-   Redundant paths and OSPF route selection
-   OSPF authentication (MD5, where configured)
-   Stub-area and NSSA concepts
-   External route redistribution (RIP / BGP simulation, where
    configured)
-   Routing-table verification and failure convergence

## Failover Path Design and Testing

The central Area 0 contains multiple redundant router-to-router links.
These alternate links allow OSPF to recalculate routes when an active
path becomes unavailable.

### Failover objective

Demonstrate that traffic between an edge area and another network can
continue to reach its destination after a selected backbone or uplink
fails, provided another valid OSPF path remains available.

### Failover test procedure

1.  Choose two PCs in different OSPF areas and verify that they can
    communicate.

2.  On the source-side router, inspect the route to the destination LAN:

    ``` cisco
    show ip route <destination-network>
    show ip ospf neighbor
    ```

3.  Record the outgoing interface and next-hop router used by the
    current route.

4.  Run a continuous ping from the source PC to the destination PC. If
    supported in your Packet Tracer version, use the command prompt's
    continuous ping option.

5.  Identify one redundant Area 0 link that is part of the current path.
    Do not shut down the only connection to an area or disconnect the
    backbone from Area 0.

6.  On one end of the selected link, disable the interface:

    ``` cisco
    configure terminal
    interface <interface-id>
     shutdown
    end
    ```

7.  Observe OSPF neighbor changes and route recalculation:

    ``` cisco
    show ip ospf neighbor
    show ip route <destination-network>
    show ip route ospf
    ```

8.  Check whether traffic resumes over an alternate path. Record packet
    loss, the new next hop, and the new outgoing interface.

9.  Restore the link:

    ``` cisco
    configure terminal
    interface <interface-id>
     no shutdown
    end
    ```

10. Wait for OSPF to reconverge, then verify the restored neighbor
    adjacency and routing path.

### Suggested failover scenarios

  -----------------------------------------------------------------------
  Test                    Failure to simulate     What to verify
  ----------------------- ----------------------- -----------------------
  1                       Shut down one redundant Backbone traffic uses
                          link inside Area 0      another available path

  2                       Shut down a different   OSPF recalculates
                          Area 0 link             routes without losing
                                                  all backbone
                                                  connectivity

  3                       Shut down one uplink    The area remains
                          from an edge-area       reachable if a second
                          router toward an ABR    valid ABR/uplink path
                                                  exists

  4                       Shut down one           Branch traffic uses its
                          inter-router link       alternate internal
                          inside a branch area    path, if present

  5                       Restore each failed     OSPF adjacency and
                          link                    preferred route return
                                                  after reconvergence
  -----------------------------------------------------------------------

### Failover observation table

Complete this table during testing:

  -----------------------------------------------------------------------------
  Test      Source PC Destination   Failed    Original   Alternate   Result
            / LAN     PC / LAN      link      next hop   next hop    
  --------- --------- ------------- --------- ---------- ----------- ----------
  1                                                                  

  2                                                                  

  3                                                                  
  -----------------------------------------------------------------------------

**Important:** The exact alternate path depends on the interface
addressing, OSPF costs, area design, and links that are operational in
your Packet Tracer file. Do not assume a specific backup router in
advance. Use `show ip route`, `show ip ospf neighbor`, and `traceroute`
before and after each failure to identify the actual path. A redundant
physical link provides failover only when OSPF has a valid route through
it.

## Configuration Scope

The accompanying `configuration.txt` contains initial OSPF process
configuration examples for these requested routers:

-   R15
-   R2
-   R10
-   R3
-   R13
-   R5
-   R23
-   R18
-   R24

The project uses **multiple OSPF process IDs across different routers**,
with unique router IDs. OSPF process IDs are locally significant on
Cisco routers: neighboring routers do not need to use the same process
ID to form an adjacency. Each router's OSPF process must still include
the correct interfaces and area assignments.

**Important:** The configuration file is a starting point for the
selected routers, not a verified, complete configuration for all 24
routers. Some router-to-link and area assignments are difficult to
determine unambiguously from the topology image. Before applying the
commands:

1.  Run `show ip interface brief` on the router.
2.  Confirm the IP address and subnet mask on each connected interface.
3.  Match each interface to the correct subnet and OSPF area.
4.  Ensure both ends of every router-to-router link use the same subnet
    and area.
5.  Remove or edit any example `network` statement that does not match
    the actual interface assignment.

OSPF process IDs are locally significant, so neighboring routers do not
need to use the same process ID. This lab standardizes on process ID
`100` for easier administration.

## Suggested Implementation Workflow

1.  Recreate the physical topology in Cisco Packet Tracer.
2.  Assign IP addresses to all router interfaces and end devices.
3.  Enable router interfaces with `no shutdown`.
4.  Verify direct link connectivity between neighboring routers.
5.  Configure OSPF process 100 and unique router IDs.
6.  Advertise each connected network in its correct OSPF area.
7.  Configure ABRs and verify that Area 0 remains a contiguous backbone.
8.  Configure the intended Stub and NSSA area characteristics
    consistently.
9.  Configure authentication and external route redistribution if
    included in the lab objectives.
10. Verify end-to-end reachability and test alternate paths by shutting
    down selected links.

## Verification Commands

Run these commands on the routers during implementation and
troubleshooting:

``` cisco
show ip interface brief
show ip protocols
show ip ospf neighbor
show ip ospf interface brief
show ip route
show ip route ospf
show ip ospf database
```

Useful connectivity tests:

``` cisco
ping <destination-ip>
traceroute <destination-ip>
```

## Expected Outcomes

After successful configuration:

-   OSPF neighbors form on all intended router-to-router links.
-   Routers learn remote LAN and inter-area routes.
-   The backbone provides connectivity between the non-backbone areas.
-   Redundant links provide alternate paths when a link is shut down.
-   Stub / NSSA behavior and external route propagation can be observed
    where configured.
-   PCs in different areas can communicate according to the configured
    routing and security policies.

## Troubleshooting Checklist

-   Check interface status, IP address, and subnet mask.
-   Confirm that both ends of a link are in the same IP subnet.
-   Confirm that both ends of an OSPF adjacency are assigned to the same
    area.
-   Verify unique router IDs.
-   Check OSPF hello/dead timers and authentication compatibility.
-   Confirm that passive interfaces are not preventing required neighbor
    adjacencies.
-   Ensure Area 0 is contiguous and each non-backbone area has a valid
    connection to Area 0.
-   Ensure all routers in a Stub or NSSA area have compatible area-type
    configuration.
-   Use the OSPF database and routing table to investigate missing
    routes.

## Tools

-   Cisco Packet Tracer
-   Cisco IOS router CLI

## Project Status

**Practice lab / hands-on implementation.** Complete the configuration,
verify all adjacencies, test end-to-end connectivity, and document any
design changes made during troubleshooting.

