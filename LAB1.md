# SEC350 Lab 01 - Tech Journal

## Network Topology
```
Internet
    |
[10.0.17.2 - SEC350 Gateway]
    |
    |--- 10.0.17.29/24 [RW01] (Road Warrior)
    |
    |--- 10.0.17.129/24 [FW01-WAN]
            |
            |--- 172.16.50.2/29 [FW01-DMZ]
            |       |
            |       |--- 172.16.50.3/29 [WEB01]
            |       |--- 172.16.50.5/29 [LOG01]
            |
            |--- 172.16.150.2/24 [FW01-LAN]
```
<img width="1689" height="62" alt="Screenshot 2026-01-28 160855" src="https://github.com/user-attachments/assets/d4caa678-a460-4bbd-bb30-c13701a64754" />
<img width="1689" height="19" alt="Screenshot 2026-01-28 160934" src="https://github.com/user-attachments/assets/880bce23-5f5d-4a94-b854-461a6cd99ca1" />


---

## RW01 Configuration

<details>
<summary>Initial Setup & User Configuration</summary>

**Default credentials**: `champuser` / `Ch@mpl@1n!25`

```bash
sudo adduser emilie
sudo usermod -aG sudo emilie
su emilie
sudo hostnamectl set-hostname rw01-emilie
```

Exit and log back in to verify hostname change.

</details>

<details>
<summary>Network Configuration</summary>
<img width="626" height="487" alt="a" src="https://github.com/user-attachments/assets/9973a3ff-db90-4740-82de-74bd384c7f2d" />

**Network settings**:
- IP: `10.0.17.29`
- Netmask: `255.255.255.0`
- Gateway: `10.0.17.2`
- DNS: `10.0.17.2`

Configure static IP via network settings GUI or nmtui.

**Deliverable 1**: Browse to champlain.edu from RW01 to verify internet connectivity.

</details>

---

## FW01 Configuration

<details>
<summary>Hardware Setup in Proxmox</summary>

**Interface Assignment**:
- `net0` → WAN (SEC350-WAN)
- `net1` → DMZ (SEC350-DMZ)
- `net2` → LAN (SEC350-LAN)

</details>

<details>
<summary>Initial Setup & Hostname</summary>

**Default credentials**: `vyos` / `Ch@mpl@1n!25`

```bash
configure
set system host-name fw01-emilie
commit
save
exit
```

Log out and back in to verify hostname.

</details>

<details>
<summary>Interface Configuration</summary>

Check existing interfaces:
```bash
configure
show interfaces
```

Remove any DHCP configurations if present:
```bash
delete interfaces ethernet eth0 address dhcp
delete interfaces ethernet eth1 address dhcp
delete interfaces ethernet eth2 address dhcp
```

Assign IP addresses and descriptions:
```bash
set interfaces ethernet eth0 address 10.0.17.129/24
set interfaces ethernet eth0 description SEC350-WAN

set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth1 description SEC350-DMZ

set interfaces ethernet eth2 address 172.16.150.2/24
set interfaces ethernet eth2 description SEC350-LAN

commit
save
```

Verify configuration:
```bash
show interfaces
```

Output should show:
```
eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    address: 10.0.17.129/24
    description: SEC350-WAN
    
eth1: <BROADCAST,MULTICAST,UP,LOWER_UP>
    address: 172.16.50.2/29
    description: SEC350-DMZ
    
eth2: <BROADCAST,MULTICAST,UP,LOWER_UP>
    address: 172.16.150.2/24
    description: SEC350-LAN
```

</details>

<details>
<summary>Gateway and DNS</summary>

Set default gateway and system nameserver:
```bash
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
```

Test connectivity:
```bash
ping google.com
```

**Deliverable 2**: Successfully ping google.com from FW01.

</details>

<details>
<summary>NAT Configuration</summary>

Configure source NAT for DMZ network:
```bash
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```

Verify NAT rules:
```bash
show nat source
```

</details>

<details>
<summary>DNS Forwarding</summary>

Configure DNS forwarding for DMZ and LAN:
```bash
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding name-server 10.0.17.2
commit
save
```

Verify DNS forwarding:
```bash
show service dns forwarding
```

</details>

---

## WEB01 Configuration

<details>
<summary>User & Hostname Setup</summary>

**Default credentials**: `champuser` / `Ch@mpl@1n!25`

```bash
sudo useradd emilie
sudo passwd emilie
sudo usermod -aG wheel emilie
su emilie
sudo hostnamectl set-hostname web01-emilie
```

