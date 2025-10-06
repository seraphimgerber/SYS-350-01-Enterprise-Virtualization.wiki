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
2. Uploaded the file to datastore2-super5, accessed the ESXi server from mgmt01 and installed it from there, then

## Part 2: Templates
