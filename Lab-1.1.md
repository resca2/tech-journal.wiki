Lab1.1
A Physical router and two switches were provided. Connections were setup through ethernet and console connecters. Network looked like this:

<img width="795" height="557" alt="Mod1-PT-Rev2" src="https://github.com/user-attachments/assets/ce7fa7e1-68e0-4153-ac96-e96d98d6b5c3" />

Two lab computers served as the Foster Laptop and the Skiff Server. Computers were connected to port 2 on each switch, and port 1 of the switches were connected to ports 1 and 2 of the router. USB sticks were used to reboot the computers into Kali by force shutting them down and pressing f10 during the reboot and selecting the USB media to boot from. A console cable was connected from an external laptop to the router, then putty was used to connect into the router and modify the ethernet connections. 

Commands Used: 
Configuration of Router and two Ethernet Ports:

router> enable

router# configure terminal

router(config)# interface FastEthernet0/0

router (config-if)# ip address 192.168.3.1 255.255.255.0

exit

router(config)# interface FastEthernet0/1

router (config-if)# ip address 192.168.1.1 255.255.255.0

exit


set default gateways and ip addresses on Kali VMs w/ nmtui

Errors:

At first we attempted to use putty on the Kali computers but we ran into errors and were not able to get it to download or run, so an external windows laptop was plugged into the console cable to edit the ethernet connections.

We set up IP addresses on both the Kali workstations though ifconfig, and on the router, but forgot to set gateway ip addresses so the workstations could connect to the router but not each other. We used nmtui to edit this and it was a success.
