# Introduction
The goal of this lab is to attach linux to AD. I don't know much more about the specifics so my own plan for this lab is to promote my AD Box to a domain controller, create a domain and domain join my Ubuntu box. This GitHub will serve as my documentation for my process.

***

# Making Sullivan-WindowsAD my Domain Controller
### Step 1: Install AD DS on AD Box
> 1. In Server Manager go to "Manage" -> "Add Roles and Features"    
>    
> ![image](https://github.com/user-attachments/assets/f64f0833-884a-4ced-ba95-f207a775be83)    
> 
> 2. "Before you Begin" Page -> Next
> 3. Select "Role-based or feature-based installation"
> 4. In "Server Selection" click "Select a server from the server pool" and Select "Sullivan-Windows AD" as the destination server. Click next.    
>    
> ![image](https://github.com/user-attachments/assets/3530ec58-0ed2-480c-9861-a9a993aa1ad2)    
>    
> 5. In "Server Roles" Select Active Directory Domain Services and DNS Server. (The DNS server is optional but all my classes have had me use AD as DNS so I'm going to do it here as well.)    
>    
> ![image](https://github.com/user-attachments/assets/67a5edbe-73e6-4178-adc2-d14d0d012892)    
>    
> 6. Take note of the default features and click next
> 7. AD DS Page -> Next
> 8. DNS Page -> Next
> 9. Confirm installation selections and click install.     
>     
> ![image](https://github.com/user-attachments/assets/7ea46efb-b77a-4f04-8861-6126d8a67aa4)    
> 

### Step 2: Promote Sullivan-WindowsAD to Domain Controller
> 1. In Server Manager there should be a notification that you need to configure AD DS. Click the blue text promote this server to a domain controller.    
>    
> ![image](https://github.com/user-attachments/assets/884718d5-e1e0-4b9b-9580-53527349d374)    
>    
> 2. Add a new forest     
>    
> ![image](https://github.com/user-attachments/assets/961850b9-4bdb-4df6-a82b-c3edfe9d8540)    
>    
> 3. Set up a DSRM password in case of emergency. 
> 4. Don't create a DNS delegation. Ignore the alert, you are not integrating with existing DNS infrastructure.
> 5. "Additional Options" page -> next
> 6. Use defaults for the AD DS database, log files, and SYSVOL locations.
> 7. Verify your selections and click next
> 8. Wait through the prerequisite check and install
![image](https://github.com/user-attachments/assets/68128146-eece-4675-9855-c6c6bd05b11e)





