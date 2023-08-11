# Users and Groups  
## Users, Administrators, and Groups  

Administrators have access and control everything that can happen. Whether that be control over what they can watch, install, and even forcing a change in password. 

Users that are categorized together by levels of access and permissions are added to groups. 

## Windows: View User and Group Information  

**Windows Domain** 
- A network of computers, users, files, etc that are added to a central database. 

Computer Management Tool: 
- **Task Scheduler** 
  - Lets you schedule programs to run at certain times.
- **Event Viewer**
  - Where our system stores its system logs.
- **Shared Folders**
  - Shows the folders that different users share on the machine.
- **Local Users and Groups**
  - Where we'll be doing our user and group management.
- **Performance**
  - Monitors the resources of our machine, such as CPU and RAM. 
- **Device Manager** 
  - Manages our network cards, sound cards, monitors, etc.
- **Storage** 
  - Under the storage menu, there are sub menus for disk management. 
- **Services and Applications** 
  - Shows us the programs and services that we have available on the system. 
    - Can choose to enable or disable services like DNS. 

Local Users and Groups:
- **Local Administrator** 
  - This account is disabled by default because there are unrestricted accesses on the computer that we don't accessed easily.
- **General tab** 
  - Forcing a password change
  - User cannot change their password
  - Password never expires
  - Account is disabled
  - Account is locked out
- **"Member of" Tab**
  - You can be logged into your own account and use administrative powers because of UAC. 
    - **User Account Control (UAC)**
      - A feature in Windows that prevents unauthorized changes to a system.
- **Profile** 
  - Can change your settings
    - Where your home folder is

## Windows: View User and Group Information using CLI  

Command: 
- Get-LocalUser
  - Gets the list of users on the computer. 
    - Can see if their account is enabled or not for administrative purposes. 
- Get-LocalGroup
  - Gets the list of groups on the computer
    - Lots of groups are built-in
- Get-LocalGroupMember 
  - Grabs the local group members for a specific reason
    >- EX: Get-localgroupmember administrators 
       - This will give you all the members who have administrative powers. 

## Linux: Users, Superuser, and Beyond  

Management access is similar to Windows but the labeling of them are different. 
- **Root User**
  - First user that gets automatically created when we install a Linux OS 
  - They have all the privileges on the OS, they're the super user. 
    - There's only one super user or root account, but anyone that's granted access to user powers can be called a super user too. 
  - Because they have all the privileges, it's dangerous to constantly be logged onto the root user. 
    - When trying to access something that says 'permission denied,' there is a way to tell shell that we want to run only this one command as root. 
      - 'sudo' command or superuser do
        >-EX: sudo cat /etc/sudoers (sudoers is the destination)
      - If you don't want to run sudo every time you need to run a command that requires root privileges, you can just use the *su* command or substitute user. 
        - This will allow you to change to a different user, if you don't specify user, it defaults to root.
You can view who has access to run sudo by viewing the /etc/groupfile. This is also how you view memberships for all groups.
          - When the command is ran, there are four fields separated by colons.
            - TWO EX: man:x:12: and cdrom:x:24:cindy
            - First field: Group name 
            - Second field: Group Password
              - Don't really need to specify a group password so it defaults to the root password. The X means that the password has been encrypted and stored in a separate file. 
            - Third field: Group ID
              - When our operating system runs a task that involves a group, it uses a group ID Instead of a group name.
            - Fourth field: List of users in the group.

The file that contains user information is: cat /etc/password
- Most accounts aren't humans using the computer but a bunch of processes that are constantly running on the computer. 
  - With a user there are 3 fields:
    - First field: User name
    - Second field: Password
      - Not stored in this file either, encrypted in a different file
    - Third field: User ID or UID 
  - Root has a UID of zero. 

## Windows: Passwords  

For PowerShell we use the DOS style 'net' command. 
- There ios a native PowerShell command that is stronger but is more complicated to use. 
- net
  - An old DOS style command, but can be used with /? to get help on how it is used. 
    - To change a password for user
      - net user (username) '(new password)' 
      - You can also use another way with an * to make your password.
        - net user (username) *
          - "Please enter new password" 
        - This way could be better for secure purposes depending on your location and who's around you. 
      - The only problem with both of these approaches, is that the admin would know what the password is.
        - Let's do what we can do in the GUI and force the user to change their password on their next log in.
          >- EX: net user victor/logonpasswordchg:yes

