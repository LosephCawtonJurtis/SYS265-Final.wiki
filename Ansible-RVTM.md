**#11 Requirement/POC**

1/ Anthony Bonacorsi

use Ansible to add a apt package

**Test**

on docker-1 use tree

**Expected Results**

tree will run because it was installed by ansible

**Actual Results**

**PASS/FAIL**

***
**#12 Requirement/POC**

1/ Anthony Bonacorsi

Use Ansible to add a yum package

**Test**

Use tree on one of the Ansible on util

**Expected Results**

tree will run because it was installed by ansible

**Actual Results**

**PASS/FAIL**

***



**#13 Requirement/POC**

1/ Anthony Bonacorsi

Use ansible to add a linux user

**Test**

login into the user created by the yml fungi on util

**Expected Results**

user fungi will be able to login on util

**Actual Results**

**PASS/FAIL**

***

**#14 Requirement/POC**

1/ Anthony Bonacorsi

use Ansible to add a windows domain user

**Test**

login into the domain user John on wks-1 or 2

**Expected Results**

user john will be able to login to the sys.local domain

**Actual Results**

**PASS/FAIL**

***

**#4 Requirement/POC**

1/ Anthony Bonacorsi

Ansible application installed on util

**Test**

show the webmin ui on wks-1 or 2 by going to https://util.sys.local:10000 and login with root

**Expected Results**

Webmin will be running so the site will be acceptable at port 10000 and root user will be able to login

**Actual Results**

**PASS/FAIL**

***
