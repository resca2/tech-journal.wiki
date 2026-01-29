We added a DHCP server, and network config now looks like this:
<img width="1249" height="625" alt="image" src="https://github.com/user-attachments/assets/3f5915cc-4104-4b3f-90fd-b590e45137c5" />

Part1
***
A server was added and renamed DHCP01, then was connected to East-Core on port0/3 set to an access port on VLAN 1 (management VM). It was assigned to the management subnet with a 10.x.x.1 ip. Then the following command was input in CLI on the server to enable the VLAN1 interface:

* interface 1
* no shutdown

Part2
***
Enable DHCP on the server under services. Add each pool according to each VLAN on the subnetting chart, starting with management as the serverPool, which cannot be renamed or deleted. The start ip address should be .20 (don't ask me why ) ex:
<img width="700" height="660" alt="image" src="https://github.com/user-attachments/assets/317445bf-144c-4ba3-a482-567253020b83" />

Next, in CLI on east core switch, use these commands :

* interface vlan 100
* ip helper-address 10.8.10.2
* exit

This is to tell each VLAN where the dhcp server is (10.8.10.2). Repeat for every VLAN.

Next you can configure all devices to use DHCP, simply swap the gateway config to DHCP rather than static and it will do the rest. Now all devices should be able to ping each other on their respective VLANs!

I came across no errors during this lab (RARE W!)
