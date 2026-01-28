I designed a subnet for a network I then set up in packet tracer. When subnetting, it is most efficient to organize the system from largest to smallest in terms of amount of hosts needed.

<img width="651" height="366" alt="Screenshot 2026-01-28 150115" src="https://github.com/user-attachments/assets/6f67fe7c-e799-4b6b-8a89-cb39e9b22747" />

<img width="1292" height="622" alt="Screenshot 2026-01-28 150148" src="https://github.com/user-attachments/assets/1c04289d-3496-4984-a596-b587533c6970" />

When configuring the network in packet tracer, it is easier to start with a bottom up configuration, beginning with the end user devices and moving up to the switches. On the edge switches, I configured a range of ethernet ports to be assigned to each VLAN. This makes things simpler when you have many ethernet ports meant for different devices on different VLANs. This is easier to do in the CLI interface than manually, using the following commands:

**(config) interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)**

**(config-if-range) switchport access vlan x (defines the vlan for all ports in the range)**

Each switch will need ethernet ports to connect to each other, generally the eth1 and eth2. These will need to be trunk ports; so that all of the necessary VLANs can pass through them. To connect the two Core switch this is done on the gigabit ethernet port and needs to include all of the defined VLANs. After full network configuration, the East Core was set up for routing. This is simplest to do in the CLI interface with the following commands, and needs to be done for every VLAN:

**(config)ip routing (turns on routing on multilayer switches)**

**(config)interface vlan 100 (brings you into vlan interface config mode)**

**(config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)**

NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan

The ip address can be any so long as it is in the range of the appropriate network. I chose .30 for each for consistency.