Exit and log back in to see hostname change.

</details>

<details>
<summary>Network Configuration</summary>

```bash
sudo nmtui
```

**Settings**:
- IP: `172.16.50.3/29`
- Gateway: `172.16.50.2`
- DNS: `172.16.50.2`
- Enable "Automatically connect"

Verify configuration:
```bash
ip addr show
ping 172.16.50.2
```

Test connectivity (should work with NAT configured):
```bash
ping 8.8.8.8
```

**Deliverable 3**: Ping 8.8.8.8 successfully, but DNS lookup fails before DNS forwarding is configured:
```bash
[emilie@web01-emilie ~]$ ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=115 time=14.2 ms
^C

[emilie@web01-emilie ~]$ ping google.com
ping: google.com: Name or service not known
```

After DNS forwarding configured on FW01:
```bash
ping google.com
```

**Deliverable 4**: DNS resolution working:
```bash
[emilie@web01-emilie ~]$ ping google.com
PING google.com (142.250.80.46) 56(84) bytes of data.
64 bytes from lga34s32-in-f14.1e100.net (142.250.80.46): icmp_seq=1 ttl=115 time=13.8 ms
^C
```

</details>

<details>
<summary>HTTP Service Setup</summary>

Install and enable httpd:
```bash
sudo dnf install httpd -y
sudo systemctl enable --now httpd
sudo systemctl status httpd
```

Configure firewall:
```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

</details>

<details>
<summary>Rsyslog Client Configuration</summary>

Install rsyslog (if not present):
```bash
sudo dnf install rsyslog -y
```

Create syslog forwarding configuration:
```bash
sudo vi /etc/rsyslog.d/sec350.conf
```

Add this line:
```
user.notice @172.16.50.5
```

Restart rsyslog:
```bash
sudo systemctl restart rsyslog
sudo systemctl status rsyslog
```

Test log forwarding:
```bash
logger -t test "TESTFROMLOG01TOWEB01"
```

</details>

---

## LOG01 Configuration

<details>
<summary>User & Hostname Setup</summary>

**Default credentials**: `champuser` / `Ch@mpl@1n!25`

```bash
sudo useradd emilie
sudo passwd emilie
sudo usermod -aG wheel emilie
su emilie
sudo hostnamectl set-hostname log01-emilie
```

Exit and log back in to verify hostname.

</details>

<details>
<summary>Network Configuration</summary>

```bash
sudo nmtui
```

**Settings**:
- IP: `172.16.50.5/29`
- Gateway: `172.16.50.2`
- DNS: `172.16.50.2`
- Enable "Automatically connect"

Verify configuration and connectivity:
```bash
ip addr show
ping google.com
```

**Deliverable 5**: Network configuration and DNS working:
```bash
[emilie@log01-emilie ~]$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    inet 127.0.0.1/8 scope host lo
2: ens18: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    inet 172.16.50.5/29 brd 172.16.50.7 scope global noprefixroute ens18

[emilie@log01-emilie ~]$ ping google.com
PING google.com (142.250.80.46) 56(84) bytes of data.
64 bytes from lga34s32-in-f14.1e100.net (142.250.80.46): icmp_seq=1 ttl=115 time=14.1 ms
^C
```

</details>

<details>
<summary>Rsyslog Server Setup</summary>

Install rsyslog (if not present):
```bash
sudo dnf install rsyslog -y
```

Configure firewall for syslog ports:
```bash
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

Edit rsyslog configuration to enable UDP/TCP listeners:
```bash
sudo vi /etc/rsyslog.conf
```

Uncomment these lines:
```
# Provides UDP syslog reception
module(load="imudp")
input(type="imudp" port="514")

# Provides TCP syslog reception
module(load="imtcp")
input(type="imtcp" port="514")
```

Start and enable rsyslog:
```bash
sudo systemctl enable --now rsyslog
sudo systemctl status rsyslog
```

Verify rsyslog is listening on port 514:
```bash
ss -tunlp | grep 514
```

Output should show:
```
udp   UNCONN 0      0            0.0.0.0:514       0.0.0.0:*
tcp   LISTEN 0      25           0.0.0.0:514       0.0.0.0:*
```

Monitor incoming logs:
```bash
tail -f /var/log/messages
```

**Deliverable 7**: Verify test message received from WEB01:
```bash
[emilie@log01-emilie ~]$ tail -f /var/log/messages
Jan 23 14:32:15 web01-emilie test[2847]: TESTFROMLOG01TOWEB01
```

</details>

---

## RW01 Access Testing

