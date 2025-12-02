Wiping our esxi servers, we are going to build a Xubuntu based virtualization host. We are using a GUI on Xubuntu or Ubuntu as many of the single host tools only listen on localhost and it's nice to have a browser available to use on the host.

## Part 1: Install Ubuntu on Super

Step 1: Made a bootable USB using Rufus, I used the ubuntu-25.10.desktop-amd64.iso

<img width="467" height="579" alt="{F70EF1F1-0BD6-4AE2-8109-A20DFD637128}" src="https://github.com/user-attachments/assets/ac4a7b78-1bea-44ac-a743-64ca85372c20" />

Step 2: Plugged in to my server, logged in to Super, connected to IPMI and launched iKVM

Step 3: Hit a quick reboot, entered boot manager, and booted from the USB

<img width="428" height="289" alt="{E9B7AAF9-28FE-43FD-94C6-631C815FF1C3}" src="https://github.com/user-attachments/assets/dda27b03-8d08-4cd8-94f9-761cdbe056ac" />

Step 4: Went through the process to install Ubuntu, used default settings for everything except connecting to Wifi 

<img width="531" height="367" alt="{40BB8CFE-59ED-41F7-B1DD-560F4213B412}" src="https://github.com/user-attachments/assets/a8afac66-e6cd-4270-bf30-cf2fe16c623b" />

<img width="545" height="225" alt="{786CBDB1-7590-471C-9CB1-DC2FE11208CC}" src="https://github.com/user-attachments/assets/150017c3-a292-44cc-b012-720d4f10d76b" />

Step 5: Configured IP address and other information using nmtui

<img width="651" height="126" alt="{5F63C834-720C-4A36-9F8D-57D23F7E8A52}" src="https://github.com/user-attachments/assets/9c2d4105-e7ee-4cff-a928-5916c24e13ad" />

Step 6: Installed xrdp and logged in

<img width="665" height="512" alt="{7C4BA314-6953-4CDE-AB85-B11DFA1B183F}" src="https://github.com/user-attachments/assets/f84cba43-b069-4daa-876b-f0a859dc2910" />

Step 7: Added passwordless sudo

<img width="644" height="444" alt="image" src="https://github.com/user-attachments/assets/893a98f6-e4be-470b-867a-93742044012e" />

Step 8: Deleted other network interfaces using nmtui

<img width="300" height="361" alt="image" src="https://github.com/user-attachments/assets/9bcaff53-f1d5-46fb-900d-1c68755f1a51" />

Step 9: Installed openstack following the tutorial

<img width="608" height="72" alt="image" src="https://github.com/user-attachments/assets/c2ee9848-6b73-4afc-8c13-e196ab023ef7" />

For the sunbeam to work I had to restart, run sudo apt update and sudo apt install python3-distutils-extra, then lsblk to see the empty disk and sudo microceph disk add /dev/sdb then run sunbeam cluster bootstrap --accept-defaults --role control,compute,storage and it should work

<img width="813" height="114" alt="image" src="https://github.com/user-attachments/assets/860bd9b6-c3dc-4c12-ac27-c782e2f6477f" />

Step 10: Logged in to the dashboard after getting the creds 

Step 11: To launch an instance, select the instances tab and go through the setup

Step 12: Launched another instance through the console following the instructions with the commands

<img width="813" height="107" alt="image" src="https://github.com/user-attachments/assets/eddec019-6b77-4dd6-a7ac-ff8a7d56fe37" />

