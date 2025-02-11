Goal: Setup a Docker Server with Ubuntu 20.04 Cloud Server (10.0.5.12)

----

Configure LAN Network Adapter for docker01

Create a Snapshot

Log in as champuser

Network Configuration
----

Change user password:

sudo passwd champuser

Configure netplan:

cd /etc/netplan
sudo vi 00-installer-config.yaml

Apply netplan changes:

sudo netplan apply
ip addr
ip route show

Hostname Configuration
-----

Change hostname:

sudo vi /etc/hostname

Change ubuntu to docker01-emilie

Update hosts file:

sudo vi /etc/hosts

Ensure preserve_hostname is set to TRUE

Reboot the system:

sudo systemctl reboot

Named Sudo User Setup
----
Create a new user and grant sudo privileges:

sudo adduser emilie
sudo usermod -aG adm emilie
sudo adduser emilie sudo

Verify user groups:

id emilie
su - emilie

Disable SSH Root Login
----
Edit SSH configuration:

sudo vi /etc/ssh/sshd_config

Change PermitRootLogin yes to PermitRootLogin no

Restart SSH service:

service ssh restart
service ssh start

Join Docker to the Realm
----
Install realm tools:

sudo apt-get install realmd

Discover the domain:

realm discover emilie.local

Install required packages:

sudo apt update
sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit

Join the realm:

sudo realm join emilie.local

Install Docker
----
Update system and install dependencies:

sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common

Add Docker’s official GPG key and repository:

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"

Install Docker and verify installation:

sudo apt install docker-ce
sudo systemctl status docker

Add user to Docker group:

sudo usermod -aG docker emilie
su - emilie
groups

Docker Setup p2
-----

View system-wide Docker info:

docker info

Run Docker Hello World

sudo docker run hello-world

Install Docker-Compose

Download and install Docker-Compose:

sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

Verify installation:

docker-compose --version

Test Docker with Arch Linux Container
-----
Print current Ubuntu version:

cat /etc/lsb-release

Print kernel version:

uname -a

Run an Arch Linux container:

docker run -it archlinux /bin/uname -a

Docker Web Application
-----
Run a simple Python web app in Docker:

docker run -d -P training/webapp python app.py

Check running containers:

docker ps

Docker Networking

Enable and configure UFW firewall:

sudo ufw enable
sudo ufw allow 32768
sudo ufw allow OpenSSH
sudo ufw reload
sudo ufw status

Deploy Dockerized WordPress

Clone and configure WordPress Docker Compose setup:
-----
services:
  db:
    image: mariadb:10.6.4-focal
    command: '--default-authentication-plugin=mysql_native_password'
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=somewordpress
      - MYSQL_DATABASE=wordpress
      - MYSQL_USER=wordpress
      - MYSQL_PASSWORD=wordpress
    expose:
      - 3306
      - 33060
  wordpress:
    image: wordpress:latest
    ports:
      - 80:80
    restart: always
    environment:
      - WORDPRESS_DB_HOST=db
      - WORDPRESS_DB_USER=wordpress
      - WORDPRESS_DB_PASSWORD=wordpress
      - WORDPRESS_DB_NAME=wordpress
volumes:
  db_data:

Deploy using Docker Compose:

docker compose up -d
docker ps

Access docker from web application with http://docker01-emilie:32768/