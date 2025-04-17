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
> 9. Restart your server
> 

### Step 3: Creating a named admin and user account.
> This is not a requirement, it's just best practice to access from a named administrator account instead of the Administrator account.
> 1. Sign in as the **Domain** Administrator (Administrator@emma.local)
> 2. Go to Active Directory Users and Computers      
> 3. Navigate to emma.local and to the Users Organizational Unit    
>    
> ![image](https://github.com/user-attachments/assets/8289346c-5fa9-47c5-9e90-d63dfd2db823)    
>     
> 4. Right-Click -> New -> User
> 5. Input user information -> next -> set a password   
>    
> ![image](https://github.com/user-attachments/assets/d33e4283-53b6-4f7a-b7b8-546bd403c889)    
>    
> * Note: AD is a database of objects. Users and computers are considered objects and are sorted into Organizational Units (folders)
> 6. This is our admin account so we are going to add it to the "Domain Admins" group. Double click on the newly created user.
> 7. Go to the page labeled "Member Of" and click add. In the dialog box that pops up type "Domain Admins" -> Check Names -> OK. Apply changes.    
>     
> ![image](https://github.com/user-attachments/assets/602731a3-a569-4be1-ba22-8979271b4920)      
>    
> 8. To create a non-admin user follow the same steps but don't add them to the Domain Admins group.
> 9. Log out and sign back in as the named admin.

***

# Domain Joining InternUbuntu-Emma (VM Name) / Ubuntu1-Sullivan (Computer Name)
### Step 1: Install realmd
> 1. ```sudo -i```
> 2. ```apt update```
> 3. ```apt install realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit```

### Step 2: Add DNS 
> 1. ```nmcli connection show``` To find the connection name
> 2. ```nmcli con mod "Profile 1" ipv4.dns "172.16.8.28"```
> 3. ```nmcli con mod "Profile 1" ipv4.dns-search "emma.local"```
> 4. ```nmcli con up "Profile 1"```
> 5. ```ping -c 1 <AD BOX IP>``` to check connectivity     
>    
> ![image](https://github.com/user-attachments/assets/74ab0624-19cd-4cba-b68e-a9c8bdbe255a)    
>   
> 4. ```ping -c 1 Sullivan-WindowsAD``` to check if hostnames can resolve.    
>     
> ![image](https://github.com/user-attachments/assets/2a8058f6-0585-4d41-aa4f-338ffacb2283)   
>    

### Step 3: Realm join
> 1. sudo realm discover emma.local    
>     
> ![image](https://github.com/user-attachments/assets/bee1104b-7bbf-479e-9b80-cba035f739f5)     
>    
> 2. Check if required packages are installed ```sudo apt install sssd-tools sssd libnss-sss libpam-sss adcli samba-common-bin```
> 3. ```realm join --user=emma.sullivan-adm@EMMA.LOCAL EMMA.LOCAL```
> 4. ```realm list```  should verify that we are in the domain.        
>      
> ![image](https://github.com/user-attachments/assets/4a00b299-7ad4-430f-81c2-3925227fe1f5)    
>    

***
# Verifying that InternUbuntu-Emma is in the domain
### Check Active Directory Users and computers
> 1. Search bar -> Active Directory Users and Computers
> 2. Computers Organizational Unit     
>     
> ![image](https://github.com/user-attachments/assets/c4a6cf16-c8d8-438c-9473-9ac55427f3a4)     
> 








