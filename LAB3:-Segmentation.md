# Lab 03: Network Segmentation

## Network Topology
```
┌─────────────────────────────────────────────────────────────────┐
│                         INTERNET                                 │
│                            ↕                                     │
│                       10.0.17.2                                  │
│                    (SEC350 Gateway)                              │
└─────────────────────────────────────────────────────────────────┘
                             ↕
┌─────────────────────────────────────────────────────────────────┐
│                      WAN (10.0.17.0/24)                          │
│                                                                   │
│  ┌──────────────────┐              ┌──────────────────┐         │
│  │   rw01-emilie    │              │   fw01-emilie    │         │
│  │  (Workstation)   │              │ (Network Device) │         │
│  │   10.0.17.29     │              │   10.0.17.129    │         │
│  └──────────────────┘              └────────┬─────────┘         │
└──────────────────────────────────────────────┼───────────────────┘
                                               ↓
        ┌──────────────────────────────────────┼───────────────────────────┐
        │                                      ↓                           │
        │  DMZ (172.16.50.0/29)          LAN (172.16.150.0/24)            │
        │                                                                  │
        │  ┌────────────────┐            ┌──────────────────┐            │
        │  │  web01-emilie  │            │  fw01-emilie     │            │
        │  │    (Server)    │            │ (Network Device) │            │
        │  │  172.16.50.3   │            │  172.16.150.2    │            │
        │  └────────────────┘            └────────┬─────────┘            │
        │                                         ↓                       │
        │                          ┌──────────────┼────────────┐         │
        │                          │              ↓            │         │
        │                   ┌──────────────┐  ┌──────────────┐│         │
        │                   │ wks01-emilie │  │fw-mgmt-emilie││         │
        │                   │(Workstation) │  │   (Network   ││         │
        │                   │172.16.150.50 │  │   Device)    ││         │
        │                   └──────────────┘  │172.16.150.3  ││         │
        │                                     └──────┬───────┘│         │
        └──────────────────────────────────────────┼─────────┴─────────┘
                                                    ↓
                              ┌─────────────────────────────────────┐
                              │     MGMT (172.16.200.0/28)          │
                              │                                     │
                              │  ┌──────────────────┐              │
                              │  │ fw-mgmt-emilie   │              │
                              │  │ (Network Device) │              │
                              │  │  172.16.200.2    │              │
                              │  └────────┬─────────┘              │
                              │           ↓                        │
                              │  ┌────────────────┐  ┌──────────────┐
                              │  │ wazuh-emilie   │  │mgmt02-emilie │
                              │  │    (Server)    │  │(Workstation) │
                              │  │ 172.16.200.10  │  │172.16.200.11 │
                              │  └────────────────┘  └──────────────┘
                              └─────────────────────────────────────┘

LEGEND:
├─ Network Devices: fw01, fw-mgmt (routers/firewalls)
├─ Servers: web01, wazuh
└─ Workstations: rw01, wks01, mgmt02
```

---

## Lab Overview

In Lab 03, I segmented the network by adding a management firewall (fw-mgmt) and created a new MGMT network. This separates administrative systems from production networks. I also replaced log01 with wazuh on the MGMT network and configured RIP routing between fw01 and fw-mgmt.

---

<details>
<summary><b>Step 1: Configure WKS01</b></summary>

### Windows Client Setup
- **Network**: SEC-350-LAN
- **IP**: 172.16.150.50/24
- **Gateway**: 172.16.150.2
- **DNS**: 172.16.150.2
- **Hostname**: wks01-emilie

Created a named user and added to local administrators group through Computer Management. Accessed through settings, then network and sharing center. Shown below.
<img width="1214" height="870" alt="tech1" src="https://github.com/user-attachments/assets/f5cf2b36-65f3-4dba-817e-d21e9c7f9d00" />

To add a user in windows, use following commands:
<img width="671" height="292" alt="tech2" src="https://github.com/user-attachments/assets/d93f5d11-64c2-42df-af35-2cab29da8fca" />

</details>



---

<details>
<summary><b>Step 2: Update fw01 - Add MGMT NAT Rule</b></summary>

### NAT Rule 30 for MGMT Network
```bash
configure
set nat source rule 30 description "NAT FROM MGMT to WAN"
set nat source rule 30 outbound-interface name eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
commit
save
```

This allows the MGMT network to access the internet through fw01.

</details>

---

<details>
<summary><b>Step 3: Configure fw-mgmt</b></summary>

