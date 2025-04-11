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


### Step 8: Confirm and Start VM

***
## Box Setup
In This section we will be setting up and configuring the Kali Box. Navigate to the "Pool view" on Proxmox to see all the intern Kali Boxes. 
### Step 1: Configure Options
> 1. Select graphical interface (Something happened during boot and I didn't get a graphic interface option, the rest of my configuration will be command line based.
> 2. Select English as the language
> 3. Select United States as the Location
> 4. Set Keyboard type as American English

### Step 2: Configure Network
> 1. Select "Configure the Network Manually"
> 2. Input IP address
> 3. Input Default Gateway address
> 4. Input DNS server addresses (I used 8.8.8.8 as a default for now). 
> 5. Enter Hostname: Kali1-Sullivan
> 6. Skip Domain Name
> 7. Create User: Username: Emma-Reg
> 8. Select Time Zone 

### Step 3: Partitioning the Disk
> 1. I selected guided partitioning
> 2. I selected the only disk option for partitioning
> 3. I used the recommended scheme: All files in one partition
> 4. Confirm and finish

## Testing Network Connectivity
### Step 1: Testing In Network Connectivity
> 1. In the terminal, ping -c 1 the default gateway to check network connectivity
> 
> ![image](https://github.com/user-attachments/assets/35294a4f-018f-49a6-8a41-b6c495bb2149)

### Step 2: Testing out-of-network Connectivity
> 1. In the terminal, ping -c 1 google.com to check out of network connectivity (I set my default DNS to start with at 8.8.8.8 so I should be able to ping by name)
> 
> ![image](https://github.com/user-attachments/assets/fa93ef63-acdc-441f-889d-0759e4a087e4)

***

# Conclusion
In this lab I learned how to set up a Kali Box in Proxmox. This was an interesting lab because I've created Kali VMs in both VMWare and Parallels on my laptop, but now I've got a third virtualization software under my belt. This again will be helpful to know for future classes.