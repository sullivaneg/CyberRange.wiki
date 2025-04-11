# Introduction
The goal of this lab is to create a Kali Linux VM within our Proxmox environment. 

***
## Kali VM Creation 
In this section of the lab we will be using Proxmox to create the Kali VM. 
### Step 1: General Section Setup
> 1. Click "Create VM" in the Proxmox web interface.
> 2. Set VMID to 606
> 3. Change VM name to InternKali-Emma
> 4. Change Resource Pool to "interns"
> 
> ![image](https://github.com/user-attachments/assets/5567079e-c917-462b-a1a2-5939dffa27b6)

### Step 2: OS Section setup
> 1. Select "Use CD/DVD disc image file (iso)"
> 2. Set storage to "local"
> 3. Select "kali-linux-2024.3" from the "ISO image" drop down box.
> 4. Under Guest OS: Set type to "Linux" and version to "6.x - 2.6 Kernel"
> 
> ![image](https://github.com/user-attachments/assets/99893d03-aaf7-4eaa-ad26-98dec03e84d1)

### Step 3: System Section Setup
> 1. Leave everything as default but make sure the SCSI controller is "VirtIO SCSI single".
> 
> ![image](https://github.com/user-attachments/assets/d9024012-a609-4528-b113-dd21e028ae50)


### Step 4: Disks Section Setup
> 1. Change Storage to "SYN-CR-MAIN"
> 2. Make sure Bus/Device is SCSI and set to 1. 
> 3. Leave everything default
> 
> ![image](https://github.com/user-attachments/assets/1e000f5f-b265-4c3a-a8f9-df782d0805ec)


### Step 5: CPU Section Setup
> 1. Leave section defaults
> 2. Change Cores to 2
> 
> ![image](https://github.com/user-attachments/assets/f63083c2-3803-4532-ae76-d8ab359adfcb)


### Step 6: Memory Section Setup
> 1. Leave section defaults - 2048 MiB
> 
> ![image](https://github.com/user-attachments/assets/be853910-f26a-4f08-ba3c-976ea993c734)


### Step 7: Network Section Setup
> 1. Set bridge to "vmbr4" since that is the intern bridge
> 2. Make sure Model is "VirtIO (paravirtualized)"
> 
> ![image](https://github.com/user-attachments/assets/899bc329-9508-4145-bab6-1b412b1865fe)


### Step
> 1.

### Step
> 1.

### Step
> 1.


***
## Main Idea #2
Overview of this step
### Section 1/Task 1/Deliverable 1

***
# Troubleshooting
Problems I've had, how I fixed them, how to avoid them, etc.

***

# Conclusion
What I learned