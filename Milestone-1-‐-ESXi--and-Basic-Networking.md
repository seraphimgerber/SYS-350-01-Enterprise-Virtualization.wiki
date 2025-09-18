You have been assigned your own physical server, located in a tiny data center in Freeman. You will be assigned your own individual SuperMicro server and emailed operator credentials. Your job will be to access and install ESXi 8x on this server and deploy basic services such as networking, firewall, and a management virtual machine.

## Installing ESXi

1. Created bootable ESXi USB using RUFUS + ESXi ISO
2. Someone already installed ESXi on my server and didn't wipe it so I had to enter the boot menu, boot from my USB, and upgrade + overwrite the installation
<img width="454" height="254" alt="{55C06A2F-565C-40ED-9E37-EAF1FD4B188D}" src="https://github.com/user-attachments/assets/7c3a8f85-64df-4645-b832-674b0fb79e36" />

3. It was booting from the wrong drive the whole time so I had to go into the Boot Menu and manually pick the drive I wanted to boot from
4. Next, I configured the management network using my assigned IP + the assigned gateway for our network, configured DNS, then rebooted
<img width="419" height="113" alt="{E5CDFD62-EDF4-43CD-9790-CCEC3426C6EA}" src="https://github.com/user-attachments/assets/19f15141-8806-4850-af5a-e29a8f0ffa04" />

Now I'm able to log in via the IP I assigned.

5. 