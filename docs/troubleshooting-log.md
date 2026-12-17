# Troubleshooting Log

## 1. Project Overview

This document records troubleshooting activities performed during the development and testing of the Enterprise Multi-Site Network.

## 2. Troubleshooting Records

### Issue 1: Inter-VLAN Connectivity

**Problem:** Initial ping between HQ IT and Sales PCs experienced packet loss.

**Investigation:**
- Checked PC IP configuration.
- Verified VLAN assignments.
- Checked inter-VLAN routing.

**Result:** Subsequent ping replies confirmed connectivity between the VLANs. The initial timeout was consistent with first-time ARP resolution.

### Issue 2: DHCP Configuration

**Problem:** HQ PCs required centralized IP address assignment.

**Investigation:**
- Configured DHCP pools on HQ-SRV1.
- Configured DHCP relay using `ip helper-address` on HQ-CORE-SW1.
- Checked client IP configuration.

**Result:** HQ IT client received:
- IP: 10.1.10.50
- Subnet Mask: 255.255.255.0
- Gateway: 10.1.10.1
- DNS: 10.1.40.10

### Issue 3: NAT Translation Verification

**Problem:** NAT translation table initially appeared empty.

**Investigation:**
- Checked NAT inside and outside interfaces.
- Verified the NAT access list.
- Generated traffic towards the simulated external destination.
- Checked translations immediately after generating traffic.

**Result:** NAT translations appeared, showing private source address translation to the WAN interface address.

### Issue 4: GRE over IPsec Verification

**Problem:** Needed to verify that GRE tunnel traffic was protected by IPsec.

**Investigation:**
- Checked IKE Security Associations.
- Checked IPsec Security Associations.
- Generated traffic between Branch A and HQ.
- Inspected packets in Packet Tracer Simulation Mode.

**Result:**
- IKE peers reached QM_IDLE state.
- IPsec encryption and decryption counters increased.
- ESP protocol (IP protocol 50) was observed across the simulated ISP network.

### Issue 5: OSPF Neighbor Verification

**Problem:** Needed to confirm dynamic routing adjacency between HQ and connected network devices.

**Investigation:**
- Used `show ip ospf neighbor`.
- Checked neighbor states on HQ-R1.

**Result:** Three OSPF neighbors reached FULL state:
- HQ-CORE-SW1
- Branch A router
- Branch B router

## 3. Verification Commands

The following commands were used during troubleshooting:

| Command | Purpose |
|---|---|
| `show ip interface brief` | Check interface status and IP addresses |
| `show vlan brief` | Verify VLAN configuration |
| `show interfaces trunk` | Verify trunk links |
| `show ip route` | Inspect routing table |
| `show ip ospf neighbor` | Check OSPF adjacency |
| `show ip dhcp binding` | Check DHCP leases |
| `show ip nat translations` | Inspect NAT translations |
| `show crypto isakmp sa` | Verify IKE security associations |
| `show crypto ipsec sa` | Inspect IPsec counters |
| `show access-lists` | Inspect ACL rules and counters |

## 4. Pending Verification

The following tests require further validation:

- Complete end-to-end ACL denial testing.
- Verify SSH management restrictions.
- Verify switch port security.
- Verify Branch-to-HQ HTTP access from the branch client.
- Perform a controlled WAN failure and recovery test.

## 5. Lessons Learned

- Always verify interface status before troubleshooting connectivity.
- Check VLANs, trunks, gateways, and routing when investigating communication issues.
- DHCP relay is required when clients and DHCP servers are on different networks.
- NAT translations may expire quickly, so inspect them immediately after generating traffic.
- GRE provides tunnel encapsulation, while IPsec protects traffic through encryption and integrity.
- Use show commands and packet simulation to verify network behavior rather than relying only on configuration.

## 6. Conclusion

The project successfully demonstrated multi-site connectivity, VLAN segmentation, inter-VLAN routing, centralized HQ DHCP and DNS, NAT/PAT, OSPF routing, and GRE over IPsec VPN.

Additional security controls and failure-recovery tests remain part of future validation.