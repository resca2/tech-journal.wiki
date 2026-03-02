# Lab 6 — Port Forwarding

## Updated Network Diagram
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
│  │  (Workstation)   │──SSH/HTTP───▶│ (Network Device) │         │
│  │   10.0.17.29     │              │   10.0.17.129    │         │
│  └──────────────────┘              └────────┬─────────┘         │
└──────────────────────────────────────────────┼───────────────────┘
                                               ↓
                         :80 → web01 (172.16.50.3)
                         :22 → jump  (172.16.50.4)
                                               ↓
┌──────────────────────────────────────────────────────────────────┐
│                      DMZ (172.16.50.0/29)                        │
│                                                                   │
│  ┌──────────────────┐              ┌──────────────────┐         │
│  │  web01-emilie    │              │   jump-emilie    │         │
│  │    (Server)      │◀───SSH──────│   (Jump Box)     │         │
│  │   172.16.50.3    │              │   172.16.50.4    │         │
│  └──────────────────┘              └──────────────────┘         │
│         ↑ Wazuh Agent                      ↑ Wazuh Agent        │
└──────────────────────────────────────────────────────────────────┘
                             ↕
┌──────────────────────────────────────────────────────────────────┐
│                      LAN (172.16.150.0/24)                       │
│                                                                   │
│  ┌──────────────────┐   ┌──────────────┐   ┌─────────────────┐ │
│  │   fw01-emilie    │   │ wks01-emilie │   │  mgmt01-emilie  │ │
│  │ (Network Device) │   │(Workstation) │   │  (Workstation)  │ │
│  │  172.16.150.2    │   │172.16.150.50 │   │  172.16.150.10  │ │
│  └──────────────────┘   └──────────────┘   └─────────────────┘ │
│                                                    │SSH to DMZ   │
│  ┌──────────────────┐                             ↓             │
│  │  fw-mgmt-emilie  │                                           │
│  │ (Network Device) │                                           │
│  │  172.16.150.3    │                                           │
│  └────────┬─────────┘                                           │
└───────────┼──────────────────────────────────────────────────────┘
            ↓
┌──────────────────────────────────────────────────────────────────┐
│                      MGMT (172.16.200.0/28)                      │
│                                                                   │
│  ┌──────────────────┐   ┌──────────────────┐  ┌──────────────┐ │
│  │  fw-mgmt-emilie  │   │  wazuh-emilie    │  │mgmt02-emilie │ │
│  │ (Network Device) │   │    (Server)      │  │(Workstation) │ │
│  │  172.16.200.2    │   │  172.16.200.10   │  │172.16.200.11 │ │
│  └──────────────────┘   └──────────────────┘  └──────────────┘ │
└──────────────────────────────────────────────────────────────────┘

LEGEND:
├─ Network Devices : fw01, fw-mgmt (routers/firewalls)
├─ Servers         : web01, wazuh, jump (jump box)
└─ Workstations    : rw01, wks01, mgmt01, mgmt02

Port Forwards on fw01 (eth0: 10.0.17.129):
├─ TCP :80  →  web01  172.16.50.3:80
└─ TCP :22  →  jump   172.16.50.4:22
```

---

## 1 — Remove Static Route from rw01

sudo ip route del 172.16.50.0/29

```
configure
set nat destination rule 10 description "Port Forward HTTP to web01"
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 destination port 80
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
commit
save
```

## 2 Jump Box Config


Set IP via netplan or nmtui: 172.16.50.4/29, GW 172.16.50.2

```
sudo hostnamectl set-hostname jump-emilie
sudo useradd -m -G sudo emilie
sudo passwd emilie
```

On fw01 — restrict SSH to LAN only:

```
configure
set service ssh listen-address 172.16.150.2
commit
save
```

On fw01 — port forward TCP/22 → jump:
```
configure
set nat destination rule 20 description "Port Forward SSH to jump"
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 destination port 22
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
commit
save
```

On fw01 — allow SSH in WAN-to-DMZ:
```
configure
set firewall ipv4 name WAN-to-DMZ rule 20 description "Allow SSH to jump"
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
commit
save
```

On fw01 — allow SSH from LAN-to-DMZ (mgmt01):

> Should already exist from Lab 4.2. If not:

```
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
commit
save
```

## 3 - Passwordless SSH from rw01 to jump

On rw01:
bashssh-keygen -t ed25519 -f ~/.ssh/jump_key -C "rw01-to-jump" 
# Enter a passphrase when prompted ("change")

Create passwordless user on jump (from mgmt01 or console):

```
bashsudo useradd -m emi-jump
sudo passwd -d emi-jump        # removes password
sudo usermod -L emi-jump       # lock password login (key only)
sudo mkdir -p /home/emi-jump/.ssh
sudo chmod 700 /home/emi-jump/.ssh

```

Copy public key to mgmt01, then to jump:

* On rw01 — host the key temporarily:

cd ~/.ssh

python3 -m http.server 8080

* On mgmt01 — download it:

wget http://<rw01-IP>:8080/jump_key.pub -O /tmp/jump_key.pub

* On mgmt01 — push to jump:

scp /tmp/jump_key.pub emilie@172.16.50.4:/tmp/

* On jump — place it:

cat /tmp/jump_key.pub >> /home/emi-jump/.ssh/authorized_keys

sudo chmod 600 /home/emi-jump/.ssh/authorized_keys

* Kill the HTTP server on rw01 when done (Ctrl+C)

## 5 - Setup Wazuh Agent on jump

On mgmt01, download the deb package:

```
curl -O https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.x.x_amd64.deb
scp wazuh-agent_*.deb emilie@172.16.50.4:/tmp/
```

On jump: 

```
sudo WAZUH_MANAGER='172.16.200.10' dpkg -i /tmp/wazuh-agent_*.deb
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

##  Reflection

This lab introduced two important security concepts: port forwarding and jump boxes. 

Removing the static route from rw01 and replacing it with NAT destination rules was a good reminder of how network segmentation should work — internal network structure shouldn't be visible or directly routable from the WAN. Port forwarding lets us expose only specific services while keeping the DMZ topology hidden.

Setting up the jump box was the most involved part of the lab. Getting passwordless SSH working required careful attention to file permissions on `.ssh/authorized_keys` — wrong permissions will silently break key authentication. The trickiest issue was fw01 intercepting the SSH port forward with its own SSH service. Restricting `listen-address` to the LAN interface (`172.16.150.2`) fixed this, which was a good lesson in how firewall rule order and service binding interact in unexpected ways.

Installing the Wazuh agent on jump without opening DMZ-to-WAN traffic was a good exercise in thinking creatively about network constraints — pulling the package to mgmt01 and SCP-ing it over to jump is a practical pattern you'd use in real restricted environments.

Overall this lab reinforced the principle of least privilege: external users get a locked-down passwordless account on jump with no sudo access, while internal admins use a separate named sudo account. The jump box acts as a controlled chokepoint rather than a wide-open door into the DMZ.
