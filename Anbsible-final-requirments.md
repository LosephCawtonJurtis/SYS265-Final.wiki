On mgmt-2 navigate to your ansible roles directory

cd ~/ansible/roles

vi apt.yml

[install apt playbook](https://github.com/LosephCawtonJurtis/SYS265-Final/blob/master/apt.yml)

vi yum.yml

[install yum playbook](https://github.com/LosephCawtonJurtis/SYS265-Final/blob/master/yum.yml)

go back to the ansible directory

cd ..

Now run your play books

ansible-playbook -i inventory.txt roles/yum.yml

ansible-playbook -i inventory.txt roles/apt.yml

