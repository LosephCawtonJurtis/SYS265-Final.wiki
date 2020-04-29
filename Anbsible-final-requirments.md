# Installing yum and apt packages with ansible

### On mgmt-2 navigate to your ansible roles directory

cd ~/ansible/roles

vi apt.yml

[install apt playbook](https://github.com/LosephCawtonJurtis/SYS265-Final/blob/master/apt.yml)

vi yum.yml

[install yum playbook](https://github.com/LosephCawtonJurtis/SYS265-Final/blob/master/yum.yml)

### Now run your play books

ansible-playbook -i inventory.txt roles/yum.yml

ansible-playbook -i inventory.txt roles/apt.yml

# Adding users

### Now we are going to add a Windows domain user to do this we need to update inventory.txt

vi inventory txt

[my inventory.txt](https://github.com/LosephCawtonJurtis/SYS265-Final/blob/master/inventory3.txt)

### Then we create a yml called win_user

vi roles/win_user.yml

### then run it

ansible-playbook -i inventory.txt roles/win_user.yml --ask-pass

### You can of course add linux users too

### ansible doesnt allow unprotected passwords so you have to hash it first use mkpasswd it will prompt you with a password to hash

mkpasswd --method=sha-512

vi roles/linux_user.yml

### then run it

ansible-playbook -i inventory.txt roles/linux_user.yml 

# Installing a application with Ansible

### install webmin from ansible galaxy

ansible-galaxy install semuadmin.webin -p roles/

### create yml file

vi roles/webmin.yml

[ playbook webmin.yml](https://github.com/LosephCawtonJurtis/SYS265-Final/blob/master/webmin.yml)





