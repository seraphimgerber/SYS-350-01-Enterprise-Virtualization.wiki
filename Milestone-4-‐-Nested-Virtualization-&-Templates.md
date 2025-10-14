This week we will be working with virtual templates in the form of an OVA file that we import as well as templates we create ourselves. A Template is a FULL copy of a virtual machine that can stand alone. It can be customized to receive pre-configured parameters. This is a two part lab:
* Part 1 is nesting ESXi Hosts as VMs on our existing ESXi physical host (superX)
* Part 2 is creating and using Templates for Ubuntu 22.04 and Rocky 8
* The 2 Parts are not really related!

## Part 1: Nested Virtualization

### Step 1: DNS Entries on DC01

1. In DNS Manager, I added three new DNS and PTR records for the following systems:

    * nested1 :10.0.17.20
    * nested2 :10.0.17.30
    * nested3: 10.0.17.40

<img width="905" height="321" alt="image" src="https://github.com/user-attachments/assets/47d4208b-7222-45d6-82e2-89c9074e0e80" />

### Step 2: ESXi Auto-Start

1. In the ESXi Host Client, under Host > Manage > Autostart, I enabled pf, mgmt01, ad and vCenter (in that order)

<img width="558" height="379" alt="image" src="https://github.com/user-attachments/assets/ca039ed9-f49a-4295-a17d-02f522df74f7" />

### Step 3: 3 ESXi Virtual Appliances

1. Downloaded the nested OVA template file from the Cyber-Share X drive
2. Uploaded the file to datastore2-super5, accessed the ESXi server from mgmt01 and installed it from there
3. Still in mgmt01, navigated to vcenter.seraphim.local, logged into Administrator account, navigated to SYS350 > Deploy OVF Template and selected the nested OVA template file
<img width="435" height="256" alt="{7AB9063D-2A99-4AC3-9037-A3A48B5C2349}" src="https://github.com/user-attachments/assets/af681952-befd-4787-b020-3bed8d99ca12" />

4. Followed the given configurations for customizing the template
<img width="542" height="373" alt="{FF0EA6EC-92BE-433B-A883-F5C8246D5D91}" src="https://github.com/user-attachments/assets/cf3bcce2-dcee-4c6b-80fc-7b738c3261ac" />

5. Repeated two more times to create nested2 and nested3

6. Powered on nested1, nested2, and nested3

7. Updated the vSwitch settings for 350-Internal
<img width="586" height="164" alt="image" src="https://github.com/user-attachments/assets/a2447f77-3a10-456b-bc1a-ee1054951e0b" />

## Part 2: Templates

### Step 1: Configure DHCP on 350-Internal Network

1. In DC01 Server Manager > Add Roles and Features > Add DHCP
<img width="210" height="82" alt="image" src="https://github.com/user-attachments/assets/19be8bfa-d8e6-4f26-9590-8041d0e701ac" />

2. Opened DHCP Manager and configured a new scope
<img width="393" height="141" alt="image" src="https://github.com/user-attachments/assets/be3e1511-11d1-4d91-9f97-d50ada54318f" />

<img width="543" height="149" alt="image" src="https://github.com/user-attachments/assets/28eca3ea-b3c5-4070-99d3-30ed5ef396ed" />


### Step 2: New VM for Templating

1. Went through the creation process for an xubuntu machine (same as before)

2. Created a deployer used and installed open-vm-tools
<img width="687" height="275" alt="image" src="https://github.com/user-attachments/assets/2ae345a8-1ffd-4e61-9366-501bd7e9f285" />

3. Powered off the box and created a base snapshot

### Step 3: Converting VM to Template

1. In vCenter, I converted it to a template by right-clicking the box
<img width="497" height="68" alt="image" src="https://github.com/user-attachments/assets/b486aaad-12c4-4933-88cf-7ef3f332b798" />

2. In the menu, selected Policies and Profiles > VM Customization Specifications and created one called Ubuntu Specification
<img width="773" height="151" alt="image" src="https://github.com/user-attachments/assets/59a13ff5-94bf-4129-8806-c3024db57f18" />

### Step 4: Make New VM from Template

1. Created a VM called Ubuntu-01-seraphim using the Ubuntu Specification
<img width="387" height="272" alt="image" src="https://github.com/user-attachments/assets/f48b89b3-169a-4106-b872-98d5f42d59e2" />

2. Repeated Step 3 and 4 using Rocky Linux
<img width="382" height="110" alt="image" src="https://github.com/user-attachments/assets/b8661cab-03fc-49d9-b7af-db25d449c4fd" />


## Troubleshooting

My vcenter box was up but couldn't connect. I logged in to the box and enabled Bash and SSH for troubleshooting. Then, I had to launch a remote console and use Alt + F1 to start the services again.
<img width="797" height="555" alt="image" src="https://github.com/user-attachments/assets/333a3127-612c-4c2e-bf0b-24e62a2fa4cc" />

