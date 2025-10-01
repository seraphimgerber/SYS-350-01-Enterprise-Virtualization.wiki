The goal: Build out additional VMs and virtual networking to give our infrastructure some depth for future labs. We will create a MGMT and DMZ network in addition to our SYS350 LAN. We will add a new ubuntu host to MGMT and web hosts into the DMZ and move our MGMT box into the MGMT network. In addition, we will need to add firewall rules to Pfsense in order to ensure traffic is flowing where needed and blocking where not needed.

## New Virtual Networks

1. Added two new virtual switches, MGMT and DMZ, then added port groups
<img width="1234" height="255" alt="image" src="https://github.com/user-attachments/assets/f0f0c5e1-9455-4655-9133-1d476c470a2b" />

2. Connected the two new adapters to the pfsense firewall VM
<img width="823" height="194" alt="image" src="https://github.com/user-attachments/assets/e649538f-f53e-41f9-8bc6-34d9eb275f12" />

3. Assigned interfaces and IP addresses in pfsense
<img width="536" height="113" alt="{9BDB632D-5A1E-48F4-885A-36D632319A02}" src="https://github.com/user-attachments/assets/f70a0a56-af9d-4500-bd44-3279fc98cbd1" />

## Create web01

1. Created the new VM using the ESXi interface, launched it and installed xubuntu
2. 

## Create Ubuntu Backup

1. Created the new VM using the ESXi interface, launched it and installed xubuntu

## Troubleshooting

When I attached the new network adapters to the pfsense box, it shuffled the order of the interfaces in the menu, which made me lose Internet connection. Make sure that when you add the two new adapters, that you verify the MAC addresses match the interface you're assigning it to. 