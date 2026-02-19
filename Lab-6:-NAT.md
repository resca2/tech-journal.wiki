# LAB 6.1 NAT Configuration - Static NAT
![static_nat_blank](https://github.com/user-attachments/assets/cdbc5d5c-b1d3-4a93-be28-c4a36a5dbcd8)
<details>
<summary> NAT Configuration - Static NAT </summary>


# Config of interfaces on Router 1
```
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#interface fa0/0
R1(config-if)#ip address 10.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial0/0/0
R1(config-if)#ip address 20.0.0.2 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
```
# Config of interfaces on Router 0
```
Router>enable
Router#configure terminal
Router(config)#hostname R0
R0(config)#interface fastethernet0/0
R0(config-if)#ip address 30.0.0.1 255.0.0.0
R0(config-if)#no shutdown
R0(config-if)#exit
R0(config)#interface serial0/0/0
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
R1(config)#interface fastEthernet0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```
# Create Static Rule:
```
R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1
```
PCs are now able to ping the webserver and access the webpage at 50.0.0.1

</details>


# LAB 6.2 NAT Configuration - PAT
<img width="259" height="163" alt="NAT3" src="https://github.com/user-attachments/assets/8bdfbc56-726d-4484-9b98-26c5933d4d57" />
<details>
<summary> PAT (Port Address Translation) </summary>

## Configure Router Interfaces

```
On Router 1:
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#interface fa0/0
R1(config-if)#ip address 192.168.0.1 255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial0/0/0
R1(config-if)#ip address 30.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
```
```
On Router 2:
Router>enable
Router#configure terminal
Router(config)#hostname R2
R1(config)#interface fa0/0
R1(config-if)#ip address 20.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial0/0/0
R1(config-if)#ip address 30.0.0.2 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
```
## Configure Routing
On Router 1: Set the default Route to Router 2
* ip route 0.0.0.0 0.0.0.0 30.0.0.2
There will be no connectivity of PC's with the server at this point.

## Configure PAT on Router 1
1. Define Inside and Outside Interfaces NAT interfaces on R1
```
R1(config)#interface fastEthernet0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```
2. Create Address Pool.

This is named test and will be for public ip addresses that 192.168 clients can use. It only has 1 ip in the pool.

* R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0

3. Create an access list.

This defines which internal IPs can use the Public IP pool named test

* R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255

4. Assign pool and access rule to interface with NAT statement.

This makes it so accesslist 1 IPs, 192.168 addresses, can be translated to PAT IPs from the test pool when going from inside to outside. Overload means the IP can be used to up to 64,000 clients.

* R1(config)#ip nat inside source list 1 pool test overload

After this PAT should be working, PCs can connect to the webserver at 20.0.0.2. The TCP ports that are used to track connections in the NAT table can be viewed with the following command:

* R1#show ip nat translation
</details>
