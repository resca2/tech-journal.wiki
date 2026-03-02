# Lab 4.2: Network Firewalls

## Overview
Implementing zone-based firewalls on fw01 and fw-mgmt to control traffic between WAN, DMZ, LAN, and MGMT networks.

---

## Prerequisites

<details>
<summary>Pre-flight Checks</summary>

Before starting, verify:
- rw01 (10.0.17.29) can ping/browse web01 (172.16.50.2)
- wks01 (172.16.150.50) can browse web01 and wazuh
- web01 can ping wazuh (172.16.200.10)

</details>

---

## FW01 Configuration

<details>
<summary>Create Firewall Zones</summary>

```bash
configure
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eth2
commit
save
```

</details>

<details>
<summary>WAN ↔ DMZ Firewalls</summary>

### Create Firewalls
```bash
configure
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ default-log
set firewall ipv4 name DMZ-to-WAN default-log
commit
save
```

### Link to Zones
```bash
set firewall zone WAN from DMZ firewall name DMZ-to-WAN
set firewall zone DMZ from WAN firewall name WAN-to-DMZ
commit
save
```

### Test and Monitor Logs
```bash
# From rw01, try to ping web01 - should fail
ping 172.16.50.2

# On fw01, monitor firewall logs
tail -f /var/log/messages.1 | grep WAN
```

### Allow HTTP to web01
```bash
configure
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.2
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
commit
save
```

### Allow Established/Related Return Traffic
```bash
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established
set firewall ipv4 name DMZ-to-WAN rule 1 state related
commit
save
```

</details>

<details>
<summary>LAN ↔ DMZ Firewalls</summary>

### Create Firewalls
```bash
configure
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name LAN-to-DMZ default-log
set firewall ipv4 name DMZ-to-LAN default-log
commit
save
```

### Link to Zones
```bash
set firewall zone LAN from DMZ firewall name DMZ-to-LAN
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
commit
save
```

### Allow Wazuh Agent Traffic (DMZ → MGMT)
```bash
# Monitor for blocked traffic first
tail -f /var/log/messages.1 | grep DMZ-to-LAN

# Allow 1514/1515 TCP to Wazuh
configure
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
commit
save
```

### Allow Return Traffic
```bash
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
set firewall ipv4 name LAN-to-DMZ rule 1 state related
commit
save
```

### Allow HTTP from LAN to web01
```bash
set firewall ipv4 name LAN-to-DMZ rule 10 action accept
set firewall ipv4 name LAN-to-DMZ rule 10 destination address 172.16.50.2
set firewall ipv4 name LAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 10 protocol tcp
commit
save
```

### Allow SSH from mgmt01 to DMZ
```bash
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.0/29
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
commit
save
```

</details>

<details>
<summary>LAN ↔ WAN Firewalls</summary>

### Create Firewalls
```bash
configure
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name WAN-to-LAN default-log
commit
save
```

### Link to Zones
```bash
set firewall zone LAN from WAN firewall name WAN-to-LAN
set firewall zone WAN from LAN firewall name LAN-to-WAN
commit
save
```

### Allow All Outbound from LAN
```bash
set firewall ipv4 name LAN-to-WAN rule 1 action accept
commit
save
```

### Allow Established Return Traffic
```bash
set firewall ipv4 name WAN-to-LAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN rule 1 state established
set firewall ipv4 name WAN-to-LAN rule 1 state related
commit
save
```

</details>

---

## FW-MGMT Configuration

<details>
<summary>Create Firewall Zones</summary>
```bash
configure
set firewall zone LAN
set firewall zone MGMT
set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1
commit
save
```

</details>

<details>
<summary>LAN → MGMT Firewall</summary>

### Create Firewall
```bash
configure
set firewall ipv4 name LAN-to-MGMT default-action drop
set firewall ipv4 name LAN-to-MGMT default-log
commit
```

### Allow Wazuh Agent Connections (1514/1515)
```bash
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1514,1515
set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp
commit
```

### Allow HTTPS from mgmt01 to Wazuh Dashboard
```bash
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
commit
```

### Allow SSH from mgmt01 to Wazuh
```bash
set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 30 destination port 22
set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp
commit
```

### Link to Zone
```bash
set firewall zone MGMT from LAN firewall name LAN-to-MGMT
commit
save
```

</details>

<details>
<summary>MGMT → LAN Firewall</summary>

### Create Firewall
```bash
configure
set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name MGMT-to-LAN default-log
commit
```

### Allow Established/Related Traffic
```bash
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule 1 state established
set firewall ipv4 name MGMT-to-LAN rule 1 state related
commit
```

### Allow MGMT to LAN (Any Protocol)
```bash
set firewall ipv4 name MGMT-to-LAN rule 10 action accept
set firewall ipv4 name MGMT-to-LAN rule 10 destination address 172.16.150.0/24
commit
```

### Allow MGMT to DMZ (Any Protocol)
```bash
set firewall ipv4 name MGMT-to-LAN rule 20 action accept
set firewall ipv4 name MGMT-to-LAN rule 20 destination address 172.16.50.0/29
commit
```

### Link to Zone
```bash
set firewall zone LAN from MGMT firewall name MGMT-to-LAN
commit
save
```

</details>

<details>
<summary>Configure DNS Forwarding on fw-mgmt</summary>

If DNS doesn't work from MGMT network:
```bash
configure
set system name-server 172.16.150.2
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
commit
save
```

Test DNS resolution:
```bash
nslookup champlain.edu
```

</details>

---

## Additional Week 4 Topics

