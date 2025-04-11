# Introduction
The goal of this lab is to create a Windows Server 2019 VM on Proxmox.  We will then use this Box as an AD.

***
## Windows VM Creation
In this section of the lab we will be creating and setting the specifications of our Windows VM in Proxmox.     

### Step 1: General Section setup
> 1. Click on the "Create New Virtual Machine" button. 
> 2. Set VM name: "Sullivan-WindowsAD". 
> 3. Set VM-ID. 
>     
> ![image](https://github.com/user-attachments/assets/ea6aa5a4-cda5-4764-995e-315ee48e6ecf)


### Step 2: OS Section Setup
> 1. Select "Use CD/DVD disk image file (iso)" since we will be using the ISOs uploaded to Proxmox.
> 2. Under the Use CD/DVD button choose local for storage and the "Server Eval" ISO for the ISO image.
> 3. On the Right hand side under "Guest OS" put the type of OS and the date. In this case we are using "Microsoft Windows" and the date is "10/2016/2019"
> 4. Select the radio box underneath Guest OS, which says "Add additional drive for VirtIO drivers." Since Promox is a QEMU/KVM based hypervisor, it doesn't support Windows, so additional Windows drivers are needed for it to work. Set the storage to "local" and selec the Virtio-Win ISO for the ISO image.  
>     
> ![image](https://github.com/user-attachments/assets/3f067319-540a-4850-a6f2-260f94071688)


### Step 3: System Section Setup
> 1. Leave everything as default but make sure the SCSI controller is "VirtIO SCSI single".
>
> ![image](https://github.com/user-attachments/assets/a3aaf8ef-ba7a-4104-8a95-18431720dcf8)

### Step 4: Disks Section Setup
> 1. Set storage to SYN-CR-MAIN
> 2. Disk Size: 50 GiB
> 3. Ensure Bus Device is SCSI and set count to 1
>
> ![image](https://github.com/user-attachments/assets/cf08024b-0dbb-40be-b42d-17ca6c69b82b)

### Step 5: CPU Section Setup
> 1. We want to make sure we have an appropriate amount of sockets and cores. We are going to change the number of sockets to 2.
> 2. Everything else can stay as defaults.    
> 
> ![image](https://github.com/user-attachments/assets/58e00ea2-8be4-402a-b911-8c945f4fed26)

### Step 6: Memory Section Setup
> 1. Under this section we are allocating the memory for the CPUs and RAM. This is going to be a Windows AD Box so it should have 4-8 GB of memory.
> 2. I'm setting it to 4672 MiB.   
> 
> ![image](https://github.com/user-attachments/assets/2ec12dc3-99d6-4d06-a6a9-e40b770645f8)

### Step 7: Network Section Setup
> 1. Set bridge to vmbr4 because that is the intern space.
> 2. Set Model to Intel E1000.    
>     
> ![image](https://github.com/user-attachments/assets/87122c14-b38a-4c21-b2f0-89689353e1d5)

### Step 8: Confirm Settings
> ![image](https://github.com/user-attachments/assets/bd63d6a3-a7e3-4548-8cc9-abf319088803)

### Step 9: Normal Windows Installation
> 1. Select Country, Time, etc. 
> 2. Click "Install Now" to begin Installation.     
> 3. I selected Windows Server 2019 Standard Evaluation (Desktop Experience) as my operating system. 
> 4. Select Custom as the install type. 

### Step 10: Load Drivers
> 1. On the page titled "Where do you want to install Windows" select "Load driver"
> 2. Click Browse in the dialog box
> 3. Drop down the CD Drive (D:).   
> 
> ![image](https://github.com/user-attachments/assets/a33c46d1-0d38-4a8f-97ee-de30ef7cc3e8)    
>
> 4. Drop down vioscsi and drop down 2k19    
> 
> ![image](https://github.com/user-attachments/assets/3e6ab737-1efc-43a3-97eb-faab128c00a3)    
>
> 5. Select amd64 and click next    
> 
> ![image](https://github.com/user-attachments/assets/acd15cf7-9e28-4ce0-9ffe-fa4892148fc1)
>
> 6. Allocate Space and click next


***
## VirtIO Driver Setup
We have now finished the general installation process and the VM is powered up, Windows is installed, and an Administrator password is set. Now we have to install the VirtIO driver directly onto the VM.

### Step 1: Open VirtIO Drive
> 1. Go to File Explorer within the VM
> 2. Select the "virtio-win" drive
> 
> ![image](https://github.com/user-attachments/assets/06082c5c-f001-4fa5-ad2d-16632ad95eda)
> 
> 3. Find the Windows Installer Executable: 
> 
> ![image](https://github.com/user-attachments/assets/4cfbf4e6-5c39-40a6-a022-65e1e6aca5ab)
>
> 4. Go through the setup process and specify "vioscsi" wherever it asks. 
> 5. Begin and Finish Installation

***
## Configuring IP and testing connectivity
Our VM is started and virtIO is installed. Now we want to configure our network settings so we can have connectivity.
### Step 1: Editing IPv4 Properties
> 1. Navigate to the Network and Sharing Center
> 2. Under connections click "ethernet"
> 3. Click "Properties"
> 4. Double click on "Internet Protocol Version 4 (TCP/IPv4)"
> 5. Input your IP and your default gateway
> 
> ![image](https://github.com/user-attachments/assets/06d38690-337e-40a5-8954-f32d89ca153d)
### Step 2: Check if we can ping the gateway'
> 1. Search bar -> cmd -> enter
> 2. ping -n 1 <Default Gateway IP>
> 
> ![image](https://github.com/user-attachments/assets/7ef131df-1af8-4a1d-a151-4be28f08711d)
### Step 3: See if we have connectivity outside of the network
> 1. For this part I set the default DNS to 8.8.8.8 (google). If in the future we will use the AD box as a DNS server, or another server as a DNS server the IP would be changed to that of the server.
> 2. ping -n 1 google.com
> 
> ![image](https://github.com/user-attachments/assets/2ad2315a-d566-4c75-8033-ac633735416e)
> 
> This means that we have connectivity inside and outside of our network. 
### Step 4: Change computer name
For ease of use if we set up DNS later, I'm going to change my computer hostname from the default to Sullivan-WindowsAD
> 1. In settings type in "Computer name"
> 2. Click on the "View PC name" option
> 3. Scroll down and click the "Rename this PC" option
> 4. Type in new computer name and restart computer.

# Conclusion
In this lab I learned how to create a Windows VM in Proxmox. It was fairly straightforward given that most of the bridges and ISOs were already uploaded or created. This lab is important not only to my work as an intern but for the rest of my education given that after two years of working with VMWare, the school is making the switch to Proxmox. This lab will come in handy for future labs. 