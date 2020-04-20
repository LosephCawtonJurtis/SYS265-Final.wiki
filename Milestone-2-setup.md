DHCP1 setup

Create wheel user
* useradd controller
* passwd controller
* usermod -aG wheel controller

Networking

* Sudo nmtui
* Ipv4 configuration set to manual
* Set addresses 10.0.5.7/24
* Gateway 10.0.5.1
* Dns servers 10.0.5.2, 10.0.5.3
* Search domain sys.local
* Enable automatically connect
* Set hostname dhcp1

Install dhcp - Sudo yum install dhcp -y
* Sudo -i
* Vim /etc/dhcp/dhcpd.conf

[dhcp1 conf](https://github.com/LosephCawtonJurtis/SYS265-Final/blob/master/dhcp1%20dhcpd.conf)

enable DHCPD service
* Systemctl start dhcpd
* systemctl status dhcpd
* systemctl enable dhcpd

Prepare the firewall
* firewall-cmd --add-service=dhcp --permanent
* firewall-cmd --reload
* firewall-cmd --list-all

dhcp2
* create wheel user controller again
* same network config except 10.0.5.8/24 is the address
* install dhcp, Open the .conf again and add this file with a different scope

[dhcp2 conf](https://github.com/LosephCawtonJurtis/SYS265-Final/blob/master/dhcp2%20dhcpd.conf)


On mgmt02

"adduser controller" "usermod -aG sudo controller"

Open hostname and hosts file change ubuntu to mgmt-2

Sudo vi /etc/hostname

Sudo vi /etc/hosts

Then enter this command and your hostname should be changed without a reboot

sudo hostname mgmt-2

On util

“adduser controller” “usermod -aG wheel controller”

Nmtui turned on automatically connect and set hostname to util

For util to join the domain you need to install some help

sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

sudo realm join --user=sysadmin@sys.local sys.local

On mgmt-2 will be our ansible manager

sudo apt-add-repository ppa:ansible/ansible

sudo apt-get update

sudo apt-get install sshpass ansible -y

sudo apt-get install python-pip python-setuptools -y

sudo pip install wheel pywinrm pywinrm[kerberos]










