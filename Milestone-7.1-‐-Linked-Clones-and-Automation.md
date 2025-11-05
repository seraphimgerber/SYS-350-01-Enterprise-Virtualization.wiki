Linked Clones are exceptionally handy when fast deploys are needed and when a good deal of the OS's disk footprint can remain static. They become less so when massive features and security updates occur frequently. We are going to use a relatively painful process to create a linked clone with the goal of automating this with a couple lines of powershell at the end of this milestone.

## Part 1: Parent Disk 

Step 1: Downloaded an Ubuntu ISO and uploaded it to the storage, made the Ubuntu VM for it with the required specifications. I had to give it 10 GB of RAM in order for it to boot without taking forever

<img width="710" height="584" alt="{55620FED-C8AB-489E-AEA5-73C0101ACECC}" src="https://github.com/user-attachments/assets/3b5fdcad-4891-4335-ae2c-ac8f07cb8dfc" />

Step 2: Uploaded the script on the Ubuntu box, made it executable, ran it, then took a checkpoint, also made the virtual hard disk file read-only

<img width="353" height="128" alt="{38A9BF4A-8A70-4E36-BB8A-A982F174D49F}" src="https://github.com/user-attachments/assets/89427963-b65f-4126-b346-e12375957cd1" />

Step 3: Through the Hyper-V manager, made the sonofubuntu.vhdx

<img width="684" height="213" alt="{4954C167-CBD8-4929-A3E3-1E0879A36D2F}" src="https://github.com/user-attachments/assets/99f4adec-4338-407a-836c-970dae7757bc" />

Step 4: Also made sonofubuntu through Hyper-V manager

<img width="691" height="193" alt="{697C43F9-69BE-4E36-852C-004ACC36EB81}" src="https://github.com/user-attachments/assets/eb2cb348-3294-4335-bdce-b354b3ccc505" />

Step 5: Used "Get-Command -Module hyper-v | Out-GridView" to see the commands needed for the deliverables:

Stop VM:

Stop-VM -Name "VMName"

Start VM:

Start-VM -Name "VMName"

Take Snapshot:

Checkpoint-VM -Name "VMName" -SnapshotName "SnapshotName"

Switch Network:

Get-VMNetworkAdapter -VMName "VMName" | Connect-VMNetworkAdapter -SwitchName "AdapterName"

Step 6: I used windows 11 for the next base VM. Found the vhdx and made it read-only.

<img width="555" height="547" alt="{5697BEC4-DD10-48B5-AA9A-2FF2409847B0}" src="https://github.com/user-attachments/assets/b2b99916-1f2b-44f6-9b24-2a36c7dea5ce" />

Step 7: Wrote a script using a [reference](https://dev.to/joeneville_/automate-hyper-v-vm-creation-with-powershell-1fgc) to automate the creation of a Linked Clone of the OS base image, script can be found [here](https://github.com/seraphimgerber/SYS-350-01-Enterprise-Virtualization/blob/main/linkedclones.ps1).

Reflection:
I thought Powershell was much better than Python since I have more experience with it, plus we aren't going through any interfaces. Though, I definitely prefer vCenter to HyperV.
