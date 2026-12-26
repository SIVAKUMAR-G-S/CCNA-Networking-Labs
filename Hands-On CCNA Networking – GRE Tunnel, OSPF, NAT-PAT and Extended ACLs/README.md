# Hands-On CCNA Networking – GRE Tunnel, OSPF, NAT/PAT and Extended ACLs

## Project Overview

This lab focuses on configuring and practising multi-site network connectivity using **Cisco Packet Tracer**.

The topology connects two branch offices (Site A and Site B) through an ISP network using a GRE tunnel. OSPF is used for dynamic routing between the sites, while NAT/PAT provides Internet access and Extended ACLs control network traffic.

## Network Topology

The lab consists of:

- 1 ISP Router
- 2 Branch Routers (Site A and Site B)
- 4 Access Switches
- 8 End Devices (PCs)
- 2 Branch LANs at each site
- 1 GRE Tunnel between the branch routers
![GRE Tunnel, OSPF, NAT/PAT and Extended ACL Topology](topology.jpeg)

## IP Addressing Scheme

### ISP and WAN Networks

| Connection | Network | Router IP |
|---|---|---|
| ISP – Site A | 50.50.50.0/24 | ISP: 50.50.50.51, Site A: 50.50.50.50 |
| ISP – Site B | 60.60.60.0/24 | ISP: 60.60.60.61, Site B: 60.60.60.60 |

### Site A – LAN Networks

| LAN | Network | Gateway | PC Addresses |
|---|---|---|---|
| LAN 1 | 10.0.0.0/24 | 10.0.0.3 | 10.0.0.1, 10.0.0.2 |
| LAN 2 | 20.0.0.0/24 | 20.0.0.3 | 20.0.0.1, 20.0.0.2 |

### Site B – LAN Networks

| LAN | Network | Gateway | PC Addresses |
|---|---|---|---|
| LAN 1 | 30.0.0.0/24 | 30.0.0.3 | 30.0.0.1, 30.0.0.2 |
| LAN 2 | 40.0.0.0/24 | 40.0.0.3 | 40.0.0.1, 40.0.0.2 |

## Key Technologies Practised

### 1. GRE Tunnel Configuration
- Configured a GRE tunnel between Site A and Site B.
- Practised tunnel source and destination configuration.
- Established private network connectivity through the ISP underlay.

### 2. OSPF Dynamic Routing
- Practised OSPF configuration between branch routers.
- Advertised remote LAN networks through the GRE tunnel.
- Verified routing table entries and network reachability.

### 3. NAT/PAT Configuration
- Practised NAT overload (PAT) for Internet-bound traffic.
- Configured inside and outside NAT interfaces.
- Verified NAT translations and statistics.

### 4. Extended ACL Configuration
- Created named Extended ACLs.
- Practised permitting and denying traffic based on source and destination IP addresses.
- Implemented NAT exemption so Site A and Site B traffic can retain their original private IP addresses.

## Testing and Verification

The following commands were used for configuration verification and troubleshooting:

**GRE Tunnel**
```cisco
show interfaces tunnel 0
show ip interface brief
```

**OSPF**
```cisco
show ip ospf neighbor
show ip route ospf
show ip protocols
```

**NAT/PAT**
```cisco
show ip nat translations
show ip nat statistics
```

**Extended ACL**
```cisco
show access-lists
show ip interface
```

**Connectivity Testing**
```cisco
ping
traceroute
```

## Learning Outcomes

- Gained practical experience with site-to-site GRE tunnelling.
- Understood how OSPF supports dynamic routing between remote LANs.
- Practised NAT/PAT for translating private addresses for external access.
- Learned how Extended ACLs control traffic and how NAT exemption works.
- Improved troubleshooting skills using Cisco IOS verification commands.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- Networking Concepts: GRE, OSPF, NAT/PAT and ACLs

## Conclusion

This hands-on CCNA practice lab helped strengthen my understanding of multi-site network connectivity, dynamic routing, address translation and traffic filtering.

Continuously practising and improving my networking skills through real-world-inspired Cisco Packet Tracer labs.

---

**Topics:** CCNA | GRE Tunnel | OSPF | NAT | PAT | Extended ACL | Site-to-Site Connectivity | Cisco Packet Tracer