## Linux: Passwords  

Command: 
- passwd 
  - This will make you
    - type your current password
    - type your new password
    - re-type your new password
  - To force the user to change their password use -e
    >- EX: sudo passwd -e victor

When you set a password, it's securely scrambled then stored in a special privileged file called /etc/shadow. This file can only be read by root. 
Even with access, we wouldn't be able to decrypt the password coding. 


## Windows: Adding and Removing Users  

Adding users on GUI 
- Computer Management 
  - Under Local users and groups, right click and hit new user
    - Always set a default password and click the box that states the user needs to make a new password upon logging in. 
  - Removing a user completely deletes all data. 

Adding users on CLI
- Uses the same net command that we use to change passwords, just with different parameters. 
- /add (parameter) 
  - Creates an account
  - EX: net user andrea * /add
    - After creating the account, we want to make sure they also change their password with the longon:yes command.
      - EX: net user andrea /longonpasswordchange:yes
    - Combining both is possible and looks like this
      - net user andrea pa5sw0rd /add /longonpasswordchg:yes
- Removing Accounts
  - /delete
    - EX: net user andrea /del
  - Remove LocalUser
    - EX: Remove LocalUser andrea

## Linux: Adding and Removing Users  

Command: 
- sudo useradd juan
  - Adds user Juan 
- sudo userdelete juan
  - Deletes user Juan 

# Permissions  
## Windows: File Permissions  

In Windows, files and directory permissions are assigned using **Access Control Lists** or *ACLs*. Specifically, we're going to work with **Discretionary Access Control Lists** or *DACLs*. Windows, files, and folders can also have **System Access Control Lists** or *SACLs* assigned to them.
- **ACLs** 
  - An access control list (ACL) is made up of rules that either allow access to a computer environment or deny it. In a way, an access control list is like a guest list at an exclusive club. Only those on the list are allowed in the doors.
- **SACLs** 
  - Used to tell Windows to use an event log to make a note of every time someone accesses a file or folder. 
- **DACLs** 
  - Used to note who can use a file and they're allowed to do with it. Each file or folder will have an owner and one or more DACLs.  

An example of permissions: 
Right Click desktop folder and hit properties 
Go to security
- Top Box: Users 
- Bottom Box: Permissions granted 
  - **Read** 
    - Lets you see that a file exists and allows you to read its contents. It also lets you read the files and directories in a directory. 
  - **Read and Execute**
    - Lets you read files and if the file is executable, they can run the file. 
    - Read and Execute includes Read, so if you select Read and Execute, Read will automatically be selected. 
  - **List Folder Contents**
    - An alias for Read and Execute on a directory. 
      - Checking one will check the other; meaning that you can read and execute files in that directory. 
    - The difference between the two:
      - List Folder Contents (folders only) is inherited by folders but not files, and it should only appear when you view folder permissions. Read & Execute is inherited by both files and folders, and it is always present when you view file or folder permissions.
  - **Write** 
    - Lets you make changes to a file
    - Lets you create subdirectories and write to files in the directory. 
  - **Modify** 
    - An umbrella permission that includes read, execute, and write. 
  - **Full Control** 
    - A user or group with full control can do anything they want to the file.
    - Adds an ability to take ownership of a file and change its ACLs. 

If we want to see which ACLs are assigned to a file, we can use a utility designed to view and change ACLs called icalcs.
- **Improved Change ACLs (icalcs)** 
  - What is icacls command used for?
Icacls is a Windows command-line utility that IT admins can use to change access control lists on files and folders.
    - EX: icacls C:\user\andy\desktop
      - Following the name of the user, there are letters that describe what kind of permissions that user has access to. 
        - You can learn what each of these letters mean through the /? command.
          - icacls /?    
            - **F**
              - Full access, also meaning full control 
            - **OI and CI** 
              - Object Inherit
              - Container inherit
If I create new files or objects inside my desktop folder, they'll inherit this DACL. If I create new directories or containers in my desktop, they'll also inherit this DACL.

## Linux: File Permissions  

3 Different permissions in Linux:
- **Read** 
  - Allows someone to read the contents of a file or folder.
- **Write**
  - Allows someone to write information to a file or folder.
- **Execute**
  - Allows someone to execute a program

