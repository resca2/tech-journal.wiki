# Tech Journal – Lab 11-1: Standard & Extended Named ACLs

## Network Topology

| Device | Network | Key Hosts |
|--------|---------|-----------|
| R2 → SW2 | 192.168.10.0/24 | PC1, PC2 |
| R2 → SW3 | 192.168.11.0/24 | PC3, PC4 |
| R3 → SW4 | 192.168.30.0/24 | PC5 |
| R1 → SW1 | 192.168.20.0/24 | Mail (.200), Web (.201), File (.210) |
| ISP | 200.200.200.0/24 | Gateway .1 |

---

## Commands to Configure Standard & Extended ACLs

### Enable / Enter Config Mode (all routers)
```
enable
Password: cisco
configure terminal
```

---

### Goal 2 – Standard ACL on R3 (STND-1)
Block 192.168.11.0/24 inbound on Serial 0/0/0
```
R3> enable
R3# configure terminal

R3(config)# ip access-list standard STND-1
R3(config-std-nacl)# deny 192.168.11.0 0.0.0.255
R3(config-std-nacl)# permit any
R3(config-std-nacl)# exit

R3(config)# interface serial 0/0/0
R3(config-if)# ip access-group STND-1 in
R3(config-if)# exit

R3# write memory
```

**Test:**
- PC3 → `ping 192.168.30.10` → FAIL (blocked)
- PC1 → `ping 192.168.30.10` → PASS

---

### Goal 3 – Extended ACL on R2 (EXTEND-1)
Block 192.168.10.0/24 from reaching ISP (200.200.200.1), outbound Serial 0/0/0
```
R2> enable
R2# configure terminal

R2(config)# ip access-list extended EXTEND-1
R2(config-ext-nacl)# deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
R2(config-ext-nacl)# permit ip any any
R2(config-ext-nacl)# exit

R2(config)# interface serial 0/0/0
R2(config-if)# ip access-group EXTEND-1 out
R2(config-if)# exit

R2# write memory
```

**Test:**
- PC1 → `ping 200.200.200.1` → FAIL (blocked)
- PC1 → `ping 192.168.30.10` → PASS

---

### Goal 4 – VTY Lines (SKIPPED)
Per lab instructions, Step 4 is skipped. VTY/STND-2 items will show
as incorrect in Check Results — this is expected.

---

### Goal 5 – Bonus Tasks on R1
All bonus ACLs combined into one ACL named STND-2 applied 
outbound on FastEthernet0/0 (192.168.20.1 — server-facing interface).

Bonus tasks completed:
1. Block ISP from accessing File Server (192.168.20.210)
2. Allow only Mail (port 25) to Mail Server (192.168.20.200)
3. Allow only Web (port 80) to Web Server (192.168.20.201)
```
R1> enable
R1# configure terminal

R1(config)# ip access-list extended STND-2
R1(config-ext-nacl)# deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210
R1(config-ext-nacl)# permit tcp any host 192.168.20.200 eq 25
R1(config-ext-nacl)# deny ip any host 192.168.20.200
R1(config-ext-nacl)# permit tcp any host 192.168.20.201 eq 80
R1(config-ext-nacl)# deny ip any host 192.168.20.201
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit

R1(config)# interface fastethernet0/0
R1(config-if)# ip access-group STND-2 out
R1(config-if)# exit

R1# write memory
```

**Test:**
- `telnet 192.168.20.200 25` → Shows "Open" (mail works)
- PC Web Browser → `192.168.20.201` → Page loads (web works)
- `ping 192.168.20.210` from ISP → FAIL (file server blocked)

---

## Verification Commands
```
show ip access-lists              # View all ACLs and match counts
show running-config               # Full config including ACLs
show ip interface brief           # Find correct interface names
show ip interface [int name]      # Confirm ACL applied to interface
```

---

## Issues Encountered & Troubleshooting

### Issue 1 – Goal 3 Extended ACL Not Blocking Traffic
**Problem:** PC1 could still ping 200.200.200.1 after applying EXTEND-1.  
**Steps Taken:**
- Ran `show ip access-lists` — hit count was 0, meaning traffic wasn't hitting the ACL
- Ran `show ip interface brief` — confirmed interface names
- Ran `show ip interface serial 0/0/0` — confirmed ACL was applied correctly

**Fix:** The ACL and application were correct. Issue was resolved after 
verifying the interface and direction were right.

---



---

## Key Concepts

| Concept | Notes |
|---------|-------|
| Standard ACLs | Filter by source IP only — place close to destination |
| Extended ACLs | Filter by source, destination, protocol, port — place close to source |
| Implicit Deny | Every ACL ends with an invisible deny all — always add `permit ip any any` |
| Wildcard Masks | Inverse of subnet mask — `0.0.0.255` matches entire /24 |
| One ACL per interface per direction | Cannot stack multiple ACLs — combine rules into one |
| Named ACLs | Allow deletion of individual lines — numbered ACLs do not |
| `in` vs `out` | `in` = traffic entering interface, `out` = traffic leaving interface |