# Device Inventory

## 1. Project Overview

This document lists the network devices used in the Enterprise Multi-Site Network Design project.

The network consists of one Headquarter (HQ), two branch offices, and an ISP simulation router.

## 2. Router Inventory

| Device Name | Location | Role |
|---|---|---|
| HQ-R1 | Headquarter | WAN connectivity, GRE/IPsec VPN, OSPF, NAT/PAT |
| BR-A-R1 | Branch A | Branch routing, DHCP, GRE/IPsec VPN, OSPF, NAT/PAT |
| BR-B-R1 | Branch B | Branch routing, DHCP, GRE/IPsec VPN, OSPF, NAT/PAT |
| ISP-R1 | ISP Simulation | Connects HQ and both branch routers; simulates external connectivity |

## 3. Switch Inventory

| Device Name | Location | Role |
|---|---|---|
| HQ-CORE-SW1 | HQ | Layer 3 switching, inter-VLAN routing, ACLs |
| HQ-SW1 | HQ | Access-layer connectivity |
| HQ-SW2 | HQ | Access-layer connectivity |
| BR-A-SW1 | Branch A | Branch endpoint connectivity and VLAN access |
| BR-B-SW1 | Branch B | Branch endpoint connectivity and VLAN access |

## 4. Server Inventory

| Device Name | IP Address | Role |
|---|---|---|
| HQ-SRV1 | 10.1.40.10/24 | Centralized DHCP and DNS services |

**Server Gateway:** 10.1.40.1

**DNS Record:** `hq-srv1.acme.local` → `10.1.40.10`

## 5. Network Technologies Used

- VLANs and 802.1Q trunking
- Inter-VLAN routing
- OSPF dynamic routing
- DHCP and DHCP relay
- DNS services
- NAT/PAT
- GRE over IPsec site-to-site VPN
- Extended Access Control Lists (ACLs)
- SSH management

## 6. Network Architecture

- HQ acts as the central site.
- Branch A and Branch B connect to HQ through the simulated ISP.
- GRE tunnels provide logical connectivity between HQ and branches.
- IPsec protects GRE traffic across the simulated WAN.
- OSPF dynamically advertises routes across the tunnel interfaces.
- HQ provides centralized DHCP and DNS services for its VLANs.

## 7. Lab Environment

- Simulation Tool: Cisco Packet Tracer
- Network Architecture: Hub-and-Spoke
- Number of Routers: 4
- Number of Switches: 5
- Number of Servers: 1

**Note:** This project uses simulated network devices and documentation IP ranges. It is a lab environment, not a production deployment.