Wiping our esxi servers, we are going to build a Xubuntu based virtualization host. We are using a GUI on Xubuntu or Ubuntu as many of the single host tools only listen on localhost and it's nice to have a browser available to use on the host.

## Part 1: Install Ubuntu on Super

Step 1: Made a bootable USB using Rufus, I used the ubuntu-25.10.desktop-amd64.iso

<img width="467" height="579" alt="{F70EF1F1-0BD6-4AE2-8109-A20DFD637128}" src="https://github.com/user-attachments/assets/ac4a7b78-1bea-44ac-a743-64ca85372c20" />

Step 2: Plugged in to my server, logged in to Super, connected to IPMI and launched iKVM

Step 3: Hit a quick reboot, entered boot manager, and booted from the USB

<img width="428" height="289" alt="{E9B7AAF9-28FE-43FD-94C6-631C815FF1C3}" src="https://github.com/user-attachments/assets/dda27b03-8d08-4cd8-94f9-761cdbe056ac" />

Step 4: Went through the process to install Ubuntu, used default settings for everything except connecting to Wifi 

<img width="531" height="367" alt="{40BB8CFE-59ED-41F7-B1DD-560F4213B412}" src="https://github.com/user-attachments/assets/a8afac66-e6cd-4270-bf30-cf2fe16c623b" />

<img width="535" height="214" alt="{CDFBB40A-9D0B-4831-87DE-7A9C831C59AF}" src="https://github.com/user-attachments/assets/0e796cdc-391d-4d6f-9065-c361853fa692" />

Step 5: 