Example: 
- Using the long flags so we can see the permissions on the file. 
  - ls -l ~/my_file
    - -rwxrw-r--
      - 10 bits.
        - The first bit '-' is actually the file. It means that it's a regular file.
          - if it was a 'D,' it would stand for Directory. 
      - The next 9 bits are the permissions.
        - They're grouped in sets of three. 
        - 'rwx' refers to the permission of the owner of the file. 
          - This means that the owner can read, write, and execute this file.
        - 'rw-' refers to the permission of the group that this file belongs to.
          - This means that the group that owns this file can read and write in the file.
        - 'r--' refers to the permission of all other users. 
          - This means for everyone else, they can only read. 
      - 'R' stands for readable, 'W' stands for writable, and 'X' stands for executable. 
        - A '-' means disabled. 

Permissions in Linux are super flexible and powerful because they allow us to set specific permissions based on a role such as an owner in a group or everyone else. 

## Windows: Modifying Permissions  

To modify permissions for a file GUI:
- Right click, properties, security
  - Edit permissions, under the top box
    - Add the users or groups you want to add. 
      - Once added, you can click the username and check the permissions you want to give in the bottom box. 

To modify in CLI:
- iCacls Command
> The iCacls command was designed for the Command Prompt before PowerShell, and its parameters use special characters that confuse PowerShell. By surrounding iCacls parameters with single quotes, I'm telling PowerShell not to try and interpret the parameter as code. If you run these commands in command.exe, you'll need to remove the single quotes for them to work. 
  - PowerShell
    - EX: icacls 'C:\vacation pictures\' /grant 'Everyone: (OI)(CI)(R)
      - We use single ' to make sure PowerShell doesn't read it as code, to ignore the parenthesis (\vacation pictures\), and because there is a space in the the name. 
  - Command Prompt/ Command.exe
    - Ex: icacls "C:\vacation pictures" /grant Everyone: (OI)(CI)(R)
      - We have to use " in the path and don't have to worry about hiding the parenthesis. 
    - After doing this, check the file and it will show you that the user you wanted to add will have been added to the files permissions. 
      - Every file or folder that is created within the folder will inherit the permissions, meaning that new user will be added into the permissions of all future files. 
- If we wanted to change our users who can see our files to only ones that have passwords and that excludes guest users:
  - icacls 'C:\vacation pictures\' /grant 'Authenticated Users: (OI)(CI)(R) 
    - You then need to delete your prior permissions for everyone. 
      - icacls 'C:\vacation pictures\' /remove Everyone
    
- **Guest Users* 
  - Special users that can access the computer without a computer.
  - They are disabled by default.
    - You can enable them, but mostly for specific situations. 


## Linux: Modifying Permissions  

- chmod (change mode command)
  - First pick which permission set you want to change
    - The owner which is 'u'
    - The group the file belongs to 'g'
    - Other users 'o'
  - To add or remove permissions, just use a plus or minus symbol that indicates who the permission effects. 
    - EX: ls -l my_cool_file
      >- This will show who the file belongs to, what permissions are given to owner/group/user 
      - chmod u+x my_cool_file
        >- This is saying that I want to give the owner (u) the executable permission (x). 
        >- This means that only the owner can access this file from now on.
      - chmod u-x my_cool_file
        >- This removes the executable permission placed on the file for the owner, now everyone can access it again. 
      - You can do multiple groups by adding more, ugo+rw
This is what's known as a symbolic format. 

We can change permissions numerically, which is much faster. 
Numerical equivalent of rwx:
- 4 for read/r
- 2 for write/w
- 1 for execute/x
  - EX: chmod 754 my_cool_file
    - 5 and 7 come from adding the permissions together
      - 421 is rwx which equals to 7. This means our owners permission is able to read, write, and execute this file. 
      - 5 is from 4+1 which is read and execute.     

- chown 
  - Changes the owner of the file
    - sudo chown devan my_cool_file 
      - devan is the owner of the file.
- chgrp
  - Changes the group a file belongs to

## Windows: Special Permissions  

The permissions that we've been looking at and setting so far are called simple permissions. 
- **Simple Permissions** 
  - Sets of special or specific permissions. 
  - Basic permissions provide a simpler and less granular way to set permissions. Another way to think of it is that basic permissions are groups of advanced permissions. The basic permissions are: Full Control: Users can read, modify, add, move, and delete files, as well as their associated properties and directories.
  - When you select the Read permission, it's actually activating multiple special permissions. 
    - EX: Click Advanced in the security tab.
      - When we select a basic permission like read, we're actually enabling the special permissions list folder/read data, read attributes, read extended attributes, read permissions, and synchronize, which are just fine tuned permissions.

