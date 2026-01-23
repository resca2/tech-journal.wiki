# SEC350 - Lab 01 Tech Journal

## RW01 Configuration (Road Warrior)

<details>
<summary>Initial Setup</summary>

### User Account Creation
```bash
sudo adduser emilie
sudo usermod -aG sudo emilie
su emilie
sudo hostnamectl set-hostname rw01-emilie
```

### Network Configuration
- **IP:** 10.0.17.29
- **Netmask:** 255.255.255.0
- **Gateway:** 10.0.17.2
- **DNS:** 10.0.17.2

<img width="626" height="487" alt="a" src="https://github.com/user-attachments/assets/4db379bc-2c9a-470c-8dbb-0c4ef4ada1c4" />


</details>

---

## FW01 Configuration (VyOS Firewall)

<details>
<summary>Hardware & Interface Setup</summary>

### Interface Assignment
- **net0:** WAN
- **net1:** LAN  
- **net2:** DMZ

![Hardware Configuration]()

### Initial Configuration
```bash
configure
show interfaces
```

**Note:** Delete any existing DHCP connections before proceeding.

![Interface Check]()

</details>

<details>
<summary>IP Address Configuration</summary>

```bash
set interfaces ethernet eth0 address 10.0.17.129/24    # WAN
set interfaces ethernet eth1 address 172.16.150.2/24   # LAN
set interfaces ethernet eth2 address 172.16.50.2/29    # DMZ
commit
save
```

![Interface Configuration]()

### DNS Setup
```bash
set system name-server 10.0.17.2
commit
save
```

**DEL2:** Ping google.com

![Ping Test]()

</details>

<details>
<summary>NAT & DNS Forwarding</summary>

### NAT Configuration
```bash
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```

![NAT Configuration]()

### DNS Forwarding
```bash
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding name-server 10.0.17.2
commit
save
```

</details>

---

## WEB01 Configuration (DMZ Web Server)

<details>
<summary>Initial Setup</summary>

### User Account Creation
```bash
sudo useradd emilie
sudo passwd emilie
sudo usermod -aG wheel emilie
su emilie
sudo hostnamectl set-hostname web01-emilie
```

### Network Configuration
```bash
sudo nmtui
```
- **IP:** 172.16.50.3/29
- **Gateway:** 172.16.50.2
- **DNS:** 172.16.50.2

**DEL3:** Ping 8.8.8.8

![Connectivity Test]()

**DEL4:** Ping google.com (DNS working)

![DNS Test]()

</details>

<details>
<summary>HTTP Server Setup</summary>

### Install & Enable HTTPD
```bash
sudo dnf install httpd -y
sudo systemctl enable --now httpd
```

### Firewall Configuration
```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

</details>

<details>
<summary>Rsyslog Client Configuration</summary>

### Install & Configure
```bash
sudo dnf install rsyslog -y
sudo vi /etc/rsyslog.d/sec350.conf
```

Add the following line:
```
user.notice @172.16.50.5
```

```bash
sudo systemctl restart rsyslog
```

### Test Logging
```bash
logger -t test "TESTFROMLOG01TOWEB01"
```

</details>

---

## LOG01 Configuration (Syslog Server)

<details>
<summary>Initial Setup</summary>

### User Account Creation
```bash
sudo useradd emilie
sudo passwd emilie
sudo usermod -aG wheel emilie
sudo hostnamectl set-hostname log01-emilie
```

### Network Configuration
```bash
sudo nmtui
```
- **IP:** 172.16.50.5/29
- **Gateway:** 172.16.50.2
- **DNS:** 172.16.50.2

**DEL5:** IP configuration & DNS test

![Network Configuration]()

</details>

<details>
<summary>Rsyslog Server Configuration</summary>

### Install & Firewall Setup
```bash
sudo dnf install rsyslog -y
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload
```

### Enable Listening
```bash
sudo vi /etc/rsyslog.conf
```

Uncomment the following lines:
- `module(load="imudp")`
- `input(type="imudp" port="514")`
- `module(load="imtcp")`
- `input(type="imtcp" port="514")`

![Rsyslog Configuration]()

```bash
sudo systemctl enable --now rsyslog
ss -tunlp | grep 514
```

### Verify Log Reception
```bash
tail -f /var/log/messages
```

**DEL7:** Message received from web01

![Log Message Received]()

</details>

---

## RW01 Testing & SSH Chain

<details>
<summary>Route Configuration</summary>

### Add DMZ Route
```bash
sudo ip route add 172.16.50.0/29 via 10.0.17.129
sudo systemctl restart NetworkManager
```

**DEL6:** Access web01 HTTP test page from rw01

![HTTP Test Page]()

</details>

<details>
<summary>SSH Chain Test</summary>

### SSH from RW01 → WEB01 → LOG01
```bash
ssh emilie@172.16.50.3
ssh emilie@172.16.50.5
```

**DEL8:** SSH chain verification

![SSH Chain]()

</details>

---

## Troubleshooting Notes

- **Issue:** Initial configuration had DMZ on eth2 and LAN on eth1 (reversed)
  - **Solution:** Swapped interfaces to match lab specifications
  
- **Issue:** NAT rule typo prevented connectivity
  - **Solution:** Corrected NAT rule 10 syntax

- **Issue:** DNS forwarding delay
  - **Solution:** Allow time for DNS propagation (sometimes requires second ping attempt)