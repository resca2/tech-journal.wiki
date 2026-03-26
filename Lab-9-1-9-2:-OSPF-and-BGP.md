# BGP
BGP (Border Gateway Protocol) is the routing protocol of the internet. While OSPF is used inside an organization (an Autonomous System, or AS), BGP is used to route traffic between organizations and ISPs. In this lab, OSPF handles routing within Foster 202 Co, and BGP handles everything external.

The key distinction:

* OSPF = Interior Gateway Protocol (IGP) — fast convergence, used inside one AS
* BGP = Exterior Gateway Protocol (EGP) — policy-driven, used between AS's

----

## Notes

Autonomous System (AS): A network under single administrative control, identified by an AS number (ASN). Think of it like a country — OSPF is the road system inside the country, BGP is the international highway system between countries.
BGP Peers / Neighbors: Unlike OSPF which discovers neighbors automatically, BGP requires you to manually define every neighbor. BGP will not work until both sides are configured.
eBGP vs iBGP:

eBGP (external) = BGP between different AS numbers (what we use here)
iBGP (internal) = BGP between routers within the same AS

----

# Lab Setup
<img width="1461" height="764" alt="a" src="https://github.com/user-attachments/assets/f8c1f5a6-c815-4338-8039-36f8ef08808b" />

## Lab 9.1 OSPF

Lab 9.1 consisted of setting up everything on Foster 202 company. End devices were pre-configured, and router ports and VLANs were configured according to the image. OSPF was set up on all routers within the company network as follows:

```
BTV-Router# configure terminal
router ospf 1
 network 172.16.0.0 0.0.0.3 area 0      ! Serial WAN link /30
 network 172.16.10.0 0.0.0.255 area 0   ! Core LAN /24
```
 
Each router must have all neighboring routers added. The net mask uses 'wildcard' masks, which are the subnet mask but reversed in binary. The area 0 signifies that it is within the company network. You can check the ospf configuration with **show ip route**.

## Lab 9.2 BGP

The BTV-router was configured further, and each router's interfaces were configured for connectivity.
```
BTV-Router# configure terminal

! Point all unknown traffic toward the Vermont ISP
ip route 0.0.0.0 0.0.0.0 192.168.2.1

router ospf 1
 default-information originate
 ! This pushes the default route down to BTV-Dist-SW and MTL-Router

! This interface connects BTV-Router to Vermont ISP on the 192.168.2.0/30 link
interface Serial0/0/1
 ip address 192.168.2.2 255.255.255.252
 no shutdown
exit
```

BGP configuration requires naming all neighboring routers as the correct BGP number shown in the image and advertising each network it is directly connected to. Use **show run** to verify correct config of bgp.

### BTV-Router
```

router bgp 3033
 ! --- Identify BGP Peers ---
 neighbor 192.168.2.1 remote-as 1010        ! Vermont ISP peer

 ! --- Advertise Foster 202 Co networks into BGP ---
 ! Rather than listing every network, redistribute from OSPF:
 redistribute ospf 1

 ! Also advertise the WAN link network
 network 192.168.2.0 mask 255.255.255.252
exit
```

### Vermont ISP Router (AS 1010)
```
! BGP Configuration
router bgp 1010
 ! Peer with BTV-Router (Foster 202 Co, AS 3033)
 neighbor 192.168.2.2 remote-as 3033

 ! Peer with Pacific ISP (AS 2054)
 neighbor 192.168.1.2 remote-as 2054

 ! Advertise Vermont ISP's link networks
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252
exit
```

### Pacific ISP Router (AS 2054)

```
Pacific-ISP# configure terminal
hostname Pacific-ISP

! Interface toward Vermont ISP (192.168.1.0/30)
interface Serial0/0/0
 ip address 192.168.1.2 255.255.255.252
 no shutdown

! Interface toward Partner Network (192.168.3.0/30)
interface Serial0/0/1
 ip address 192.168.3.1 255.255.255.252
 no shutdown

! Interface toward Customer Network (192.168.4.0/30)
interface Serial0/0/1
 ip address 192.168.4.2 255.255.255.252
 no shutdown
exit

! BGP Configuration
router bgp 2054
 ! Peer with Vermont ISP (AS 1010)
 neighbor 192.168.1.1 remote-as 1010

 ! Peer with Partner Network (AS 34908)
 neighbor 192.168.3.2 remote-as 34908

 ! Peer with Customer Network (AS 5132)
 neighbor 192.168.4.2 remote-as 5132

 ! Advertise Pacific ISP link networks
 network 192.168.3.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
exit
```

## BGP Format

Partner and Customer were also configured following the same format:

```
router bgp [YOUR_AS_NUMBER]

neighbor [peer_IP_address] remote-as [peer_AS_number]
network [network_address] mask [subnet_mask]
^^repeat for each neighbor and network

redistribute ospf 1

# on BTV-router only:
default-information originate
```

On BTV Router, we used the command **sh ip route** to verify the configuration. This should show every network ip for all shown on the image, if not you missed one.
