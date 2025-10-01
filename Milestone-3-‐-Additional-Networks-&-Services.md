The goal: Build out additional VMs and virtual networking to give our infrastructure some depth for future labs. We will create a MGMT and DMZ network in addition to our SYS350 LAN. We will add a new ubuntu host to MGMT and web hosts into the DMZ and move our MGMT box into the MGMT network. In addition, we will need to add firewall rules to Pfsense in order to ensure traffic is flowing where needed and blocking where not needed.

## New Virtual Networks

1. Added two new virtual switches, MGMT and DMZ, by going to Networking > Virtual switches > Add standard virtual switch, and removing the uplink. Then added port groups in the same tab
<img width="1234" height="255" alt="image" src="https://github.com/user-attachments/assets/f0f0c5e1-9455-4655-9133-1d476c470a2b" />

2. Connected the two new adapters to the pfsense firewall VM
<img width="823" height="194" alt="image" src="https://github.com/user-attachments/assets/e649538f-f53e-41f9-8bc6-34d9eb275f12" />

3. Assigned interfaces and IP addresses in pfsense
<img width="536" height="113" alt="{9BDB632D-5A1E-48F4-885A-36D632319A02}" src="https://github.com/user-attachments/assets/f70a0a56-af9d-4500-bd44-3279fc98cbd1" />

## Create web01

1. Created the new VM using the ESXi interface, launched it and installed xubuntu, then disconnected the ISO and changed to Host Device
2. Configured network settings
<img width="330" height="112" alt="image" src="https://github.com/user-attachments/assets/90a2186c-ba54-4bda-963f-1233321b77b7" />

3. On mgmt01, went to my pfsense address and logged in. Navigated to Firewall > Rules > OPT1 > Add and made a rule that allowed DMZ to internet. Also made an identical one on OPT2 for MGMT
<img width="722" height="139" alt="image" src="https://github.com/user-attachments/assets/6f900d2a-25cc-48bb-8012-2ec0ca08f6a8" />

4. Installed the Apache Web Server using *sudo apt update* then *sudo apt install apache2 -y*. Then edited */var/www/html/index.html* with the contents for my webpage
<img width="324" height="131" alt="image" src="https://github.com/user-attachments/assets/08377027-98d1-41ce-9392-520a0ed518a5" />

5. Snapshotted the VM to save progress

## Create Ubuntu Backup

1. Created the new VM using the ESXi interface, launched it and installed xubuntu, then disconnected the ISO and changed to Host Device
2. Configured network settings
<img width="478" height="135" alt="image" src="https://github.com/user-attachments/assets/2fbb4285-3298-427d-93fd-50f9ba4d4aba" />

3. Snapshotted the VM to save progress

4. Also moved mgmt01 to the MGMT network
<img width="381" height="129" alt="image" src="https://github.com/user-attachments/assets/7aacb53b-913a-48c2-9a9a-8d375eddb94c" />

## Configure Firewall Settings

1. On mgmt01, return to the pfsense address. We already gave our DMZ and MGMT networks access to the Internet, but there are still a couple of rules we will need to configure here. MGMT and LAN need to be able to access DMZ, but DMZ should not be able to access MGMT or LAN. We also need to allow web (80, 443) from anywhere into DMZ
2. Navigated to Firewall > Rules > OPT1 > Add and added two new rules to block traffic from DMZ to LAN and the other to block traffic from DMZ to MGMT
<img width="719" height="298" alt="image" src="https://github.com/user-attachments/assets/a273abf5-a140-4475-8528-dd317d81a091" />

Make sure that the block rules are above the allow rule or else it won't work

3. Navigated to Firewall > Rules > WAN > Add and made a rule to allow HTTP to DMZ
<img width="714" height="236" alt="image" src="https://github.com/user-attachments/assets/acb32c68-deaf-41aa-b167-8975c28be7de" />

4. Applied all configurations and tested by trying to ping LAN, MGMT, and Internet from web01. LAN and MGMT should fail but Internet should succeed
<img width="331" height="275" alt="image" src="https://github.com/user-attachments/assets/0a721dfb-f10a-402f-9167-85254a5f747b" />

From mgmt01, you should also be able to access the web01 site
<img width="500" height="262" alt="image" src="https://github.com/user-attachments/assets/2fb38abf-1276-432c-b21e-5cd78b5f4163" />

## Network Map

<img width="958" height="849" alt="image" src="https://github.com/user-attachments/assets/5382119a-738a-4914-a42f-ccaa53841ae7" />

## Troubleshooting

When I attached the new network adapters to the pfsense box, it shuffled the order of the interfaces in the menu, which made me lose Internet connection. Make sure that when you add the two new adapters, that you verify the MAC addresses match the interface you're assigning it to. 