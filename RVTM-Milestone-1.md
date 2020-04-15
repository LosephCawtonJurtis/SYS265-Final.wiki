**#1 Requirement/POC**

1/ Christopher Adkins

Ws1 and Ws2 are domain joined

Redundant ADDS

**Test**

On the vsphere client show the powering off of DC1

Then bring up web consoles for ws1 and  ws2 

Login into a  domain account on ws1 and ws2

**Expected Results**

Despite losing DC1 logging in ws1 and ws2 as a domain user will work because DC2 is running as a redundancy

**Actual Results**

after AD-01 was taken down AD-02 was able to take over the domain

**PASS/FAIL**

pass

***

**#2 Requirement/POC**

1/Christopher Adkins

Routing works

**Test**

Ping hosts by via cmd line or powershell

**Expected Results**

Each system is able to send reply packets

**Actual Results**

All pinged systems replied

**PASS/FAIL**

pass

## Setup Process:
[[Milestone 1 setup]]