### Management Firewall Configuration

**Interfaces:**
- eth0 (LAN): 172.16.150.3/24
- eth1 (MGMT): 172.16.200.2/28
```bash
configure
set system host-name fw-mgmt-emilie

# Configure interfaces
set interfaces ethernet eth0 description "SEC350-LAN"
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth1 description "SEC350-MGMT"
set interfaces ethernet eth1 address 172.16.200.2/28

# Set gateway and DNS
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 172.16.150.2

# Configure DNS forwarding
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28

commit
save

<img width="1140" height="687" alt="tech3" src="https://github.com/user-attachments/assets/91c6506a-9921-4acc-baff-e04e0fc2cf67" />

```

**Important Note:** Use `set protocols static route 0.0.0.0/0 next-hop` for gateway configuration, not `set system gateway-address`. This matches the syntax from Lab 01.

</details>

---

<details>
<summary><b>Step 4: Configure mgmt02</b></summary>

### Windows Management Server Setup
- **Network**: SEC-350-MGMT
- **IP**: 172.16.200.11/28
- **Gateway**: 172.16.200.2
- **DNS**: 172.16.200.2
- **Hostname**: mgmt02-emilie

Added named administrative user through Computer Management.

</details>

---

<details>
<summary><b>Step 5: Configure RIP Routing</b></summary>

### RIP on fw01
```bash
configure
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
commit
save
```

### RIP on fw-mgmt
```bash
configure
set protocols rip interface eth0
set protocols rip network 172.16.200.0/28
commit
save
```

**Why RIP?** Instead of double NAT (MGMT → LAN → WAN), RIP allows fw01 and fw-mgmt to share routing information. This means:
- MGMT can reach WAN directly through fw01
- Better visibility for security monitoring
- Simpler routing topology

</details>

---

<details>
<summary><b>Step 7: Configure Wazuh Server</b></summary>

### Ubuntu Server on MGMT Network

**Network Configuration:**
- **IP**: 172.16.200.10/28
- **Gateway**: 172.16.200.2
- **DNS**: 172.16.200.2
- **Hostname**: wazuh-emilie

### Netplan Configuration

Edit `/etc/netplan/50-cloud-init.yaml`:
```yaml
network:
  version: 2
  ethernets:
    ens18:
      addresses:
        - 172.16.200.10/28
      routes:
        - to: default
          via: 172.16.200.2
      nameservers:
        addresses:
          - 172.16.200.2
```

Apply configuration:
```bash
sudo netplan apply
```

Created named sudoer account for administrative access.

</details>

---

<details>
<summary><b>Step 8: Clean Up Old Logging Configurations</b></summary>

### Remove log01 References

**On web01:**
```bash
sudo rm /etc/rsyslog.d/sec350.conf
sudo systemctl restart rsyslog
```

**On fw01:**
```bash
configure
delete system syslog host 172.16.50.5
commit
save
```

log01 has been decommissioned. Wazuh will handle centralized logging going forward using agents instead of rsyslog forwarding.

</details>

---

<details>
<summary><b>Firewall Configurations</b></summary>

### Export Commands

To export firewall configurations without system-specific details:
```bash
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
```

### fw01 Configuration
[Link to fw01-lab03-config.txt](your-github-link-here)

### fw-mgmt Configuration
[Link to fw-mgmt-lab03-config.txt](your-github-link-here)

</details>

---

<details>
<summary><b>Troubleshooting Notes</b></summary>

### Issues Encountered

**Problem:** mgmt02 can't reach internet
- **Check**: fw-mgmt gateway configuration
- **Solution**: Ensure `set protocols static route 0.0.0.0/0 next-hop 172.16.150.2` is configured

**Problem:** RIP routes not appearing
- **Check**: RIP interfaces on both firewalls
- **Solution**: Verify `show ip route` shows learned routes

**Problem:** DNS not resolving
- **Check**: DNS forwarding configuration
- **Solution**: Ensure `allow-from` includes correct subnet

</details>

---

## Key Takeaways

1. **Network Segmentation**: Separated management systems from production networks for better security
2. **RIP Routing**: Enables dynamic route sharing between firewalls without double NAT
3. **Netplan**: Ubuntu's network configuration tool - different from Rocky Linux's nmtui
4. **VyOS Syntax**: Use `protocols static route` for gateway, not `system gateway-address`
5. **Traffic Flow**: MGMT → fw-mgmt → LAN → fw01 → WAN → Internet (visible in traceroute)