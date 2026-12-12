# Cisco Enterprise Network Topology Design and Simulation

## Project Overview
This project focuses on designing and simulating three different enterprise network topologies using **Cisco Packet Tracer**. Each topology contains routers, switches, PCs, and servers to demonstrate real-world networking concepts.

The project is developed as part of the Cisco Networking Certification (CCNA Practical Labs), under the course **19CS581 – Network Infrastructure and Protocols**.

## Objectives
- Design three different enterprise network topologies.
- Configure routers, switches, and end devices.
- Implement IPv4 addressing and subnetting.
- Configure VLANs and inter-VLAN routing.
- Implement static routing and DHCP.
- Verify network connectivity using Ping and Traceroute.
- Understand enterprise LAN and WAN network design.

## Tools and Technologies
- Cisco Packet Tracer
- Cisco Routers
- Cisco Switches
- IPv4 Addressing
- VLAN Configuration
- Static Routing
- DHCP
- Network Troubleshooting

## Project Topologies

### Lab 1 – Campus LAN Topology
**Description:**

Designed a campus network connecting different departments such as CSE, ECE, and Administration.

**Components:**
- 3 Routers
- 6 Switches
- 20 PCs and Servers

**Concepts Implemented:**
- VLAN Segmentation
- Router-on-a-Stick
- Inter-VLAN Routing
- IPv4 Addressing

**VLAN Details:**

| VLAN ID | Department | Network |
|---|---|---|
| 10 | CSE | 192.168.10.0/24 |
| 20 | ECE | 192.168.20.0/24 |
| 30 | Administration | 192.168.30.0/24 |

### Lab 2 – Branch Office Network
**Description:**

Designed a network connecting a main office with two branch offices using routers and switches.

**Components:**
- 3 Routers
- 6 Switches
- 21 End Devices

**Concepts Implemented:**
- Static Routing
- IPv4 Subnetting
- LAN Communication
- Router-to-Router Connectivity

**IP Addressing:**

| Network | IP Address |
|---|---|
| Main Office | 192.168.1.0/24 |
| Branch 1 | 192.168.2.0/24 |
| Branch 2 | 192.168.3.0/24 |
| Router Link 1 | 10.0.0.0/30 |
| Router Link 2 | 10.0.0.4/30 |

### Lab 3 – Multi-Layer Enterprise Topology
**Description:**

Designed a multi-layer enterprise network using core, distribution, and access layers with centralized server management.

**Components:**
- 3 Routers
- 8 Switches
- 22 End Devices

**Concepts Implemented:**
- Hierarchical Network Design
- DHCP Configuration
- VLAN Management
- Server Farm
- IPv4 Addressing

**Network Segments:**

| Department | Network |
|---|---|
| HR | 192.168.10.0/24 |
| Finance | 192.168.20.0/24 |
| IT | 192.168.30.0/24 |
| Server Farm | 192.168.40.0/24 |

## Network Verification

The following commands are used to verify network configurations and connectivity.

**Ping Test**
```bash
ping 192.168.10.1
```

**Traceroute**
```bash
tracert 192.168.20.1
```

**Router Interface Verification**
```bash
show ip interface brief
```

**VLAN Verification**
```bash
show vlan brief
```

**Routing Table Verification**
```bash
show ip route
```
## Project Output
## 1.<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/e55851bc-25ef-479a-81fc-d17f03854f55" />
## 2.<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/dc5ed920-75fc-4de4-ae9c-c8e719f62ce8" />
## 3.<img width="1726" height="1135" alt="image" src="https://github.com/user-attachments/assets/62f653dd-d4e4-4356-baa0-a9f2bb2ae11e" />
## 4.<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/4c338fbd-2a53-4fc2-aec5-0df1e3d1f6b8" />

## Expected Outcomes
- Successful communication between network devices.
- Proper VLAN segmentation.
- Successful inter-VLAN communication.
- Connectivity between main and branch offices.
- Automatic IP address allocation through DHCP.
- Efficient enterprise network management.

## Applications
- Educational Institutions
- Corporate Offices
- Banking Networks
- Hospital Networks
- Enterprise Organizations

