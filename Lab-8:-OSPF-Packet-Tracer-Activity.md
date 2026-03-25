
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
</code></pre>
<blockquote>
<p><strong>Note:</strong> Replace <code>X</code> with your birthdate number throughout the lab.</p>
</blockquote>
<hr>
<h2>Part 1 — Basic Network Setup</h2>
<h3>Step 1: Save the File</h3>
<p>Open the provided <code>.pkt</code> file and <strong>immediately save it with your name</strong> at the front of the filename. This triggers Packet Tracer's auto-save.</p>
<pre><code>File → Save As → YourName-NET-330-Lab-OSPF.pkt
</code></pre>
<hr>
<h3>Step 2: Set Router Hostnames</h3>
<p>Every router needs a hostname that includes your name — this proves the file is your own work in screenshots.</p>
<p>Click a router → go to the <strong>CLI tab</strong> → enter the following:</p>
<pre><code class="language-cisco">enable
configure terminal
hostname YourName-EastRouter
</code></pre>
<p>Repeat for all four routers, using descriptive names:</p>

Router | Example Hostname
-- | --
East Router | YourName-EastRouter
DataCenter Router | YourName-DataCenterRouter
West Router | YourName-WestRouter
Border Router | YourName-BorderRouter


<hr>
<h2>Troubleshooting Tips</h2>
<p><strong>OSPF neighbors not forming?</strong></p>
<ul>
<li>Verify both interfaces on a shared link are <code>up/up</code> (<code>show ip interface brief</code>)</li>
<li>Confirm both routers have the correct IP/mask on their shared subnet</li>
<li>Make sure <code>network</code> statements in OSPF actually match the interface IPs</li>
</ul>
<p><strong>Routes missing from routing table?</strong></p>
<ul>
<li>Double-check wildcard masks in your <code>network</code> commands</li>
<li>Run <code>show ip ospf neighbor</code> — if no neighbors, routes won't populate</li>
</ul>
<p><strong>Ping failing even with correct routes?</strong></p>
<ul>
<li>Check the default gateway is set correctly on both PCs</li>
<li>Verify <code>no shutdown</code> was run on every router interface</li>
<li>Use <code>ping</code> from router CLI to isolate which hop is failing</li>
</ul>
<hr>
<p><em>Lab completed as part of NET-330 Networking coursework.</em></p></body></html><!--EndFragment-->
</body>
</html># Tech Journal — Lab 8-1: OSPF Configuration in Cisco Packet Tracer

> **Course:** NET-330 | **Lab:** 8-1 | **Topic:** OSPF (Open Shortest Path First)

---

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

> **Note:** Replace `X` with your birthdate number throughout the lab.

---

## Part 1 — Basic Network Setup

### Step 1: Save the File

Open the provided `.pkt` file and **immediately save it with your name** at the front of the filename. This triggers Packet Tracer's auto-save.

```
File → Save As → YourName-NET-330-Lab-OSPF.pkt
```

---

### Step 2: Set Router Hostnames

Every router needs a hostname that includes your name — this proves the file is your own work in screenshots.

Click a router → go to the **CLI tab** → enter the following:

```cisco
enable
configure terminal
hostname YourName-EastRouter
```

Repeat for all four routers, using descriptive names:

| Router | Example Hostname |
|---|---|
| East Router | `YourName-EastRouter` |
| DataCenter Router | `YourName-DataCenterRouter` |
| West Router | `YourName-WestRouter` |
| Border Router | `YourName-BorderRouter` |


---

### Step 3: Assign IPs to Router Interfaces

Each router interface needs an IP address matching the subnet it belongs to. Use the addressing table below (substitute your `X`):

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

**Example — East Router (full config):**

```cisco
enable
configure terminal

! LAN-facing interface (toward East PC)
interface g0/0
ip address 10.X.20.1 255.255.255.0
no shutdown
exit

! WAN-facing interface (toward DataCenter Router)
interface g0/1
ip address 10.X.1.21 255.255.255.252
no shutdown
exit
```

**Example — DataCenter Router (full config):**

```cisco
enable
configure terminal

! Interface toward East Router
interface g0/0
ip address 10.X.1.22 255.255.255.252
no shutdown
exit

! Interface toward West Router
interface g0/1
ip address 10.X.1.33 255.255.255.252
no shutdown
exit

! Interface toward Border Router
interface g0/2
ip address 10.X.1.2 255.255.255.248
no shutdown
exit
```


---

### Step 4: Assign IPs to End Devices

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

## Part 2 — OSPF Configuration

### What is OSPF?

**OSPF (Open Shortest Path First)** is a **link-state dynamic routing protocol**. Instead of routers just sharing distance info like RIP does, OSPF routers share a complete map of the network with each other. Here's how it works at a high level:

1. Routers form **neighbor adjacencies** with directly connected OSPF routers
2. Each router sends out **LSAs (Link State Advertisements)** describing its connected networks
3. All routers use LSAs to build an identical **LSDB (Link State Database)** — a full map of the network
4. Each router independently runs **Dijkstra's SPF algorithm** on that map to compute the best (shortest) path to every destination
5. Best paths are installed into the **routing table**

The key benefit: if any link goes down, OSPF automatically **recalculates** and reroutes traffic. No manual static routes needed.

---

### Step 5: Configure OSPF on Each Router

**Before you start — understand wildcard masks:**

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

