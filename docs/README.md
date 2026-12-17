# Enterprise Multi-Site Network Design

A Cisco Packet Tracer-based enterprise network project demonstrating multi-site connectivity, network segmentation, dynamic routing, centralized network services, NAT/PAT, and secure site-to-site VPN communication.

## Project Overview

This project simulates an enterprise network consisting of:

- One Headquarter (HQ)
- Two Branch Offices
- One simulated ISP network

The HQ acts as the central site, connecting both branch offices through a hub-and-spoke WAN architecture.

GRE over IPsec provides logical site-to-site tunnels and protects traffic across the simulated ISP network.

## Network Topology

![Enterprise Network Topology](topology/network-diagram.png)

**Topology source:** `topology/`

Open `topology/enterprise-network-design.pkt` using Cisco Packet Tracer to explore the network.

## Network Architecture

| Site | Network Components |
|---|---|
| HQ | HQ-R1, Layer 3 Core Switch, Access Switches, Server |
| Branch A | Branch Router, Access Switch, Staff and Sales VLANs |
| Branch B | Branch Router, Access Switch, Staff and Sales VLANs |
| ISP | ISP-R1 for simulated WAN connectivity |

## Technologies Implemented

- VLANs and 802.1Q trunking
- Inter-VLAN routing
- OSPF dynamic routing
- Centralized DHCP at HQ
- DHCP relay using `ip helper-address`
- DNS services
- NAT/PAT
- GRE over IPsec site-to-site VPN
- Extended ACL configuration

## IP Addressing

The project uses separate private IP networks for HQ and both branch offices.

| Site | Network |
|---|---|
| HQ IT | 10.1.10.0/24 |
| HQ Sales | 10.1.20.0/24 |
| HQ HR | 10.1.30.0/24 |
| HQ Servers | 10.1.40.0/24 |
| Branch A Staff | 10.2.10.0/24 |
| Branch A Sales | 10.2.20.0/24 |
| Branch B Staff | 10.3.10.0/24 |
| Branch B Sales | 10.3.20.0/24 |

For complete addressing details, see [`docs/ip-addressing.md`](docs/ip-addressing.md).

## Key Network Services

**DHCP:** HQ uses a centralized DHCP server. Branch offices use local DHCP pools.

**DNS:** HQ server provides DNS resolution for `hq-srv1.acme.local`.

**NAT/PAT:** Routers translate private addresses for simulated external connectivity.

**Routing:** OSPF dynamically exchanges routes between HQ and branch networks.

**VPN:** GRE tunnels carry routed traffic, while IPsec protects GRE traffic across the simulated WAN.

## Verification and Testing

The following results were observed during testing:

| Test | Result |
|---|---|
| VLAN verification | Captured |
| Trunk verification | Captured |
| Inter-VLAN connectivity | Successful |
| OSPF neighbor adjacency | FULL |
| HQ DHCP assignment | Successful |
| DNS hostname resolution | Successful |
| NAT/PAT connectivity | Successful |
| IKE Security Association | QM_IDLE |
| IPsec encryption/decryption counters | Increased |
| ESP packet inspection | Verified in Simulation Mode |
| Branch-to-HQ server connectivity | Successful |

Screenshots are available in the [`tests/`](tests/) directory.

## Security Configuration

The project includes:
- An extended ACL restricting HQ Sales-to-HR traffic.
- GRE over IPsec for protected WAN communication.

Further validation is pending for complete ACL enforcement, SSH management restrictions, and switch port security. These are documented in [`docs/security-policy.md`](docs/security-policy.md).

## Repository Structure

```text
enterprise-network-design/
│
├── configs/
│   ├── HQ-R1.txt
│   ├── ISP-R1.txt
│   ├── BR-A-R1.txt
│   ├── BR-B-R1.txt
│   ├── HQ-CORE-SW1.txt
│   ├── HQ-SW1.txt
│   ├── HQ-SW2.txt
│   ├── BR-A-SW1.txt
│   └── BR-B-SW1.txt
│
├── docs/
│   ├── ip-addressing.md
│   ├── device-inventory.md
│   ├── security-policy.md
│   └── troubleshooting-log.md
│
├── topology/
│   ├── network-diagram.png
│   └── enterprise-network-design.pkt
│
├── tests/
│   └── verification screenshots
│
└── README.md
```

## How to Open the Project

1. Install Cisco Packet Tracer.
2. Clone or download this repository.
3. Open the `.pkt` file inside the `topology/` directory.
4. Explore the network topology and device configurations.
5. Use the verification commands documented in this repository.

## Limitations

- This project is built and tested in Cisco Packet Tracer.
- The ISP and external destination are simulated.
- The WAN uses a single link per branch; redundant WAN failover is not implemented.
- Not all planned security controls have completed end-to-end testing.
- This is a learning and portfolio project, not a production-ready deployment.

## Future Improvements

- Implement and verify complete branch access restrictions.
- Complete SSH access-control testing.
- Implement switch port security and BPDU Guard.
- Add WAN redundancy and failover.
- Integrate centralized monitoring and logging.
- Explore firewall and SOC monitoring integration.

## Documentation

- [IP Addressing Plan](docs/ip-addressing.md)
- [Device Inventory](docs/device-inventory.md)
- [Security Policy](docs/security-policy.md)
- [Troubleshooting Log](docs/troubleshooting-log.md)

## Author

**Shubhanshu Tiwari**

Networking | Infrastructure | Cybersecurity

