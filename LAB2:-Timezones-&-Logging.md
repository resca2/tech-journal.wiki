# SEC350 Tech Journal - Lab 2: Timezones & Logging
## Network Topology
```
Internet
    |
[10.0.17.2 - SEC350 Gateway]
    |
    |--- 10.0.17.29/24 [RW01] (Road Warrior)
    |
    |--- 10.0.17.129/24 [FW01-WAN/eth0]
            |
            |--- 172.16.50.2/29 [FW01-DMZ/eth1]
            |       |
            |       |--- 172.16.50.3/29 [WEB01]
            |       |--- 172.16.50.5/29 [LOG01]
            |
            |--- 172.16.150.2/24 [FW01-LAN/eth2]
                    |
                    |--- 172.16.150.10/24 [MGMT01]

Key Services:
- RW01: Static route to DMZ (172.16.50.0/29) via 10.0.17.129
- FW01: NAT (DMZ→WAN rule 10, LAN→WAN rule 20), DNS forwarding
- WEB01: Apache httpd server, rsyslog client (forwards auth logs)
- LOG01: Centralized rsyslog server (receives logs from all systems)
- MGMT01: Chrome Remote Desktop for remote management
- All systems forward logs to LOG01 (172.16.50.5:514 UDP)
```
## High Precision Timestamps

### Ubuntu/Xubuntu (rw01, mgmt01)

**Enable high precision timestamps:**

Edit the rsyslog configuration:
```bash
sudo nano /etc/rsyslog.conf
```

Comment out this line:
```
#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
```

Restart rsyslog:
```bash
sudo systemctl restart rsyslog
```

Test:
```bash
logger "Test high precision timestamp"
tail /var/log/messages
```

Result: Timestamps now show with timezone offset (e.g., `2025-01-28T14:30:15.123456-05:00`)

---

### Rocky Linux (web01, log01)

**Enable high precision timestamps:**

Edit the rsyslog configuration:
```bash
sudo nano /etc/rsyslog.conf
```

Comment out this line (or similar):
```
#module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")
```

Restart rsyslog:
```bash
sudo systemctl restart rsyslog
```

Test:
```bash
logger "Test high precision timestamp"
tail /var/log/messages
```

---

### VyOS (fw01)

VyOS logs with timezone (UTC) by default. No configuration changes needed.

---

## VyOS Configuration

### Change VyOS Password
```bash
configure
set system login user vyos authentication plaintext-password
commit
save
exit
```

### Forward Authentication Events to Remote Syslog Server

**Configuration:**
```bash
configure
set system syslog host 172.16.50.5 facility authpriv level info
commit
save
exit
```

**Verify configuration:**
```bash
show system syslog
```

---

## SSH Key-Based Authentication

### Setup from mgmt01 to web01/log01

**On mgmt01, generate SSH key:**
```bash
ssh-keygen -t ed25519
```

**Copy key to web01:**
```bash
ssh-copy-id yourname@172.16.50.3
```

**Copy key to log01:**
```bash
ssh-copy-id yourname@172.16.50.5
```

**Test passwordless login:**
```bash
ssh yourname@172.16.50.3
ssh yourname@172.16.50.5
```

---

## Rsyslog Configuration

### Rsyslog Client - Forward Authentication Events

**On web01 (172.16.50.3):**

Edit client configuration:
```bash
sudo nano /etc/rsyslog.d/sec350.conf
```

Add both lines:
```
*.notice @172.16.50.5:514
authpriv.* @172.16.50.5:514
```

Restart rsyslog:
```bash
sudo systemctl restart rsyslog
```

---

### Rsyslog Server - Centralized Logging

**On log01 (172.16.50.5):**

**Step 1: Re-comment UDP/TCP listeners in main config**

Edit main configuration:
```bash
sudo nano /etc/rsyslog.conf
```

Re-add `#` to these lines:
```
#module(load="imudp")
#input(type="imudp" port="514")

#module(load="imtcp")
#input(type="imtcp" port="514")
```

**Step 2: Download drop-in configuration file**
```bash
cd /etc/rsyslog.d
sudo curl -o 03-sec350.conf https://raw.githubusercontent.com/gmcyber/sec350/main/labs/logging/03-sec350.conf
```

Or using wget:
```bash
sudo wget -O 03-sec350.conf https://raw.githubusercontent.com/gmcyber/sec350/main/labs/logging/03-sec350.conf
```

**Step 3: Configure firewall**
```bash
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload
```

**Step 4: Restart rsyslog**
```bash
sudo systemctl restart rsyslog
```

**Step 5: Verify listening ports**
```bash
sudo ss -uln | grep 514
sudo ss -tln | grep 514
```

---

### Log Organization Structure

The drop-in configuration (03-sec350.conf) creates dynamic log files:

**Directory structure:**
```
/var/log/remote-syslog/
└── HOSTNAME/
    └── YYYY-MM-DD/
        └── PROGRAM.log
```

**Example:**
```
/var/log/remote-syslog/
├── web01-yourname/
│   └── 2025-01-28/
│       ├── sshd.log
│       └── logger.log
└── fw01-yourname/
    └── 2025-01-28/
        └── sshd.log
```

**View log structure:**
```bash
sudo tree /var/log/remote-syslog
```

---

## Testing

### Test Centralized Logging

**From web01:**
```bash
logger "Test message from web01"
```

**On log01:**
```bash
sudo tail -f /var/log/messages
sudo tree /var/log/remote-syslog
```

### Test Authentication Logging

**From rw01, SSH to web01 with wrong credentials:**
```bash
ssh fakeuser@172.16.50.3
```

**On log01, check authentication logs:**
```bash
sudo tail /var/log/remote-syslog/web01-yourname/$(date +%Y-%m-%d)/sshd.log
```

---

## Network Configuration Summary

### Networks
- **WAN:** 10.0.17.0/24
  - RW01: 10.0.17.29
  - FW01-eth0: 10.0.17.129
  
- **DMZ:** 172.16.50.0/29
  - FW01-eth1: 172.16.50.2
  - Web01: 172.16.50.3
  - Log01: 172.16.50.5

- **LAN:** 172.16.150.0/24
  - FW01-eth2: 172.16.150.2
  - Mgmt01: 172.16.150.10

### NAT Rules on FW01
```bash
# Rule 10: DMZ to WAN
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade

# Rule 20: LAN to WAN
set nat source rule 20 description "LAN to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade
```

### DNS Forwarding on FW01
```bash
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
```

---

## Reflections

### Challenges Encountered
- Rocky Linux uses different rsyslog configuration syntax than Ubuntu
- Firewall rules required for rsyslog server (UDP/TCP 514)
- Directory permissions for /var/log/remote-syslog
- Testing log forwarding requires checking multiple systems

### Solutions
- Used `grep` to find correct configuration lines in Rocky Linux
- Added permanent firewall rules with `firewall-cmd`
- Verified connectivity with `ss -uln` and `ss -tln`
- Used `tail -f` for real-time log monitoring during testing

### Key Takeaways
- High precision timestamps critical for cross-system log correlation
- Centralized logging simplifies security monitoring
- SSH key-based authentication improves security and convenience
- Dynamic log file organization (by hostname/date/program) improves log management