# Hospital Network VLAN Configuration Lab

## VLAN Assignments Table

| VLAN Name | VLAN # | Network/Mask | Default Gateway |
|-----------|--------|--------------|-----------------|
| West Clinic | 100 | 192.168.10.0/24 | 192.168.10.1 |
| West Admin | 110 | 192.168.11.0/24 | 192.168.11.1 |
| Central Clinic | 200 | 192.168.20.0/24 | 192.168.20.1 |
| Central Admin | 210 | 192.168.21.0/24 | 192.168.21.1 |
| East Clinic | 300 | 192.168.30.0/24 | 192.168.30.1 |
| East Admin | 310 | 192.168.31.0/24 | 192.168.31.1 |

---

## West Distribution Area

<details>
<summary><b>West-MLS Configuration</b></summary>

* enable
* configure terminal
* hostname West-MLS
* ip routing
* vlan 100
*  name West-Clinic
* vlan 110
*  name West-Admin
* interface vlan 100
*  ip address 192.168.10.1 255.255.255.0
*  no shutdown
* interface vlan 110
*  ip address 192.168.11.1 255.255.255.0
*  no shutdown
* interface range g1/0/1-2
*  switchport trunk encapsulation dot1q
*  switchport mode trunk
* exit
* copy run start


</details>

<details>
<summary><b>North-West-Wing-Switch Configuration</b></summary>

* enable
* configure terminal
* hostname North-West-Wing-SW
* vlan 100
*  name West-Clinic
* vlan 110
*  name West-Admin
* interface f0/1
*  switchport mode access
*  switchport access vlan 100
* interface f0/2
*  switchport mode access
*  switchport access vlan 110
* interface g0/1
*  switchport mode trunk
* exit
* copy run start


</details>

<details>
<summary><b>South-West-Wing-Switch Configuration</b></summary>

* enable
* configure terminal
* hostname South-West-Wing-SW
* vlan 100
*  name West-Clinic
* vlan 110
*  name West-Admin
* interface f0/1
*  switchport mode access
*  switchport access vlan 100
* interface f0/2
*  switchport mode access
*  switchport access vlan 110
* interface g0/1
*  switchport mode trunk
* exit
* copy run start


</details>

<details>
<summary><b>West PC IP Configuration</b></summary>

**North-West-Wing PCs:**
- West-Clinic PC: `192.168.10.10 / 255.255.255.0 / GW 192.168.10.1`
- West-Admin PC: `192.168.11.10 / 255.255.255.0 / GW 192.168.11.1`

**South-West-Wing PCs:**
- West-Clinic PC: `192.168.10.20 / 255.255.255.0 / GW 192.168.10.1`
- West-Admin PC: `192.168.11.20 / 255.255.255.0 / GW 192.168.11.1`

</details>

---

## Central Distribution Area

<details>
<summary><b>Central-MLS Configuration</b></summary>

* enable
* configure terminal
* hostname Central-MLS
* ip routing
* vlan 200
*  name Central-Clinic
* vlan 210
*  name Central-Admin
* interface vlan 200
*  ip address 192.168.20.1 255.255.255.0
*  no shutdown
* interface vlan 210
*  ip address 192.168.21.1 255.255.255.0
*  no shutdown
* interface range g1/0/1-2
*  switchport trunk encapsulation dot1q
*  switchport mode trunk
* exit
* copy run start


</details>

<details>
<summary><b>North-Central-Wing-Switch Configuration</b></summary>

* enable
* configure terminal
* hostname North-Central-Wing-SW
* vlan 200
*  name Central-Clinic
* vlan 210
*  name Central-Admin
* interface f0/1
*  switchport mode access
*  switchport access vlan 200
* interface f0/2
*  switchport mode access
*  switchport access vlan 210
* interface g0/1
*  switchport mode trunk
* exit
* copy run start


</details>

<details>
<summary><b>South-Central-Wing-Switch Configuration</b></summary>

* enable
* configure terminal
* hostname South-Central-Wing-SW
* vlan 200
*  name Central-Clinic
* vlan 210
*  name Central-Admin
* interface f0/1
*  switchport mode access
*  switchport access vlan 200
* interface f0/2
*  switchport mode access
*  switchport access vlan 210
* interface g0/1
*  switchport mode trunk
* exit
* copy run start


</details>

<details>
<summary><b>Central PC IP Configuration</b></summary>

**North-Central-Wing PCs:**
- Central-Clinic PC: `192.168.20.10 / 255.255.255.0 / GW 192.168.20.1`
- Central-Admin PC: `192.168.21.10 / 255.255.255.0 / GW 192.168.21.1`

**South-Central-Wing PCs:**
- Central-Clinic PC: `192.168.20.20 / 255.255.255.0 / GW 192.168.20.1`
- Central-Admin PC: `192.168.21.20 / 255.255.255.0 / GW 192.168.21.1`

</details>

---

## East Distribution Area

<details>
<summary><b>East-MLS Configuration</b></summary>

* enable
* configure terminal
* hostname East-MLS
* ip routing
* vlan 300
*  name East-Clinic
* vlan 310
*  name East-Admin
* interface vlan 300
*  ip address 192.168.30.1 255.255.255.0
*  no shutdown
* interface vlan 310
*  ip address 192.168.31.1 255.255.255.0
*  no shutdown
* interface range g1/0/1-2
*  switchport trunk encapsulation dot1q
*  switchport mode trunk
* exit
* copy run start


