sudo systemctl restart sshd

Overview
-----
This week’s lab focused on configuring SNMP services across multiple systems, including fw01, web01, ad01, and a network monitoring system (nmon01). The goal was to enable effective network monitoring by querying SNMP properties from these systems using nmon01.

Configuring SNMP on fw01
----
* Accessed the pfSense web GUI.
* Enabled SNMP under "Services > SNMP".
* Configured the SNMP Daemon settings:
* Polling Port: 161
* System Location: Lakeside
* System Contact: Emilie Resca
* Community String: SYS265
* Binding Interface: LAN 
Restarted the SNMP service via the GUI to apply changes.

Had to research the last step, but it can be restarted via systemctl as well.

Setting Up nmon01 for Monitoring
----

* Assigned IP 10.0.5.11/24 and configured DNS settings.
* Updated the hostname to nmon01-myname.
* Ensured root SSH was disabled and managed the system via a named sudo account.
* Installed the SNMP client (snmpwalk) for querying SNMP properties.
* Installing and Testing SNMP on web01

Enable SNMP on web01 and configure a custom snmpd.conf.
----
* Installed SNMP Daemon (snmpd) on web01.
* Backed up the default /etc/snmp/snmpd.conf file.
* Created a new configuration file with the following content:
* rocommunity public
* syslocation ServerRoom
* syscontact MyName
* Enabled and started the snmpd service.
* Opened port 161/udp on the firewall permanently using ufw.
* Queried web01 from nmon01 using snmpwalk.


Configuring SNMP on ad01
----

* Installed the SNMP feature via Server Manager on mgmt01.
* Adjusted the firewall settings to enable "Remote Event Log Management".
* Configured SNMP Security settings:
* Added the SYS265 community string.
* Restricted access to queries from nmon01.
* Restarted the SNMP service to apply settings.
* Challenges: Initially encountered remote management errors due to firewall restrictions but resolved them by enabling the necessary firewall group.
* Packet Capture Between nmon01 and web01

Capture SNMP packets using tcpdump on web01.
----
* Ran tcpdump on web01 to listen on port 161, capturing 10 packets in ASCII format.
* Queried web01 from nmon01 to generate SNMP traffic.

Observations: Clear-text community strings were visible in the packet capture, highlighting the need for encrypted SNMP versions like SNMPv3.



Research:
-----
SNMP (Simple Network Management Protocol) is a protocol used for monitoring and managing devices on a network.
Key Learning: Community strings (e.g., public) are like passwords for SNMP; they must be kept secure. Using SNMPv3, which supports encryption, mitigates the risk of clear-text strings.
Firewall Configuration for SNMP

Learned to open specific ports (161/udp) on Linux systems using ufw and on Windows via PowerShell.
Improperly configured firewalls can block SNMP traffic, leading to monitoring failures.
Packet Capture and Security Implications

Using tcpdump, I observed how SNMPv2 transmits data, including community strings, in clear text.
Researched SNMPv3, which encrypts both data and credentials, making it more suitable for secure environments.

