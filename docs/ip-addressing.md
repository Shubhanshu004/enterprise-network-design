# IP Addressing Plan — Enterprise Network

## 1. Network Overview

The network consists of three sites:

- Head Office (HQ)
- Branch A
- Branch B

All sites are connected through a simulated ISP network. HQ acts as the central hub for GRE over IPsec site-to-site VPN connectivity.

## 2. HQ VLAN Addressing

| VLAN ID | VLAN Name | Network | Default Gateway |
|---|---|---|---|
| 10 | IT | 10.1.10.0/24 | 10.1.10.1 |
| 20 | SALES | 10.1.20.0/24 | 10.1.20.1 |
| 30 | HR | 10.1.30.0/24 | 10.1.30.1 |
| 40 | SERVERS | 10.1.40.0/24 | 10.1.40.1 |
| 99 | NATIVE | Management/Native VLAN | As configured |

## 3. HQ Router-to-Core Switch Transit

| Device | Interface | IP Address |
|---|---|---|
| HQ-R1 | G0/1 | 10.1.0.1/30 |
| HQ-CORE-SW1 | Routed interface | 10.1.0.2/30 |

Network: 10.1.0.0/30

## 4. Branch A Addressing

| VLAN | Network | Default Gateway |
|---|---|---|
| Staff (10) | 10.2.10.0/24 | 10.2.10.1 |
| Sales (20) | 10.2.20.0/24 | 10.2.20.1 |

## 5. Branch B Addressing

| VLAN | Network | Default Gateway |
|---|---|---|
| Staff (10) | 10.3.10.0/24 | 10.3.10.1 |
| Sales (20) | 10.3.20.0/24 | 10.3.20.1 |

## 6. WAN Addressing

| Link | Device | IP Address |
|---|---|---|
| HQ WAN | HQ-R1 | 203.0.113.1/30 |
| HQ WAN | ISP-R1 | 203.0.113.2/30 |
| Branch A WAN | BR-A-R1 | 203.0.113.5/30 |
| Branch A WAN | ISP-R1 | 203.0.113.6/30 |
| Branch B WAN | BR-B-R1 | 203.0.113.9/30 |
| Branch B WAN | ISP-R1 | 203.0.113.10/30 |

## 7. GRE Tunnel Addressing

| Tunnel | HQ Address | Branch Address | Network |
|---|---|---|---|
| Tunnel0 | 172.16.0.1/30 | BR-A: 172.16.0.2/30 | 172.16.0.0/30 |
| Tunnel1 | 172.16.0.5/30 | BR-B: 172.16.0.6/30 | 172.16.0.4/30 |

VPN Design: GRE over IPsec (Hub-and-Spoke).

## 8. Server Addressing

| Parameter | Configuration |
|---|---|
| Server Name | HQ-SRV1 |
| IP Address | 10.1.40.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.1.40.1 |
| DNS | 10.1.40.10 |
| DNS Hostname | hq-srv1.acme.local |

## 9. DHCP Design

- HQ: Centralized DHCP using HQ-SRV1.
- Branch A: DHCP configured on BR-A-R1.
- Branch B: DHCP configured on BR-B-R1.
- HQ Core Layer 3 switch uses DHCP relay (`ip helper-address`) for HQ client VLANs.

## 10. Simulated External Network

| Parameter | Value |
|---|---|
| Simulated external target | 198.51.100.1 |
| ISP Router Loopback0 | 198.51.100.1/32 |

Note: 203.0.113.0/24 and 198.51.100.0/24 are documentation-only IP ranges used for lab simulations. They are not real public Internet addressing.

---

**Project:** Enterprise Network Design  
**Platform:** Cisco Packet Tracer  
**Routing:** OSPF  
**VPN:** GRE over IPsec