<details>
<summary>Updating VyOS</summary>

### Check Current Version
```bash
show version
```

### Update System Image
```bash
add system image <URL-to-VyOS-image>
# or
add system image /path/to/vyos-image.iso
```

### Reboot into New Version
```bash
reboot
# Select new version from boot menu
```

### Verify Update
```bash
show version
```

### Remove Old Image (Optional)
```bash
delete system image <old-version>
```

</details>

<details>
<summary>Configuring RIP (From Lab 3)</summary>

### On fw01 (Advertise DMZ to LAN)
```bash
configure
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
commit
save
```

### On fw-mgmt (Advertise MGMT to LAN)
```bash
configure
set protocols rip interface eth0
set protocols rip network 172.16.200.0/28
commit
save
```

### Verify RIP
```bash
show ip rip
show ip route
```

**Purpose:** Allows fw01 and fw-mgmt to dynamically learn each other's networks without static routes or double NAT.

</details>

<details>
<summary>Debugging Firewall Blocks</summary>

### Monitor All Firewall Logs
```bash
tail -f /var/log/messages.1
```

### Filter by Specific Firewall
```bash
tail -f /var/log/messages.1 | grep WAN-to-DMZ
tail -f /var/log/messages.1 | grep LAN-to-MGMT
```

### Key Log Elements
- **Source IP (SRC)**: Where traffic originated
- **Destination IP (DST)**: Where traffic is going
- **Protocol (PROTO)**: TCP, UDP, ICMP
- **Destination Port (DPT)**: Service being accessed
- **Source Port (SPT)**: Return traffic indicator
- **Rule name**: Which firewall dropped it

### Problem encountered
```
[LAN-to-MGMT-default-D] SRC=172.16.150.10 DST=172.16.200.10 PROTO=TCP DPT=443
```
- Traffic from mgmt01 (150.10) to Wazuh (200.10)
- Trying to reach port 443 (HTTPS)
- Blocked by LAN-to-MGMT default drop
- **Solution**: Add rule 20 allowing 443/tcp

</details>

<details>
<summary>Exporting VyOS Configurations</summary>

### Full Configuration Export
```bash
show configuration commands
```

### Filtered Export (Recommended)
```bash
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
```

### Save to File (from operational mode)
```bash
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" > /config/fw01-config.txt
```

### Copy to Remote System
```bash
# From fw01/fw-mgmt
scp /config/fw01-config.txt user@mgmt01:/home/user/

# Or copy/paste from terminal
```

### Export Specific Sections
```bash
# Just firewall rules
show firewall

# Just zones
show zone

# Just NAT rules
show nat
```

</details>

---

## Verification Commands

<details>
<summary>Useful Show Commands</summary>
```bash
# View all zones and their interfaces
show firewall zone

# View specific firewall rules
show firewall ipv4 name WAN-to-DMZ
show firewall ipv4 name LAN-to-MGMT

# View NAT rules
show nat source rules

# View routing table
show ip route

# View RIP status
show ip rip

# View DNS forwarding
show service dns forwarding

# Test connectivity
ping <ip-address>
traceroute <ip-address>
```

</details>

---

## Common Issues & Solutions

<details>
<summary>Troubleshooting Guide</summary>

### Issue: Connection Times Out
1. Check if zones are linked to firewalls: `show zone`
2. Monitor logs: `tail -f /var/log/messages.1 | grep <firewall-name>`
3. Verify source/destination IPs in rules
4. Check for return traffic blocks (need established/related)

### Issue: DNS Not Working
1. Verify name-server: `show system name-server`
2. Check DNS forwarding: `show dns forwarding`
3. Ensure allow-from includes client subnet
4. Test from firewall: `nslookup google.com`

### Issue: Wazuh Dashboard Not Loading
1. Check LAN-to-MGMT rule 20 (port 443)
2. Verify MGMT-to-LAN rule 1 (established)
3. Check zones are properly linked
4. Test with curl: `curl -k https://172.16.200.10`

### Issue: Forgot to Commit/Save
- Changes not applied: `commit`
- Changes lost after reboot: `save`

</details>

---

## Key Concepts

<details>
<summary>Zone-Based Firewall Logic</summary>

### Directional Naming
- **WAN-to-DMZ**: Traffic flowing FROM WAN TO DMZ
- **DMZ-to-WAN**: Traffic flowing FROM DMZ TO WAN

### Rule Priority
- Rules processed in numerical order (1, 10, 20...)
- First match wins
- Default action applied if no match

### Established/Related
- **Rule 1**: Always allow established/related connections
- Allows return traffic for connections initiated in opposite direction
- Essential for bidirectional communication

### Default Deny
- `default-action drop`: Block everything not explicitly allowed
- `default-log`: Log all dropped traffic for debugging
- Security best practice: deny by default, allow by exception

</details>

---

## Reflection

This week covered advanced network segmentation using zone-based firewalls. Key takeaways:

1. **Zone-based firewalls** provide granular control over inter-network traffic
2. **Stateful inspection** (established/related) is critical for bidirectional flows
3. **Logging** is essential for troubleshooting firewall blocks
4. **Default deny** posture requires careful planning of allowed traffic
5. **RIP** simplifies routing in multi-firewall environments

Related resources:
- [VyOS Firewall Documentation](https://docs.vyos.io/en/latest/configuration/firewall/index.html)
- [Zone-Based Firewall Concepts](https://en.wikipedia.org/wiki/Zone-based_firewall)
- [Stateful Firewall Operation](https://en.wikipedia.org/wiki/Stateful_firewall)