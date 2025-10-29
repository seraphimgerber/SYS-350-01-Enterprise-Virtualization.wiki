This week we will wipe our ESXi Host and install Windows Server 2019 (GUI) in its place.  You can run HyperV on Server Core but you still need another Windows Host to manage it.  We will therefore use the Desktop Experience. One of the major challenges will be to get the enormous ISO image deployed to our superX server. A USB thumb drive makes the most sense.

## Part 1: Wiping ESXi and installing Windows Server 2019

Step 1: Made a bootable USB with Rufus using the ISO from our Cyber-Share drive

<img width="456" height="581" alt="{E6048DF0-D2F6-4C0E-9D79-157280B50CC3}" src="https://github.com/user-attachments/assets/9785669c-ebd1-446a-9821-52fa501dc418" />

Step 2: Plugged into the server, booted from the USB, formatted the drive, then installed

<img width="619" height="358" alt="{C75B758D-AD7D-4AFB-A285-F7919669F49C}" src="https://github.com/user-attachments/assets/9172f08c-c530-4b55-8488-288fbb26fcc3" />

Step 3: Configured a static IP address

<img width="368" height="267" alt="image" src="https://github.com/user-attachments/assets/0d504ec5-1e38-4891-a596-9b12be9f4739" />

Step 4: Installed HyperV using default configurations

<img width="489" height="302" alt="image" src="https://github.com/user-attachments/assets/6060d696-b3c9-4b26-bb47-a6a9bcc0f8f1" />

Step 5: 