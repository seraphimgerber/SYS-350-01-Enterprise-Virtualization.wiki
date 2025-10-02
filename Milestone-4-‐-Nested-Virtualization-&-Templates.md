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



## Part 2: Templates