</details>

<details>
<summary><b>North-East-Wing-Switch Configuration</b></summary>

* enable
* configure terminal
* hostname North-East-Wing-SW
* vlan 300
*  name East-Clinic
* vlan 310
*  name East-Admin
* interface f0/1
*  switchport mode access
*  switchport access vlan 300
* interface f0/2
*  switchport mode access
*  switchport access vlan 310
* interface g0/1
*  switchport mode trunk
* exit
* copy run start


</details>

<details>
<summary><b>South-East-Wing-Switch Configuration</b></summary>

* enable
* configure terminal
* hostname South-East-Wing-SW
* vlan 300
*  name East-Clinic
* vlan 310
*  name East-Admin
* interface f0/1
*  switchport mode access
*  switchport access vlan 300
* interface f0/2
*  switchport mode access
*  switchport access vlan 310
* interface g0/1
*  switchport mode trunk
* exit
* copy run start


</details>

<details>
<summary><b>East PC IP Configuration</b></summary>

**North-East-Wing PCs:**
- East-Clinic PC: `192.168.30.10 / 255.255.255.0 / GW 192.168.30.1`
- East-Admin PC: `192.168.31.10 / 255.255.255.0 / GW 192.168.31.1`

**South-East-Wing PCs:**
- East-Clinic PC: `192.168.30.20 / 255.255.255.0 / GW 192.168.30.1`
- East-Admin PC: `192.168.31.20 / 255.255.255.0 / GW 192.168.31.1`

</details>

---

## Physical Connections

<details>
<summary><b>Cable Connection Map</b></summary>

**Cable Type:** Copper Straight-Through for all connections

### West Distribution
- `West-MLS Gi1/0/1` → `North-West-Wing-SW Gi0/1` (trunk)
- `West-MLS Gi1/0/2` → `South-West-Wing-SW Gi0/1` (trunk)
- `North-West-Wing-SW Fa0/1` → `West-Clinic PC`
- `North-West-Wing-SW Fa0/2` → `West-Admin PC`
- `South-West-Wing-SW Fa0/1` → `West-Clinic PC`
- `South-West-Wing-SW Fa0/2` → `West-Admin PC`

### Central Distribution
- `Central-MLS Gi1/0/1` → `North-Central-Wing-SW Gi0/1` (trunk)
- `Central-MLS Gi1/0/2` → `South-Central-Wing-SW Gi0/1` (trunk)
- `North-Central-Wing-SW Fa0/1` → `Central-Clinic PC`
- `North-Central-Wing-SW Fa0/2` → `Central-Admin PC`
- `South-Central-Wing-SW Fa0/1` → `Central-Clinic PC`
- `South-Central-Wing-SW Fa0/2` → `Central-Admin PC`

### East Distribution
- `East-MLS Gi1/0/1` → `North-East-Wing-SW Gi0/1` (trunk)
- `East-MLS Gi1/0/2` → `South-East-Wing-SW Gi0/1` (trunk)
- `North-East-Wing-SW Fa0/1` → `East-Clinic PC`
- `North-East-Wing-SW Fa0/2` → `East-Admin PC`
- `South-East-Wing-SW Fa0/1` → `East-Clinic PC`
- `South-East-Wing-SW Fa0/2` → `East-Admin PC`

</details>

---

## Verification & Testing

<details>
<summary><b>Testing Inter-VLAN Routing</b></summary>

**Test 1: Ping within same distribution area (different VLANs)**
```
From North-West Clinic PC (192.168.10.10)
ping 192.168.11.10
```
Should succeed - tests inter-VLAN routing on West-MLS

**Test 2: Ping across distribution areas**
```
From North-West Clinic PC (192.168.10.10)
ping 192.168.20.10
```
Should fail initially (no routing between distribution areas yet)

**Deliverable:** Screenshot of successful ping from Clinic PC on North wing to Admin PC on South wing (same distribution area)

</details>

<details>
<summary><b>Useful Cisco Commands</b></summary>

**Verification Commands:**
- `show vlan brief` - Display VLAN configuration
- `show interfaces trunk` - Display trunk ports and allowed VLANs
- `show ip interface brief` - Display interface IP addresses
- `show run` - Display running configuration
- `show ip route` - Display routing table

**Troubleshooting:**
- `no shutdown` - Enable an interface
- `do show run` - Show config from config mode
- `copy run start` - Save configuration

**Delete/Modify:**
- Add `no` before any command to remove it
- Example: `no switchport access vlan 100`

</details>

---

## Notes & Troubleshooting

<details>
<summary><b>Common Issues & Solutions</b></summary>

**Issue:** Trunk not forming
- **Solution:** Verify `switchport trunk encapsulation dot1q` is set before `switchport mode trunk`

**Issue:** Cannot ping between VLANs
- **Solution:** Check that `ip routing` is enabled on MLS and VLAN interfaces are `no shutdown`

**Issue:** Configuration lost after reboot
- **Solution:** Always run `copy run start` after making changes

**Issue:** PC cannot ping default gateway
- **Solution:** Verify VLAN assignment on access port matches PC's VLAN and that VLAN interface is up

</details>