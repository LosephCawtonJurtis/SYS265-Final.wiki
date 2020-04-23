# DHCP1 setup

### Create wheel user
* useradd controller
* passwd controller
* usermod -aG wheel controller

### Networking

* Sudo nmtui
* Ipv4 configuration set to manual
* Set addresses 10.0.5.7/24
* Gateway 10.0.5.1
* Dns servers 10.0.5.2, 10.0.5.3
* Search domain sys.local
* Enable automatically connect
* Set hostname dhcp1

### Install dhcp 
* Sudo yum install dhcp -y
* Sudo -i
* Vim /etc/dhcp/dhcpd.conf

[dhcp1 conf](https://github.com/LosephCawtonJurtis/SYS265-Final/blob/master/dhcp1%20dhcpd.conf)

### enable DHCPD service
* Systemctl start dhcpd
* systemctl status dhcpd
* systemctl enable dhcpd

### Prepare the firewall
* firewall-cmd --add-service=dhcp --permanent
* firewall-cmd --reload
* firewall-cmd --list-all

### setup password-less sudo

* sudo vi /etc/sudoers.d/sys265

* add the line "controller    ALL=(ALL)    NOPASSWD: ALL"

# dhcp2
* create wheel user controller again
* same network configuration except 10.0.5.8/24 is the address
* same firewall-cmds
* install dhcp, Open the .conf again and match the dhcp2 file which has a different scope
[dhcp2 conf](https://github.com/LosephCawtonJurtis/SYS265-Final/blob/master/dhcp2%20dhcpd.conf)

### setup password-less sudo
* sudo vi /etc/sudoers.d/sys265
* add the line "controller    ALL=(ALL)    NOPASSWD: ALL"

# Mgmt02 setup
### Network config with netplan
* vi /etc/netplan/50-cloud-init.yaml
* sudo netplan apply
* [50-cloud-init.yaml](https://github.com/LosephCawtonJurtis/SYS265-Final/blob/master/mgmt-2%2050-cloud-init.yaml)

### Create user controller
"adduser controller" 
"usermod -aG sudo controller"

### Open hostname and hosts files to change host from ubuntu to mgmt-2
* Sudo vi /etc/hostname
* Sudo vi /etc/hosts
* Reboot

# Util setup

### add controller
* “adduser controller” 
* “usermod -aG wheel controller”

### Network configured by dhcp jut turn on the interface
* Nmtui turned on automatically connect and set hostname to util

### For util to join the domain you need to install some help
* sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd
* sudo realm join --user=sysadmin@sys.local sys.local

### setup for password-less use
* sudo vi /etc/sudoers.d/sys265
* add the line "controller    ALL=(ALL)    NOPASSWD: ALL"

# Docker-1 setup
### add controller
* “adduser controller” 
* “usermod -aG wheel controller”

### Change hostname from ubuntu to docker-1
* sudo nano /etc/hostname
* sudo nano /etc/hosts
* sudo reboot

### setup for password-less sudo
* sudo vi /etc/sudoers.d/sys265
* add the line "controller    ALL=(ALL)    NOPASSWD: ALL"

# mgmt-2 is going to be our ansible manager
* sudo apt-add-repository ppa:ansible/ansible
* sudo apt-get update
* sudo apt-get install sshpass ansible -y
* sudo apt-get install python-pip python-setuptools -y
* sudo pip install wheel pywinrm pywinrm[kerberos]

### setup a rsa key for pass-wordless login for ansible nodes keep the default directory and add a password of your choice
* ssh-keygen -t rsa -C "sys265" 

### check that ssh agent is working and then copy the keys to the linux nodes
* Eval $(ssh-agent)
* ssh-copy-id ~/.ssh/id_rsa.pub controller@dhcp1
* ssh-copy-id ~/.ssh/id_rsa.pub controller@dhcp2
* ssh-copy-id ~/.ssh/id_rsa.pub controller@util
* ssh-copy-id ~/.ssh/id_rsa.pub controller@docker-1
* ssh-add -t 14400000

### Now go into your home directory and setup one for ansible
* cd ~
* mkdir -p ansible/roles
* cd ansible/

### inventory.txt should look like this for now [inventory.txt](https://github.com/LosephCawtonJurtis/SYS265-Final/blob/master/inventory1.txt)

* vi inventory.txt 

### check ansible with a couple commands

* ansible all -m ping -i inventory.txt
* ansible all -a id -i inventory.txt

# Now for ansible on windows On mgmt-1 open a elevated powershell and enter these commands

* Wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1
### check it and then unblock the files
* ls .\ansible.ps1
* unblock-file .\ansible.ps1
### check again
.\ansible.ps1 -Verbose

# dfs1 and dfs2 

### They need to be joined to the domain and be given their hostnames this can be done in the sconfig menu once they are rebooted open powershell and get ansible for each of them

* “Wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1”
### Check and unblock
* ls .\ansible.ps1
* unblock-file .\ansible.ps1
### check again
* .\ansible.ps1 -Verbose

### Ok now that we have our nodes set we can go back to mgmt-2's ansible directory and update the inventory.txt file

[updated inventory.txt](https://github.com/LosephCawtonJurtis/SYS265-Final/blob/master/inventory2.txt)





