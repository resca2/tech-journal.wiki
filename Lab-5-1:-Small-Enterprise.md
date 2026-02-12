# Lab 5-1: Enterprise Network Design in Packet Tracer



## Overview
Built a multi-VLAN hospital network with:
- 1 Distribution/Border Router (3560 MLS)
- 3 Core switches (2960)
- 3 Edge switches (2960)
- DHCP and DNS servers in data center

## Subnet Design

| VLAN | Purpose | Network | Mask | Gateway | Host Range |
|------|---------|---------|------|---------|------------|
| 1 | Default/Services | 10.20.0.0/24 | 255.255.255.0 | 10.20.0.1 | .2-.254 |
| 10 | Clinic | 10.20.2.0/23 | 255.255.254.0 | 10.20.2.1 | .2-.510 |
| 20 | Visitor | 10.20.4.0/23 | 255.255.254.0 | 10.20.4.1 | .2-.510 |
| 30 | Office | 10.20.6.0/23 | 255.255.254.0 | 10.20.6.1 | .2-.510 |
| 40 | Counseling | 10.20.8.0/24 | 255.255.255.0 | 10.20.8.1 | .2-.254 |

**Key:** 300 hosts = /23 subnet (510 usable), 150 hosts = /24 subnet (254 usable)

---

## 1. Multilayer Switch Configuration (Hospital Router)

<details>
<summary>Enable routing and create VLANs</summary>

* enable
* conf t
* ip routing

* vlan 10
* name Clinic
* vlan 20
* name Visitor
* vlan 30
* name Office
* vlan 40
* name Counseling
* exit

</details>

<details>
<summary>Configure VLAN interfaces (SVIs)</summary>

* interface vlan 1
* ip address 10.20.0.1 255.255.255.0
* no shutdown

* interface vlan 10
* ip address 10.20.2.1 255.255.254.0
* no shutdown

* interface vlan 20
* ip address 10.20.4.1 255.255.254.0
* no shutdown

* interface vlan 30
* ip address 10.20.6.1 255.255.254.0
* no shutdown

* interface vlan 40
* ip address 10.20.8.1 255.255.255.0
* no shutdown


**Note:** VLAN 1 is down by default on routers - must use `no shutdown`
</details>

### Configure Trunk Ports

interface range fa0/1-3
switchport mode trunk


### IP Helper Addresses (DHCP Relay)
**Do this on ALL switches**
* interface vlan 10
* ip helper-address 10.20.0.2

* interface vlan 20
* ip helper-address 10.20.0.2

* interface vlan 30
* ip helper-address 10.20.0.2

* interface vlan 40
* ip helper-address 10.20.0.2


**What it does:** Forwards DHCP broadcasts from clients to DHCP server (10.20.0.2) across VLANs

---

## 2. Core Switch Configuration
**Do this on both North and South Core Switches**
enable
conf t

vlan 10
name Clinic
vlan 20
name Visitor
vlan 30
name Office
vlan 40
name Counseling
exit

! Trunk to router
interface fa0/1
switchport mode trunk

! Trunk to edge switch
interface fa0/2
switchport mode trunk



---

## 3. Edge Switch Configurations

enable
conf t

vlan 10
vlan 20
vlan 30
vlan 40
exit

! Trunk to core
interface fa0/1
switchport mode trunk

! Clinic ports (6)
interface range fa0/2-7
switchport mode access
switchport access vlan 10

! Visitor ports (4)
interface range fa0/8-11
switchport mode access
switchport access vlan 20

