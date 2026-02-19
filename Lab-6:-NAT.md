# LAB 6.1 NAT Configuration - Static NAT
![static_nat_blank](https://github.com/user-attachments/assets/cdbc5d5c-b1d3-4a93-be28-c4a36a5dbcd8)
<details>
<summary> NAT Configuration - Static NAT </summary>

* Lab packet starts off with ip addresses pre-configured.

# Config of interfaces on Router 1
```
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#interface fastethernet 0/0
R1(config-if)#ip address 10.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip address 20.0.0.2 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
```
# Config of interfaces on Router 0
```
Router>enable
Router#configure terminal
Router(config)#hostname R0
R0(config)#interface fastethernet 0/0
R0(config-if)#ip address 30.0.0.1 255.0.0.0
R0(config-if)#no shutdown
R0(config-if)#exit
R0(config)#interface serial 0/0/0
R0(config-if)#ip address 20.0.0.1 255.0.0.0
R0(config-if)#clock rate 64000
R0(config-if)#bandwidth 64
R0(config-if)#no shutdown
R0(config-if)#exit
```
# Configure Routing:
```
On Router 1:

R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1

On Router 0:

R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2
```
# Define "Inside" and "Outside" on your NAT interfaces on R1:
```
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```
# Create Static Rule:
```
R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1
```
PCs are now able to ping the webserver and access the webpage at 50.0.0.1

</details