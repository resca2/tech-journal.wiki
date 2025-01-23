Problems encountered: when joining ad-01 to servers on mgmt01- kerberos error, and when attempted to go to users and computers, error that says we are not admin. check whoami- your domain admin is emilie\administrator- if you are mgmt01-administrator, it means you are admin only on this computer and cannot use these features.
upon adding workstation to the domain, it didnt work. had to go back to the previous step of changing the dns which for some reason had not gone through


users: emilie\administrator: domain admin. emilie.resca: normal user. emilie.resca-adm: domain admin

* mgmt- 10.0.5.10
* fw- 10.0.5.2
* ad-10.0.5.5
* wks- 10.0.5.100

Setup
----
**Mgmt, ad,** and **wks** will need to be on LAN. Right click on actions in Vcenter and select **edit settings**, then under **Network Adapter 1**, switch to **LAN**. **FW** will need both **LAN and WAN**, so in edit settings select **"create new adapter"** to create your LAN connection.

initial fw01 setup
----
* power on and launch fw01
* select: **1) assign interfaces.** we are not using VLANs. em0 for WAN and em1 for lan. continue
* select: **2) set interface IP address.** select 1 for WAN. for WAN IPv4: <pre> 10.0.17.115 </pre> For WAN upstream gateway: <pre>10.0.17.2</pre> No DHCP or HTTP.
* select option 2 again, then 2 for LAN. set LAN to: <pre> 10.0.5.2 </pre>

[insert image here]

wks01 setup
----
* bootup wks01 and sign in with default champlain credentials
* go to control panel, system and security, system, change settings.
* change computer description to wks01-yourname, in this case wks01-emilie.
* you can check that this has effectively worked by using ''whoami'' in cmd prompt.

create admin user for wsk01:
* open start, and type in the search <pre>lusrmgr.msc</pre> it will only show up when you type out the entire thing.
* right click users, create new user. (emilie.resca-loc)
* right click your new user and go to properties, member of, then add it to administrators.
* you can disable champuser if you like

static ip address for wks01:
<pre>10.0.5.100</pre>
netmask:
<pre>255.255.255.0</pre>
gateway & DNS (your firewall ip)
<pre>10.0.5.2</pre>

[UNDER CONSTRUCTION]
-----
