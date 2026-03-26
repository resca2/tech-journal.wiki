
<h2>Lab Overview</h2>
<p>In this lab, I configured a multi-router network in Cisco Packet Tracer and enabled <strong>OSPF (Open Shortest Path First)</strong> as the dynamic routing protocol. The goal was to allow an <strong>East PC</strong> and a <strong>West PC</strong> — sitting on completely different subnets — to communicate with each other by having all routers automatically share their routing information via OSPF.</p>
<p>The network consists of <strong>4 routers</strong>: a Border Router, a DataCenter Router, an East Router, and a West Router, connected through a series of point-to-point (<code>/30</code>) and LAN (<code>/24</code>) subnets.</p>
<hr>
<h2>Network Topology</h2>
<pre><code>[East PC]
    |
    | 10.X.20.0/24
    |
[East-Router] ──── 10.X.1.20/30 ────[DataCenter-Router]──── 10.X.1.32/30 ────[West-Router]
                                             |                                        |
                                     10.X.1.0/29                              10.X.40.0/24
                                             |                                        |
                                      [Border-Router]                          [West PC]

</pre></code>

## Table of Contents

- [[Lab Overview](https://claude.ai/new?incognito#lab-overview)](#lab-overview)
- [[Network Topology](https://claude.ai/new?incognito#network-topology)](#network-topology)
- [[Part 1 — Basic Network Setup](https://claude.ai/new?incognito#part-1--basic-network-setup)](#part-1--basic-network-setup)
  - [[Step 1: Save the File](https://claude.ai/new?incognito#step-1-save-the-file)](#step-1-save-the-file)
  - [[Step 2: Set Router Hostnames](https://claude.ai/new?incognito#step-2-set-router-hostnames)](#step-2-set-router-hostnames)
  - [[Step 3: Assign IPs to Router Interfaces](https://claude.ai/new?incognito#step-3-assign-ips-to-router-interfaces)](#step-3-assign-ips-to-router-interfaces)
  - [[Step 4: Assign IPs to End Devices](https://claude.ai/new?incognito#step-4-assign-ips-to-end-devices)](#step-4-assign-ips-to-end-devices)
- [[Part 2 — OSPF Configuration](https://claude.ai/new?incognito#part-2--ospf-configuration)](#part-2--ospf-configuration)
  - [[What is OSPF?](https://claude.ai/new?incognito#what-is-ospf)](#what-is-ospf)
  - [[Step 5: Configure OSPF on Each Router](https://claude.ai/new?incognito#step-5-configure-ospf-on-each-router)](#step-5-configure-ospf-on-each-router)
  - [[Step 6: Verify OSPF and Connectivity](https://claude.ai/new?incognito#step-6-verify-ospf-and-connectivity)](#step-6-verify-ospf-and-connectivity)
- [[Key Concepts & Takeaways](https://claude.ai/new?incognito#key-concepts--takeaways)](#key-concepts--takeaways)
- [[Troubleshooting Tips](https://claude.ai/new?incognito#troubleshooting-tips)](#troubleshooting-tips)

---

## Lab Overview

In this lab, I configured a multi-router network in Cisco Packet Tracer and enabled **OSPF (Open Shortest Path First)** as the dynamic routing protocol. The goal was to allow an **East PC** and a **West PC** — sitting on completely different subnets — to communicate with each other by having all routers automatically share their routing information via OSPF.

The network consists of **4 routers**: a Border Router, a DataCenter Router, an East Router, and a West Router, connected through a series of point-to-point (`/30`) and LAN (`/24`) subnets.

---

## Network Topology

```
[East PC]
    |
    | 10.X.20.0/24
    |
[East-Router] ──── 10.X.1.20/30 ────[DataCenter-Router]──── 10.X.1.32/30 ────[West-Router]
                                             |                                        |
                                     10.X.1.0/29                              10.X.40.0/24
                                             |                                        |
                                      [Border-Router]                          [West PC]
```

----

###  Assign IPs to Router Interfaces

Each router interface needs an IP address matching the subnet it belongs to. Use the addressing table below :

| Network | Address | Mask | Gateway Router IP | Other Router IP |
|---|---|---|---|---|
| Border-to-DataCenter | 10.X.1.0 | /29 (255.255.255.248) | Border: 10.X.1.1 | DataCenter: 10.X.1.2 |
| East-Router to DataCenter | 10.X.1.20 | /30 (255.255.255.252) | East: 10.X.1.21 | DataCenter: 10.X.1.22 |
| DataCenter to West-Router | 10.X.1.32 | /30 (255.255.255.252) | DataCenter: 10.X.1.33 | West: 10.X.1.34 |
| East LAN | 10.X.20.0 | /24 (255.255.255.0) | East: 10.X.20.1 | — |
| West LAN | 10.X.40.0 | /24 (255.255.255.0) | West: 10.X.40.1 | — |


**General interface configuration syntax:**

```cisco
enable
configure terminal
interface g0/0                          ! use the correct interface name for your topology
ip address 10.X.20.1 255.255.255.0
no shutdown
exit
```


---

###  Assign IPs to End Devices

Click each PC → **Desktop tab** → **IP Configuration**:

**East PC:**
```
IP Address:      10.X.20.10
Subnet Mask:     255.255.255.0
Default Gateway: 10.X.20.1
```

**West PC:**
```
IP Address:      10.X.40.10
Subnet Mask:     255.255.255.0
Default Gateway: 10.X.40.1
```


---

## OSPF Configuration

### What is OSPF?

**OSPF (Open Shortest Path First)** is a **link-state dynamic routing protocol**. Instead of routers just sharing distance info like RIP does, OSPF routers share a complete map of the network with each other. Here's how it works at a high level:

1. Routers form **neighbor adjacencies** with directly connected OSPF routers
2. Each router sends out **LSAs (Link State Advertisements)** describing its connected networks
3. All routers use LSAs to build an identical **LSDB (Link State Database)** — a full map of the network
4. Each router independently runs **Dijkstra's SPF algorithm** on that map to compute the best (shortest) path to every destination
5. Best paths are installed into the **routing table**

The key benefit: if any link goes down, OSPF automatically **recalculates** and reroutes traffic. No manual static routes needed.

---

### Configure OSPF on Each Router


Wildcard masks are the **inverse** of subnet masks (subtract each octet from 255). OSPF uses wildcard masks in the `network` command.

| Subnet Mask | Wildcard Mask |
|---|---|
| 255.255.255.0 (/24) | 0.0.0.255 |
| 255.255.255.252 (/30) | 0.0.0.3 |
| 255.255.255.248 (/29) | 0.0.0.7 |

**General OSPF configuration syntax:**

```cisco
router ospf 1                                          ! "1" is the local process ID - any number works
network [network-address] [wildcard-mask] area 0       ! advertise this network in Area 0
exit
```


---

**East Router OSPF:**

```cisco
configure terminal
router ospf 1
network 10.X.20.0 0.0.0.255 area 0      ! advertise the East LAN
network 10.X.1.20 0.0.0.3   area 0      ! advertise the link to DataCenter
exit
```

**DataCenter Router OSPF:**

```cisco
configure terminal
router ospf 1
network 10.X.1.20 0.0.0.3   area 0      ! link to East Router
network 10.X.1.32 0.0.0.3   area 0      ! link to West Router
network 10.X.1.0  0.0.0.7   area 0      ! link to Border Router
exit
```

**West Router OSPF:**

```cisco
configure terminal
router ospf 1
network 10.X.40.0 0.0.0.255 area 0      ! advertise the West LAN
network 10.X.1.32 0.0.0.3   area 0      ! link to DataCenter Router
exit
```

**Border Router OSPF:**

```cisco
configure terminal
router ospf 1
network 10.X.1.0 0.0.0.7 area 0         ! link to DataCenter Router
exit
```

---

### Step 6: Verify OSPF and Connectivity

**Check that OSPF neighbors formed correctly:**

```cisco
show ip ospf neighbor
```
You should see each directly connected OSPF router listed with a state of `FULL`.

---

**Check the routing table — this is your most important verification step:**

```cisco
show ip route
```

Look for routes marked with **`O`** — these are OSPF-learned routes. On the DataCenter Router, you should see **all five networks** in the table, with the East LAN (`10.X.20.0`) and West LAN (`10.X.40.0`) marked as `O` (learned via OSPF).

Example output snippet on DataCenter Router:
```
O    10.X.20.0/24 [110/2] via 10.X.1.21, 00:01:05, GigabitEthernet0/0
O    10.X.40.0/24 [110/2] via 10.X.1.34, 00:01:05, GigabitEthernet0/1
C    10.X.1.20/30 is directly connected, GigabitEthernet0/0
C    10.X.1.32/30 is directly connected, GigabitEthernet0/1
C    10.X.1.0/29  is directly connected, GigabitEthernet0/2
```
> `C` = directly Connected | `O` = learned via OSPF | `[110/2]` = administrative distance 110, metric (cost) of 2

---

**Test end-to-end connectivity from East PC:**

On the East PC → Desktop → Command Prompt:

```
ping 10.X.40.10
```


---

## Key Concepts & Takeaways

| Concept | Notes |
|---|---|
| **OSPF Process ID** | Local to the router only — doesn't need to match neighbors |
| **Area 0** | The backbone area — all routers in a single-area design use `area 0` |
| **Wildcard Mask** | Inverse of subnet mask — used in the `network` command |
| **`O` in routing table** | Route learned via OSPF (administrative distance = 110) |
| **`no shutdown`** | Always required — router interfaces are **shutdown by default** |
| **`show ip ospf neighbor`** | Confirms routers successfully formed OSPF adjacencies |
| **`show ip route`** | Best command to verify full end-to-end routing is in place |
| **Link-State vs Distance-Vector** | OSPF shares a full network map; RIP only shares hop counts |

---