! Office ports (6)
interface range fa0/12-17
switchport mode access
switchport access vlan 30
```

---

## 4. DHCP Server Setup

### Static IP Configuration
- IP: `10.20.0.2`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `10.20.0.1`
- DNS Server: `10.20.0.50`

### Creating DHCP Pools

<details>
<summary>Pool configuration details</summary>

Navigate to: Services → DHCP → Turn Service **ON**


| Pool Name | Default Gateway | DNS Server | Start IP | Subnet Mask | Max Users |
|-----------|----------------|------------|----------|-------------|-----------|
| Clinic | 10.20.2.1 | 10.20.0.50 | 10.20.2.10 | 255.255.254.0 | 240 |
| Visitor | 10.20.4.1 | 10.20.0.50 | 10.20.4.10 | 255.255.254.0 | 240 |
| Office | 10.20.6.1 | 10.20.0.50 | 10.20.6.10 | 255.255.254.0 | 240 |
| Counseling | 10.20.8.1 | 10.20.0.50 | 10.20.8.10 | 255.255.255.0 | 140 |

**Critical:** Each pool needs the correct default gateway for its VLAN - not the same gateway for all pools!
</details>

---

## 5. DNS Server Setup

### Static IP Configuration
- IP: `10.20.0.50`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `10.20.0.1`

### DNS Service Configuration
Navigate to: Services → DNS → Turn Service **ON**

**A Records to create:**
```
ns.twenty.com       → 10.20.0.50

dhcp.twenty.com     → 10.20.0.2
```

---

## Verification Commands

### Check VLAN Configuration

* show vlan brief
* show interfaces trunk
* show ip interface brief


### Check Routing
* cisco
* show ip route
* show running-config


### Test from Client PC

* ipconfig                    # Verify DHCP assignment
* ping 10.20.X.X             # Test inter-VLAN routing
* nslookup ns.twenty.com     # Test DNS resolution


---

## Common Issues & Solutions

<details>
<summary>Issue: IP address overlap error on multilayer switch</summary>

**Problem:** `10.20.0.0 overlaps with Vlan10`

**Cause:** Subnets are too large or poorly planned - ranges are overlapping

**Fix:** Redesign subnet table with non-overlapping ranges. For 300+ hosts, use /23 subnets starting at even boundaries (10.20.2.0, 10.20.4.0, etc.)
</details>

<details>
<summary>Issue: DHCP not working on client VLANs</summary>

**Problem:** Clients in VLANs 10-40 not getting IP addresses

**Cause:** Missing `ip helper-address` on router VLAN interfaces

**Fix:** Add `ip helper-address 10.20.0.2` to each VLAN interface on the multilayer switch
</details>

<details>
<summary>Issue: DNS not resolving</summary>

**Problem:** `nslookup` fails or times out

**Troubleshooting:**
1. Verify DNS service is ON in Packet Tracer
2. Check A records are created correctly
3. Verify DHCP pools are assigning DNS server (10.20.0.50)
4. Confirm client received DNS setting: `ipconfig /all`
</details>

<details>
<summary>Issue: Can't ping between VLANs</summary>

**Problem:** PC in VLAN 10 can't reach PC in VLAN 20

**Troubleshooting:**
1. Verify `ip routing` enabled on multilayer switch
2. Check all VLAN interfaces are `no shutdown`
3. Verify trunk ports: `show interfaces trunk`
4. Test gateway first: ping default gateway from client
</details>

---

## Packet Tracer Tips

- **Auto-save:** Set to 1 minute in Options → Preferences → Miscellaneous
- **Trunk verification:** Green triangles = trunk up, Orange = negotiating, Red = down
- **Cable types:** Use straight-through between switch-PC, crossover for switch-switch (PT auto-selects)
- **Fast config copy:** Can copy/paste running-config between similar devices in notepad
- **Simulation mode:** Use to visualize DHCP discover/offer process

---

## Key Concepts

**Inter-VLAN Routing:** Multilayer switch (Layer 3) routes between VLANs using SVI interfaces

**IP Helper Address:** Forwards broadcast traffic (DHCP) from clients to server across Layer 3 boundaries

**Trunk Ports:** Carry traffic for multiple VLANs between switches using 802.1Q tagging

**SVI (Switched Virtual Interface):** Logical interface representing a VLAN - serves as default gateway for that VLAN

**DHCP Pools:** Each VLAN needs its own pool with matching gateway and subnet mask for that VLAN's network