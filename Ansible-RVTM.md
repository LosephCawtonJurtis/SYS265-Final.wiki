**#11 Requirement/POC**

1/ Anthony Bonacorsi

use Ansible to add a apt package

**Test**

on docker-1 use tree

**Expected Results**

tree will run because it was installed by ansible

**Actual Results**

tree worked

**PASS/FAIL**

pass

***

**#13 Requirement/POC**

1/ Anthony Bonacorsi

Use ansible to add a linux user

**Test**

login into the user fungi created by Ansible on util

**Expected Results**

user fungi will be able to login on util

**Actual Results**

fungi was on util

**PASS/FAIL**

pass

***

**#12 Requirement/POC**

1/ Anthony Bonacorsi

Use Ansible to add a yum package

**Test**

Use tree on one of the Ansible on util

**Expected Results**

tree will run because it was installed by ansible

**Actual Results**

tree worked

**PASS/FAIL**

pass

***

**#14 Requirement/POC**

1/ Anthony Bonacorsi

use Ansible to add a windows domain user

**Test**

login into the domain user John on wks-1 or 2

**Expected Results**

user john will be able to login to the sys.local domain

**Actual Results**

john was able to login to the domain

**PASS/FAIL**

pass

***

**#4 Requirement/POC**

1/ Anthony Bonacorsi

Ansible application installed on util

**Test**

show the webmin ui on wks-1 or 2 by going to https://util.sys.local:10000 and login with root

**Expected Results**

Webmin will be running on util accessible at port 10000 and root user will be able to login

**Actual Results**

application was on util.syslocal:10000, root logged in to show ui

**PASS/FAIL**

pass

***
[ansible test video](https://drive.google.com/file/d/1t-sFbzm3oMXCIZGV3Eh8xsDjsvmkUeEx/view)
