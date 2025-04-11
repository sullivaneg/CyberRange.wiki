# Introduction
The goal of this lab is to create a Windows Server 2019 VM on Proxmox.  We will then use this Box as an AD.

***
## Windows VM Creation
In this section of the lab we will be creating and setting the specifications of our Windows VM in Proxmox.     

### Step 1: General Section setup
> 1. Click on the "Create New Virtual Machine" button. 
> 2. Set VM name: "ad-emma". 
> 3. Set VM-ID.

### Step 2: OS Section Setup
> 1. Select "Use CD/DVD disk image file (iso)" since we will be using the ISOs uploaded to Proxmox.
> 2. Under the Use CD/DVD button choose local for storage and the "Server Eval" ISO for the ISO image.
> 3. On the Right hand side under "Guest OS" put the type of OS and the date. In this case we are using "Microsoft Windows" and the date is "10/2016/2019"
> 4. Select the radio box underneath Guest OS, which says "Add additional drive for VirtIO drivers." Since Promox is a QEMU/KVM based hypervisor, it doesn't support Windows, so additional Windows drivers are needed for it to work. Set the storage to "local" and selec the Virtio-Win ISO for the ISO image.

### Step 4: System Section Setup
> 1. Leave everything as default but 
### Step
### Step
### Step
### Step
### Step
### Step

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