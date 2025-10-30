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

Step 5: Configured two virtual switches 

<img width="704" height="415" alt="{303B5105-A5BB-4F2C-AE94-46ED38226315}" src="https://github.com/user-attachments/assets/b31fee98-a614-4845-99a7-b050e77c0eea" />

Step 6: Installed Chrome using Powershell

<img width="835" height="499" alt="{2A8304A8-C046-484E-AEA6-DB665CC5A1D0}" src="https://github.com/user-attachments/assets/00b89405-3fdc-4781-99f7-f066c124bba4" />

Step 7: Installed WAC

<img width="681" height="564" alt="{EE0777CE-0B2E-4EBD-BF21-1BD604B60838}" src="https://github.com/user-attachments/assets/d8191915-b6d7-4789-85f8-5438f16734a2" />

Step 8: Went to the browser

<img width="845" height="352" alt="{E11481E1-4424-4ADF-9D34-AE26D52BAE5A}" src="https://github.com/user-attachments/assets/3d5adacd-e9ce-43ad-a84c-94adf746a13a" />

Step 9: Made and installed a pfsense VM

<img width="813" height="596" alt="image" src="https://github.com/user-attachments/assets/3d44edbe-95d1-4adb-ade0-886d9ee062e2" />

Step 10: Configured the pfsense firewall with proper IPs

<img width="633" height="290" alt="image" src="https://github.com/user-attachments/assets/ca9a34a2-cede-41bd-89d7-d0b17fd6abc0" />

Step 11: Imported the Windows 11 VM and hit a quick ipconfig /release and /renew to get the IP
