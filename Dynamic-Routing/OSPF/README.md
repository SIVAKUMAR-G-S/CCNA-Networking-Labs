OSPF Network Implementation
Overview
This project demonstrates the implementation of dynamic routing using Open Shortest Path First (OSPF) in a network lab. OSPF allows routers to exchange routing information dynamically, calculate optimal paths, and adapt to network changes.

The lab is built using Cisco Packet Tracer and focuses on configuring, verifying, and troubleshooting OSPF routing.
Objectives
- Configure OSPF on Cisco routers.
- Advertise connected networks through OSPF.
- Establish and verify OSPF neighbor relationships.
- Understand OSPF route selection and metrics.
- Test end-to-end connectivity between networks.
- Observe routing convergence when a link fails and is restored.
Technologies and Tools
- Cisco Packet Tracer
- Cisco IOS CLI
- OSPF (OSPFv2)
- IPv4 addressing and subnetting
- Routing and troubleshooting commands
OSPF Features Practised
- OSPF process configuration
- Router IDs
- Area configuration
- Network advertisement
- Neighbor adjacency formation
- OSPF route learning
- Route selection based on cost
- Network convergence and redundancy
Topology
The lab topology may include multiple routers, LANs, point-to-point links, PCs, switches, and servers. The exact topology and addressing plan depend on the lab design.

All OSPF-enabled interfaces in a single-area lab are configured within Area 0.
Configuration Workflow
1. Build the topology in Cisco Packet Tracer.
2. Plan the IPv4 addresses and subnet masks for LAN and router links.
3. Configure IP addresses on router interfaces.
4. Enable interfaces using no shutdown.
5. Configure OSPF and advertise the required networks.
6. Verify OSPF neighbor relationships.
7. Verify routing tables and end-to-end connectivity.
8. Test link failure and recovery where redundant paths are available.
Example OSPF Configuration
router ospf 1
 router-id 1.1.1.1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
This is a generic example. Network statements, wildcard masks, and router IDs should be adjusted to match the actual topology.

Verification Commands
Command	Purpose
show ip interface brief	Check interface status and IP addresses
show ip ospf neighbor	Verify OSPF neighbors
show ip route	View the routing table
show ip route ospf	Display OSPF-learned routes
show ip protocols	Check routing protocol settings
show ip ospf interface brief	Review OSPF-enabled interfaces
ping <destination-ip>	Test reachability
traceroute <destination-ip>	Trace the path to a destination


Testing and Troubleshooting
- Verify IP addressing and subnet masks.
- Confirm interfaces are up/up.
- Check that both routers use the same OSPF area on a shared link.
- Confirm network statements match the interfaces.
- Check neighbor states and routing entries.
- Test connectivity between different LANs.
- Shut down a redundant link (if present) and observe route changes.
- Restore the link and verify convergence.
Learning Outcomes
By completing this lab, I practised dynamic routing configuration, OSPF neighbor formation, route advertisement, routing-table verification, connectivity testing, and troubleshooting in a simulated network environment.
Disclaimer
This is a networking practice lab created in Cisco Packet Tracer. IP addresses, topology, and configuration details should be adapted to the specific implementation.
