---

## Lab Overview

In this lab I setup the WAZZUHHH server and setup web01 as an agent for the Wazuh server.

![download](https://github.com/user-attachments/assets/6af52189-5790-4420-88aa-4b6f4dbbae73)

---

<details>
<summary><b>Step 1: Start Wazuh Agent on Wazuh Workstation</b></summary>

For a single node installation on Wazuh, run the following command on your Wazuh server. This step will take a while.
<img width="624" height="52" alt="image" src="https://github.com/user-attachments/assets/b59afa0b-7e3f-4117-b3ff-4a562e974f56" />

The -i is added to ignore minimum requirements of 2CPU and 4 GB RAM which our workstations do not have.

Once this step is complete you can access the web configuration from mgmt01 at your web01 ip address (https://172.16.200.10). MAKE SURE you make note of your admin login and password as it shows up at the bottom of the installation syntax. It will be very long and annoying so you should use a password manager, as you cannot change the password (error: admin is "read-only").

</details>



---

<details>
<summary><b>Step 2: Setup WAZUH agent on web01</b></summary>

### On mgmt01:
1. Find the group screen in Wazuh web config and create a group named Linux
2. Find the agents screen and Deploy a new Agent with following config:
* Redhat/CentoS
* CentOS 6 or higher (Note, it will work on Rocky)
* x86_64
* 172.16.200.10
* Linux
* This will give you syntax for a command that you can run on Web01 to install the agent, but first … 
* Install chkconfig on web01
* Then run the wazuh provided commands on web01 
* Use the systemctl commands provided by Wazuh to Start the Wazuh agent on web01

You can now see the registered web01 agent on the Agents screen.

</details>

---

<details>
<summary><b>Step 3: Attempt an ssh login from mgmt01 to web01 using an invalid user to generate logs. </b></summary>

As stated above. You can find the logs under Security Events. They will show the attempted logins.

</details>

---

Last deliverable: 
Wazuh agent files can be found in /var/ossec on the Wazuh workstation but will need special permission (access as root) to be accessed. The configuration of this directory is very expansive and using the tree command did not cover it as there was too much. The ossec directory contains multiple sub directories including: 
* active-response
* agentless
* api
* backup
* bin
* etc
* framework
* integrations
* lib
* loss
* queue
* stats
* tmp
* var
* wodles
