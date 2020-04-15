### Networking:

    Gateway: 10.0.5.1
    Windows AD-1: 10.0.5.2
    Windows AD-2: 10.0.5.3
    Windows Mgmt-1: 10.0.5.4
    Windows Workstation-1: 10.0.5.5
    Windows Workstation-2: 10.0.5.6
	
### FW-1 Setup
   ###  Server Side
*  Set WAN interface to em0 and IP to 10.0.17.35
*  Set LAN interface to em1 and IP to 10.0.5.1
*  Set Upstream to 10.0.17.2
*  No Vlans, no IPV6, do not revert to http

###  Web Config
*     Set hostname FW-1
*     Uncheck the box blocking RFC 1918 
*     Set Primary DNS to 8.8.8.8
*     Set domain to sys.local

### Ad-01 Setup

    Basic Config:
    Run sconfig and set networking up, ip is set to 10.0.5.2/24 with default gateway of 10.0.5.1. Run updates then set 
    computer name to ad-1 and reboot the system.

### AD Domain Install
* Get-WindowsFeature AD-Domain-Services | Install-WindowsFeature
* Import-Module ADDSDeployment
* Install-ADDSForest
### Next create a new domain user
* New-ADUser -Name “sysadmin” 

    Check to make sure the user information correct by running > Get-ADUser sysadmin
    If the account creation worked enable the account with > Enable-ADAccount -Identity sysadmin
    Promote the account to an admin account with > Add-ADGroupMember ‘Domain Admins’ sysadmin

### WSK Config

   On both WKS one and two change the IP address to the listed addresses with the rest of the setting as shown in FG 1. 
   Change the computer name and then join the two systems to the SYS.local domain. Reboot the system and login to the 
   sysadmin domain account and check network connectivity between all the systems. 
   Redundant AD Domain Controller Config

   To use AD-2 as a redundant controller we simply have to join it to the existing domain, promote it to the existing 
   domain and add the ip of the system as the secondary dns server for the workstations shown in FG.1.

   The following commands will install and join it to the domain: 

 `start powershell`

 `New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 10.0.5.3 -DefaultGateway 10.0.5.1 -AddressFamily IPv4 -PrefixLength 24`

 `Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 10.0.5.1`

 `Install-WindowsFeature ad-domain-services -IncludeManagementTools`

 `Install-ADDSDomainController  -DomainName "sys.local" -InstallDNS:$True -credential (get-credential)`





### Demonstration:
https://drive.google.com/open?id=1G-f2lo8ytn6aNdN0QqTE0EoLMplNJcZY
