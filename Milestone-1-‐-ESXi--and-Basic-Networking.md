You have been assigned your own physical server, located in a tiny data center in Freeman. You will be assigned your own individual SuperMicro server and emailed operator credentials. Your job will be to access and install ESXi 8x on this server and deploy basic services such as networking, firewall, and a management virtual machine.

## Installing ESXi

1. Created bootable ESXi USB using RUFUS + ESXi ISO
2. Someone already installed ESXi on my server and didn't wipe it so I had to enter the boot menu, boot from my USB, and upgrade + overwrite the installation
<img width="454" height="254" alt="{55C06A2F-565C-40ED-9E37-EAF1FD4B188D}" src="https://github.com/user-attachments/assets/7c3a8f85-64df-4645-b832-674b0fb79e36" />

3. It was booting from the wrong drive the whole time so I had to go into the Boot Menu and manually pick the drive I wanted to boot from
4. Next, I configured the management network using my assigned IP + the assigned gateway for our network
<img width="622" height="284" alt="{99596A25-BE5C-478E-A00C-B57FD5B5187A}" src="https://github.com/user-attachments/assets/07d5b454-1054-4209-87af-d8488646dd42" />

5. 