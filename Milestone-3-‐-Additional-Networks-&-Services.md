The goal: Build out additional VMs and virtual networking to give our infrastructure some depth for future labs. We will create a MGMT and DMZ network in addition to our SYS350 LAN. We will add a new ubuntu host to MGMT and web hosts into the DMZ and move our MGMT box into the MGMT network. In addition, we will need to add firewall rules to Pfsense in order to ensure traffic is flowing where needed and blocking where not needed.

## New Virtual Networks

1. Added two new virtual switches, MGMT and DMZ, then added port groups
<img width="1234" height="255" alt="image" src="https://github.com/user-attachments/assets/f0f0c5e1-9455-4655-9133-1d476c470a2b" />

2. Connected the two new adapters to the pfsense firewall VM
<img width="823" height="194" alt="image" src="https://github.com/user-attachments/assets/e649538f-f53e-41f9-8bc6-34d9eb275f12" />

3. 