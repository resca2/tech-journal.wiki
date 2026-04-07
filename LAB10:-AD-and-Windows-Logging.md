# Lab 10 — Windows Logging & Active Directory

## Overview
Installed Active Directory Domain Services on mgmt02, joined wks01 to the
new domain, deployed Wazuh agents on both Windows hosts, and verified
that domain logon events (success and failure, local and RDP) flow into
Wazuh.

## Architecture notes
- mgmt02 (172.16.200.11) — Windows Server, promoted to Domain Controller
- wks01 (172.16.150.50) — Windows client, joined to the domain
- wazuh (172.16.200.10) — Wazuh manager, already running on MGMT
- Domain: resca.local

---

## 1. Promoting mgmt02 to a Domain Controller

Installed AD DS via Server Manager → Add Roles and Features → Active
Directory Domain Services. After install, promoted to a new forest:

- Root domain: resca.local
- Set DSRM password
- Accepted defaults, rebooted

After reboot, created two users in Active Directory Users and Computers:
- `emilie` — regular domain user
- `emilie-adm` — added to Domain Admins

---

## 2. fw-mgmt firewall changes for the domain join

A domain join needs a wide range of TCP and UDP ports open from LAN to
MGMT. Used VyOS port-groups instead of writing a rule per port.

### TCP ports (port-group)
```
set firewall group port-group AD-TCP port 53
set firewall group port-group AD-TCP port 88
set firewall group port-group AD-TCP port 135
set firewall group port-group AD-TCP port 389
set firewall group port-group AD-TCP port 445
set firewall group port-group AD-TCP port 464
set firewall group port-group AD-TCP port 636
set firewall group port-group AD-TCP port 3268
set firewall group port-group AD-TCP port 3269
set firewall group port-group AD-TCP port 49152-65535
```
### UDP ports (port-group)
```
set firewall group port-group AD-UDP port 53
set firewall group port-group AD-UDP port 88
set firewall group port-group AD-UDP port 123
set firewall group port-group AD-UDP port 389
set firewall group port-group AD-UDP port 464
```

### LAN-TO-MGMT rules
```
set firewall ipv4 name LAN-TO-MGMT rule 50 action accept
set firewall ipv4 name LAN-TO-MGMT rule 50 description "AD join TCP"
set firewall ipv4 name LAN-TO-MGMT rule 50 protocol tcp
set firewall ipv4 name LAN-TO-MGMT rule 50 destination address 172.16.200.11
set firewall ipv4 name LAN-TO-MGMT rule 50 destination group port-group AD-TCP
set firewall ipv4 name LAN-TO-MGMT rule 51 action accept
set firewall ipv4 name LAN-TO-MGMT rule 51 description "AD join UDP"
set firewall ipv4 name LAN-TO-MGMT rule 51 protocol udp
set firewall ipv4 name LAN-TO-MGMT rule 51 destination address 172.16.200.11
set firewall ipv4 name LAN-TO-MGMT rule 51 destination group port-group AD-UDP
commit
save
```

Also added an RDP rule for Deliverable 5:
```
set firewall ipv4 name LAN-TO-MGMT rule 60 action accept
set firewall ipv4 name LAN-TO-MGMT rule 60 description "RDP wks01 to mgmt02"
set firewall ipv4 name LAN-TO-MGMT rule 60 protocol tcp
set firewall ipv4 name LAN-TO-MGMT rule 60 destination address 172.16.200.11
set firewall ipv4 name LAN-TO-MGMT rule 60 destination port 3389
commit
save
```

---

## 3. Joining wks01 to the domain

On wks01:
- Set DNS to 172.16.200.11 (the new DC). This is critical — without
  pointing DNS at the DC, the join fails because the client can't find
  the SRV records for resca.local.
- System Properties → Computer Name → Change → Domain → resca.local
- Provided domain admin credentials, rebooted
- Logged in as `resca\emilie-adm`

Verified with `whoami` and `ipconfig /all`.

---

## 4. Wazuh agent on wks01

wks01 has internet via LAN→WAN, so the install was straightforward.

In the Wazuh dashboard:
- Created a new group called `windows`
- Deployed a new agent: OS = Windows, Server IP = 172.16.200.10,
  Agent name = wks01, Group = windows
- Ran the generated PowerShell command on wks01 as admin
- `NET START WazuhSvc`

Agent appeared as Active in the dashboard.

---

## 5. Wazuh agent on mgmt02 (no internet on MGMT)

mgmt02 sits on MGMT with no WAN access, so the normal installer command
won't work. Workaround: hosted the MSI from the Wazuh server using a
quick Python web server.

On wazuh:
sudo python3 -m http.server 8080

On mgmt02 (PowerShell as admin via Proxmox console):
Invoke-WebRequest -Uri http://172.16.200.10:8080/wazuh-agent.msi -OutFile C:\wazuh-agent.msi
msiexec.exe /i C:\wazuh-agent.msi /q

The MSI installed but the agent didn't auto-register because the
dashboard's newer version doesn't expose the auth key option directly.
Registered manually from the Wazuh server CLI:
sudo /var/ossec/bin/manage_agents

- A → add agent → name: mgmt02, IP: 172.16.200.11
- E → extract key for mgmt02
- Copied the base64 key

On mgmt02, opened the Wazuh Agent Manager GUI:
- Manager IP: 172.16.200.10
- Authentication key: pasted the base64 string
- Save → Manage → Start

Agent showed as Active in the dashboard. Killed the Python web server
on wazuh once done.

---

## 6. Login tests and Wazuh events

For each test, found the matching event in Wazuh under Security Events
filtered by agent.

| Test | Event ID | Notes |
|------|----------|-------|
| Valid domain login on wks01 (`resca\emilie`) | 4624 | LogonType 2 (interactive) |
| Failed login as `eviluser@resca.local` on wks01 | 4625 | filtered by `data.win.eventdata.targetUserName: eviluser` |
| RDP wks01 → mgmt02 with valid creds | 4624 | LogonType 10 (RemoteInteractive), source IP = wks01 |
| RDP wks01 → mgmt02 with bad creds | 4625 | LogonType 10, source workstation visible |

---

## 7. Issues & resolutions

**RDP failing initially** — fw-mgmt didn't have a tcp/3389 rule from LAN
to MGMT. Confirmed by tailing `/var/log/messages` on fw-mgmt and seeing
the drop with DPT=3389. Added rule 60 above.

**Wazuh dashboard wouldn't expose auth key** — newer versions hide it
since they expect auto-registration via the install command. Used
`manage_agents` on the server CLI instead.

**Agent labeled as default group instead of windows** — created the
`windows` group in the dashboard first, then either assigned at deploy
time or moved the agent into it after the fact via Agents → Manage groups.

**DNS misconfiguration on wks01** — first join attempt failed because
wks01 was still pointed at the LAN gateway for DNS. Pointing it at the
DC (172.16.200.11) fixed it immediately.

---

## Reflection

The trickiest part of this lab wasn't AD itself but the firewall.
The number of ports AD requires for a domain join is long and without VyOS port-groups this would have been a wall of
nearly identical rules. Port-groups are the right pattern any time
you're allowing a "service" that spans many ports.

Getting the Wazuh agent onto mgmt02 without internet was a useful
exercise in working around segmentation. The Python http.server trick is the fastest way to move
a file between two hosts on the same segment without setting up
anything permanent.