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

Util is domain joined

### Test

Login into the domain controller on util

### Expected Results

sysadmin as the domain controller will be able to login to util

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

# [test video](https://drive.google.com/file/d/1-Z2P7LKt2wqVbB0KPv-ykwGYyOQjyIwV/view)