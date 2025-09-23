In Milestone 2, we are going to attempt to complete all of the typically slow housekeeping procedures such as AD installation, vCenter installation & update, and licensing that are a necessary part of our enterprise. Be prepared to kick off a task, get a cup or two of coffee, walk the dog, do some journaling. Come back to the console every 15 minutes to interact as necessary to complete the long running process you are working on. It is imperative you have this lab complete before the next milestone begins.

## Building DC01-5

1. Uploaded two new ISOs (WinServer 2019 and VCSA) to the ISOs folder in datastore2
2. Created a new DC01-5 VM following the given specs
3. Ran sconfig and sysprepped the box
4. Installed VMWare Tools in esxi
<img width="465" height="201" alt="{6F84A073-B98C-477A-9206-C2773E2FAFD9}" src="https://github.com/user-attachments/assets/ca212c77-b98f-48c8-947b-3b721e585584" />

5. Finished sysprepping and snapshotted the base 
6. Configured all necessary networking
<img width="343" height="286" alt="{A9CF0176-FE35-4169-B613-2EB05BB4EA83}" src="https://github.com/user-attachments/assets/e0eafe54-81d1-4122-b0af-0c4afbc1bab4" />

7. Added ADDS/DNS using Server Manager > Add roles and features > Server Roles > Check Active Directory Domain Services and DNS Server > Install
<img width="490" height="327" alt="{C29DFA8A-44AF-41E0-9D27-F0209CCEEDED}" src="https://github.com/user-attachments/assets/135deb46-a071-4ca4-bfd1-994982e95140" />

8. Created a forest and promoted the server to a domain controller
<img width="743" height="340" alt="{7A899DA8-4912-47FD-B94D-4CD8CB35CD53}" src="https://github.com/user-attachments/assets/21719afd-7cf1-46eb-8383-ee62bd10da93" />

9. Created a seraphim-adm admin user from Server Manager > Active Directory Users and Computers > seraphim.local > Users > New > User, then added to Domain Admins and Enterprise Admins
<img width="267" height="204" alt="{B9B0AE2C-E8FE-427B-9288-CBE43045E6CE}" src="https://github.com/user-attachments/assets/e852ef9b-d6c5-41b8-a558-5338fd572382" />

10. Created A records and PTR records for the pfsense firewall, mgmt box, DC01, Super5, and vCenter using the DNS Manager

## vCenter Installation

1. Added vcenter.seraphim.local to DNS A records and /etc/hosts, verified with nslookup
2. Synced up the ESXI host with the NTP server by going to Hosts > Manage > Time & Date > NTP Server > set to start/stop with hosts and pool.ntp.org
3. Mounted VSCA ISO on MGMT01-5
4. In MGMT01-5, went to /media/user/VMWare VCSA/vcsa-ui-installer/lin64/ and ran ./installer
5. Went through all the necessary configuration settings as instructed and waited for it to deploy
<img width="925" height="206" alt="{61C33791-A4A0-49F7-A83E-095612DE38A6}" src="https://github.com/user-attachments/assets/c8dfc400-bc45-4b3d-84f7-ff0ebc2339e3" />

6. Accessed the vcenter management site and logged in to my root account
<img width="570" height="306" alt="{7764D9D6-4832-4B3A-84C8-4C8A1947DFC4}" src="https://github.com/user-attachments/assets/1d1dc9cd-912e-48ca-bf1b-1b353f8faf31" />

7. Followed the setup wizard with the given configurations
<img width="811" height="484" alt="{7FF2C704-3C8F-4455-9A60-67158D44FFD9}" src="https://github.com/user-attachments/assets/5dd7ec28-37d1-446d-98f2-3be134a0f917" />

8. Waited for deployment again
<img width="878" height="188" alt="{443B1298-3B9C-4FA0-830A-20ACDA8D99E9}" src="https://github.com/user-attachments/assets/68346c82-db74-450f-a25f-8804379abc8e" />

9. In vcenter.seraphim.local, logged in to administrator@vsphere.local and made a new datacenter called SYS350
<img width="569" height="260" alt="{44CE87A6-9B2D-4859-A0B9-27FD2FDD8593}" src="https://github.com/user-attachments/assets/b978263b-9fdd-4db2-acec-15d2b7c70850" />

10. Added Super5 as a host
<img width="536" height="180" alt="{777883AD-8087-4074-9955-B5DB55C10EEC}" src="https://github.com/user-attachments/assets/3c148ba9-a19d-407d-bec7-d5fed449aed7" />