To view special permissions on the CLI, we will use icacls:
- EX: icacls C:\windows\temp

![image](https://github.com/Andyjs789/Intro-to-Operating-Systems-and-Becoming-a-Power-User/assets/123623728/8472b1da-60a7-42c0-bf2d-32eb81040f44)

  - They would like for everyone on the system to be able to create files and folders here. You might think that we should use modify or full control for this, but we don't want users to be able to delete each other's files.
  - We see a new descriptor, IO, which indicates that this decal is inherent only. 
    - That means that it will be inherited, but it does not apply to this container; C/Windows/Temp.
  - Permissions
    - **WD** 
      - Create Files/Write Data
    - **AD**
      - Create Folders/Append Data
    - **S**
      - Synchronize
  - **Creator Owner**
    - A special user that represents the owner of whichever file the decal applies to. In this directory, and all subdirectories, whoever owns a file or folder has full control of it. 
  - icacls C:\Windows\Temp\example >> icacls.txt
    - This will create the file with all the inherited permissions into icacls.txt. 

## Linux: SetUID, SetGID, Sticky Bit

Wanting to give a user the ability of a root user without giving the privileges of a root user. 
Normally, if you need to change a file owned by root, you'd have to use sudo. But we want to be able to have normal users change these files without giving them root access.

Thanks to a special permission bit known as setuid, we can enable files to be run by the permissions of the owner of the file.

![image](https://github.com/Andyjs789/Intro-to-Operating-Systems-and-Becoming-a-Power-User/assets/123623728/b1225c45-16ee-4f60-9077-26a3473337d1)

- There's an S where there should be an X.
  - S stands for setUID
    - When S is substituted where a regular bit would be, it allows the user to run the file with the permissions of the owner of the file. To enable setuid, you can do it numerically or symbolically. 
      - Symbolically
        - sudo chmod u+s my_cool_file
      - Numerically S=4
        - sudo chmod 4755 
  - To set it for a group, it would be setGID
    - Numerically setGID=2
      - sudo chmod 2755

- **Sticky Bit** 
  - It makes it so anyone can write to a file or folder, but they can't actually delete anything. Only the owner of root can delete anything.

![image](https://github.com/Andyjs789/Intro-to-Operating-Systems-and-Becoming-a-Power-User/assets/123623728/db72375b-82e6-4aa6-97a1-63d4b99478c3)

  - There's a special permission 'T'
    - This means everyone can add and modify files in the slash temp directory, but only root or the owner can delete the slash temp directory. 
  - You can also enable the sticky bit using a numerical or symbolic format
    - Symbolic
      - sudo chmod +T my_folder
    - Numerical T=1
      - sudo chmod 1755

# Module 2 Glossary 

ACL: Access Control Lists

Administrator: A user that has complete control over a machine

Biometric data: A way of protecting your accounts and information using biometric data such as facial recognition and fingerprint

Computer management: A tool that lets you manage a local or remote computer

DACL: Discretionary Access Control List

File permissions: A process for setting permissions for who has access to certain files

Full control: A user or group with full control that can do anything they want to files

Inherit only: A permission group that means that a DACL will be inherited, but not applied to a container

List folder contents: A command that will execute and list folder contents and is an alias for Read and Execute

Mobile device management: A system used to apply and enforce rules about how the device has to be configured and used

Modify: An umbrella permission that includes read and execute and write

Primary account: The initial account you made during setup

Read and execute permission: Permissions that grant you access to read the file that exists and execute it if its runnable

Read permission: Permissions that grant you access to read the file that exists

Root user: It is the first user that gets automatically created when we install a Linux OS and has all the privileges on the OS. Also called the super user. There's technically only one superuser or root account, but anyone that's granted access to use their powers can be called a superuser too

SACL’s: System Access Control List

Simple permissions: Special or specific permissions

Single sign on (SSO): An account that grants you access to multiple accounts without require constant entry of a password or username

Standard user: A user who is given access to the machine but has restricted access to do thing like install software or change certain setting

Windows domain: A network of computers and users that are added to a central database

Write permission: A permission that allows you to make changes to a file 