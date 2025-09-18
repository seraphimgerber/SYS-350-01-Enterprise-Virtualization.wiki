You have been assigned your own physical server, located in a tiny data center in Freeman. You will be assigned your own individual SuperMicro server and emailed operator credentials. Your job will be to access and install ESXi 8x on this server and deploy basic services such as networking, firewall, and a management virtual machine.

## Installing ESXi

1. Created bootable ESXi USB using RUFUS + ESXi ISO
2. Someone already installed ESXi on my server and didn't wipe it so I had to enter the boot menu, boot from my USB, and upgrade + overwrite the installation
<img width="454" height="254" alt="{55C06A2F-565C-40ED-9E37-EAF1FD4B188D}" src="https://github.com/user-attachments/assets/7c3a8f85-64df-4645-b832-674b0fb79e36" />

3. It was booting from the wrong drive the whole time so I had to go into the Boot Menu and manually pick the drive I wanted to boot from
4. Next, I configured the management network using my assigned IP + the assigned gateway for our network, configured DNS, then rebooted
<img width="419" height="113" alt="{E5CDFD62-EDF4-43CD-9790-CCEC3426C6EA}" src="https://github.com/user-attachments/assets/19f15141-8806-4850-af5a-e29a8f0ffa04" />

Now I'm able to log in via the IP I assigned.

5. Then I configured my datastores. I added a folder on datastore2 for ISOs and uploaded a pfsense and xubuntu ISO
<img width="965" height="178" alt="{991BE631-C8E5-4DEA-9778-F01D359BA5EF}" src="https://github.com/user-attachments/assets/bc47b724-cca9-4c66-9c7b-bc2c9627a43d" />

6. I made a new virtual switch, removed the uplink, and added a port group
<img width="477" height="293" alt="{844BC30A-253D-481C-A81F-32FE8003E280}" src="https://github.com/user-attachments/assets/5abe1de3-ae6b-4c92-ae62-699a82119f63" />

7. I set up the pfsense VM based on the given specs, powered it off, and disconnected the ISO and swapped the CD to host. Then, I configured the networking for it
<img width="724" height="422" alt="{C43263A6-F48F-41F7-9E04-C4CB3BEA7785}" src="https://github.com/user-attachments/assets/8c1082c2-85bd-4f78-a097-dc2e497c85c1" />

8. I set up the xubuntu mgmt box and configured networking
9. Finished networking on the pfsense web interface, and now xubuntu can ping google!
<img width="544" height="228" alt="{EFDBCAA4-E9B7-4281-AD7A-7D4B282ABCE8}" src="https://github.com/user-attachments/assets/5010aff8-c7be-4341-9449-adb65cf8d1cb" />
