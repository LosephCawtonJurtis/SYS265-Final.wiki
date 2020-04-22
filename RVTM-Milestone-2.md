### #1 Requirement/POC
1/ Anthony Bonacorsi

MGMT and nodes can communicate via ansible command

### Test

on mgmt-2 in the ansible directory enter these commands 

ansible linux -m ping -i inventory.txt

ansible windows -i inventory.txt -m win_ping --ask-pass

### Expected Results

All machines will successfully respond

### Actual Results

### PASS/FAIL


***
### #2 Requirement/POC

1/ Anthony Bonacorsi

Util is in the domain

### Test

Login into sysadmin@sys.local and perform a sudo command

### Expected Results

sysadmin as the domain controller will be able to perform the command

### Actual Results

### PASS/FAIL


***
### #3 Requirement/POC

1/ Anthony Bonacorsi

DHCP is redundant

### Test

Power off the DHCP node that wks-1 is connected to then on wks-1 ipconfig /release then ipconfig /renew

### Expected Results

wks-1 will be receive an IP from the other DHCP node

### Actual Results

### PASS/FAIL