<details>
<summary>Static Route to DMZ</summary>

Add static route to reach DMZ network:
```bash
sudo ip route add 172.16.50.0/29 via 10.0.17.129
```

Restart networking:
```bash
sudo systemctl restart NetworkManager
```

Verify route:
```bash
ip route
```

Test HTTP access to WEB01:
```bash
firefox http://172.16.50.3
```

**Deliverable 6**: RW01 can access WEB01 HTTP test page.
- Open browser on RW01
- Navigate to `http://172.16.50.3`
- Should see Apache/Rocky test page

</details>

<details>
<summary>SSH Chain Test</summary>

From RW01, SSH to WEB01, then from WEB01 SSH to LOG01:
```bash
[emilie@rw01-emilie ~]$ ssh emilie@172.16.50.3
emilie@172.16.50.3's password: 

[emilie@web01-emilie ~]$ ssh emilie@172.16.50.5
emilie@172.16.50.5's password: 

[emilie@log01-emilie ~]$
```

**Deliverable 8**: SSH chain shows nested connections (RW01 → WEB01 → LOG01):
```bash
[emilie@rw01-emilie ~]$ ssh emilie@172.16.50.3
Last login: Fri Jan 23 14:45:22 2026 from 10.0.17.29

[emilie@web01-emilie ~]$ ssh emilie@172.16.50.5
Last login: Fri Jan 23 14:46:15 2026 from 172.16.50.3

[emilie@log01-emilie ~]$ hostname
log01-emilie
```

</details>

---


## Key Commands Reference

### VyOS (FW01)
```bash
# Enter configuration mode
configure

# Set hostname
set system host-name fw01-emilie

# Configure interfaces
set interfaces ethernet eth0 address 10.0.17.129/24
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth1 description SEC350-DMZ
set interfaces ethernet eth2 address 172.16.150.2/24
set interfaces ethernet eth2 description SEC350-LAN

# Set gateway and DNS
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2

# Configure NAT
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade

# Configure DNS forwarding
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding name-server 10.0.17.2

# Apply and save
commit
save
exit
```

### Rocky Linux (WEB01/LOG01)
```bash
# User management
sudo useradd emilie
sudo passwd emilie
sudo usermod -aG wheel emilie

# Set hostname
sudo hostnamectl set-hostname <hostname>

# Network configuration
sudo nmtui

# Firewall management
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload

# Service management
sudo systemctl enable --now httpd
sudo systemctl enable --now rsyslog
```

### Rsyslog Configuration

**Server (/etc/rsyslog.conf)**:
```
module(load="imudp")
input(type="imudp" port="514")
module(load="imtcp")
input(type="imtcp" port="514")
```

**Client (/etc/rsyslog.d/sec350.conf)**:
```
user.notice @172.16.50.5
```

---

## Troubleshooting Notes

### Issue 1: WEB01 No Internet Access
**Symptoms**: Cannot ping 8.8.8.8 from WEB01
- **Cause**: Wrong gateway/DNS IP configured in nmtui
- **Resolution**: Rolled back WEB01 snapshot, reconfigured with correct gateway (172.16.50.2)

### Issue 2: WEB01 Still No Connectivity  
**Symptoms**: After gateway fix, still cannot reach internet
- **Cause**: Typo in NAT rule 10 on FW01
- **Resolution**: Verified NAT rule syntax with `show nat source`, corrected rule

### Issue 3: Persistent Connectivity Problems
**Symptoms**: DMZ hosts unable to route despite correct NAT
- **Root cause**: Interface assignment error - had eth1 as LAN and eth2 as DMZ (reversed)
- **Resolution**: Reconfigured FW01 interfaces to match lab topology:
  - eth0 = WAN
  - eth1 = DMZ  
  - eth2 = LAN

### Issue 4: DNS Not Working on WEB01
**Symptoms**: Can ping 8.8.8.8 but not google.com
- **Cause**: DNS forwarding not yet configured on FW01
- **Resolution**: Added DNS forwarding rules on FW01, waited ~60 seconds for propagation

### Issue 5: Rsyslog Messages Not Arriving
**Symptoms**: Test messages from WEB01 not appearing in LOG01 /var/log/messages
- **Verification**: Check firewall rules with `firewall-cmd --list-all`
- **Verification**: Confirm rsyslog listening with `ss -tunlp | grep 514`
- **Common causes**: 
  - Firewall not allowing 514/udp
  - Rsyslog not restarted after config change
  - Wrong IP in /etc/rsyslog.d/sec350.conf