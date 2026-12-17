# Security Policy

## 1. Purpose

This document describes the security controls configured or planned for the Enterprise Multi-Site Network Design project.

The objective is to restrict unauthorized network access, protect communication between sites, and improve network device security.

## 2. Network Segmentation

The network uses VLANs to separate departments and services.

| VLAN | Department | Network |
|---|---|---|
| VLAN 10 | IT | 10.1.10.0/24 |
| VLAN 20 | Sales | 10.1.20.0/24 |
| VLAN 30 | HR | 10.1.30.0/24 |
| VLAN 40 | Servers | 10.1.40.0/24 |

Branch offices also use separate Staff and Sales VLANs.

## 3. Access Control Lists (ACLs)

An extended ACL named `SALES-IN` was configured on HQ-CORE-SW1.

**Configured policy:**
- Deny traffic from HQ Sales VLAN to HQ HR VLAN.
- Permit other IP traffic.

Configuration:

```cisco
ip access-list extended SALES-IN
 deny ip 10.1.20.0 0.0.0.255 10.1.30.0 0.0.0.255
 permit ip any any

interface vlan 20
 ip access-group SALES-IN in
```

**Verification status:** ACL configuration and interface binding were observed. Full end-to-end denial verification remains pending.

## 4. Site-to-Site VPN Security

GRE over IPsec is configured between HQ and both branch offices.

Security features:
- AES-256 encryption
- SHA-based integrity protection
- Pre-shared key authentication
- Diffie-Hellman Group 5
- IPsec encapsulation of GRE tunnel traffic

IKE and IPsec security associations were observed, and encryption/decryption counters increased during testing.

**Purpose:** Protect traffic travelling across the simulated ISP network.

## 5. Device Management Security

SSH is the intended secure remote-management protocol for network devices.

Recommended management policy:
- Use SSH instead of Telnet.
- Restrict device management access to authorized IT hosts.
- Use strong local credentials.
- Avoid exposing management access to user VLANs.

**Verification status:** SSH access restrictions have not yet been fully verified.

## 6. Switch Port Security

Recommended access-switch protections:
- Enable port security on host-facing access ports.
- Limit the number of MAC addresses.
- Use sticky MAC learning where appropriate.
- Enable BPDU Guard on suitable edge ports.
- Shut down unused switch ports.

**Verification status:** Port-security implementation and testing remain pending.

## 7. Security Limitations

- This is a Cisco Packet Tracer simulation.
- ACL policies have not all been verified end-to-end.
- SSH restrictions and switch port security require further testing.
- The lab does not represent a complete production security deployment.

## 8. Future Security Improvements

- Complete and verify branch-to-HQ access restrictions.
- Verify SSH-only management and authorized-source restrictions.
- Implement and test switch port security.
- Add unused-port shutdown policies.
- Add centralized logging and monitoring.
- Explore firewall-based traffic inspection and security monitoring.

