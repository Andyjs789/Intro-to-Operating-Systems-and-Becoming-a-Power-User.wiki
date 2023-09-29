# Remote Access 
## Remote Connections on Windows    

**SSH** 
- Secure Shell (SSH) is a network protocol that gives users a secure way to access a computer over an unsecured network. SSH enables secure remote access to SSH-enabled network systems or devices and automated processes. It also allows for secure remote access to transfer files, use commands and manage network infrastructure.

**PuTTy** 
-  A free open source software that you can use to make remote connections through several network protocols including SSH. 
![image](https://github.com/Andyjs789/Intro-to-Operating-Systems-and-Becoming-a-Power-User/assets/123623728/28ba67dd-21ca-4e3d-a6a5-0aacb7b47061)

    - Make note of the host name, port and connection type option. 
      - Port will default to 22
        - This is the default port the SSH protocol uses
      - The connection type is set to SSH 
      - Type the host name or IP address of the computer you want to connect to. 
  - On the Command Line
    - putty.exe -ssh cindy@104.131.122.215 22 
      - Type the connection type -ssh
      - The User and IP address
      - Select a Port to use (22) 
  - Plink (PuTTy Link) 
    - Built into the command line
    - Remote SSH connections 

Microsoft provides a way to connect to other Windows computers called the remote desktop protocol. 
  - **Remote Desktop Protocol (RDP)** 
    - Provides users with a graphical user interface to remote computers provided the remote computer has enabled incoming RDP connections.
    - **Microsoft terminal services client (mstsc.exe)** 
      - Used to create RDP connections to remote computers. 

You can enable remote connections on your computer by opening up the start menu, right clicking on this PC, then selecting properties, from there, select remote settings. And then pick an option from the remote desktop portion of the panel. You should only let users who you trust do this.

## Remote Connection: File Transfer on Linux    

- Command
  - SCP (Secure Copy)
    -  A command you can use in Linux to copy files between computers on a network. It utilizes SSH to transfer the data. 
    - scp /home/cindy/desktop/myfile.text cindy@104.131.122.215
      - Sends from where the file is located to the user/IP address
        - The following will ask for a password for the user. 
          - ls to see if it copied successfully. 

## Remote Connection: File Transfer on Windows    

The PuTTY package comes with a tool called the PuTTY Secure Copy Client or pscp.exe.
  - Can use it to copy files in a very similar way to the Linux SCP command.
    - pscp.exe ~\desktop = pscp.exe C:\Users\cindy\desktop\my_file.txt cindy@104.131.122.215 
      - Sends from where the file is located to the user/IP address
        - The following will ask for a password for the user. 
          - ls to see if it copied successfully. 

Windows came up with a built in mechanism to share files by using the concept of shared folders. You tell Windows you want to share a folder with a person or group of people, then drop some files into it. Anyone you've shared the folder with can then access those files. 
  - Right click on the folder
    - Hit share with options, and choose the people to share it with. 
  - To receive the files:
    - This PC to the computer tab
      - Map the folder directly to your computer with the map network drive option. 
      - On another computer, you can visit it directly from the run box by typing in backslash whatever the computer name is, and then backslash the folder name that you mapped it to. 

Command line: 
  - net share
    - Ex of showing everyone your shareme file: 
      - net share ShareMe=C:\Users\cindy\desktop\ShareMe /grant:everyone, full 

# Virtualization  
## Virtual Machines    

Virtual Box 
![image](https://github.com/Andyjs789/Intro-to-Operating-Systems-and-Becoming-a-Power-User/assets/123623728/bfb6dcf5-bd3f-44ed-b92d-74858546bd49)

  - Go to New 
    - Choose a name, the type of OS, and the version you want to run. 
  - How much RAM
  - How much Hard drive space to dedicate to VM
  - etc... default for the rest if nothing specific 
  - You hit Start at the end and the OS will run. 

What if its decide we want to use more than one gigabytes for the OS? On a physical machine, we'd have to buy more RAM and install it. Instead it's just a setting change. 
  - Modifying hardware resource allocation to VM
    - Right-click on the VM
      - Settings 

# Logging  
## The Windows Event Viewer     

You can launch the Event Viewer either from the Start menu or by typing in **eventvwr.msc** from the run box. 
![image](https://github.com/Andyjs789/Intro-to-Operating-Systems-and-Becoming-a-Power-User/assets/123623728/53490b8e-96bd-46cd-9d85-2f6f3f2e14aa)

  - The default view of the Event Viewer shows is a summary of potentially important recent events. 
  - Left hand pane
     - Custom View 
       - With a custom view, you can create a filter that will look across all the event logs the event viewer knows about, and tease out just the information you're interested in. 
          - To create click on the 'Create custom view' on the right pane. 
          - Choose the options that you want to show, in this case we'll use error and critical to show errors. 
          - Change the Logged to the time you want to show the data across. 
          - Then choose which logs you want to view.
          - Choose a name for the Custom View. 
     - Windows Logs
        - Contain event logs that are generally applied to the whole operating system.
          - Depending on what you are looking for, you can select between the logs:
            - Application, Security, Setup, System, Forwarded Events
              - EX: If you want to look for who accessed the computer; security log. 
     - Applications and Services Logs
       - This category contains logs that track events from a single application or operating system component instead of the system-wide events of the Windows logs category. 
         - EX:  If you are having trouble with PowerShell and wanted to get more information about it, checking out the PowerShell log under applications and services log would be a great first step.
     - Subscriptions 
  - Each event is important regardless of level and each tell their own log
    - Information
      - lowest
    - Critical 
      - highest 

## Linux Logs    

Logs are located in the /var/log 
![image](https://github.com/Andyjs789/Intro-to-Operating-Systems-and-Becoming-a-Power-User/assets/123623728/d1b8e08c-d7b7-414c-b487-a251ee5ec20d)

  - Common File names:
    - /var/log/auth.log
      - Authorization and security-related events are logged here.
    - /var/log/kern.log 
      - Kernel messages are logged here 
    -  /var/log/dmesg
      - System startup messages are logged here. 
 
- /var/log/syslog 
    - Shows almost everything on your system except off events. 
    - When troubleshooting issues with user machines /var/log/syslog will usually contain the most comprehensive information about your system. That should be your first stop. 
![image](https://github.com/Andyjs789/Intro-to-Operating-Systems-and-Becoming-a-Power-User/assets/123623728/ca642e08-2150-40e0-869e-7b7dbc8bc27b)

  - The first column is the time
    - But depending on the log, you might see a time format you aren't familiar with. Like a long string of numbers such as 150-153-8594.
      - Timestamps found in a format like this are referred to as *Unix* or *Epoch time.* 
        - **Unix Epoch** 
          - It's the number of seconds since midnight on January 1, 1970. A zero hour for Unix-based computers to anchor their concept of time.

**Log Rotation** 
  - System makes sure there is room for more logs by cleaning out old log files. 
    - You might want to investigate an event that happened a month ago. You can change your log rotation settings to make sure not to delete events that are that old. 

**Centralized Logging** 
  - Analyzing multiple systems at once to a central location. 

## Working with Logs    

Linux: less /var/log/syslog |grep error 
![image](https://github.com/Andyjs789/Intro-to-Operating-Systems-and-Becoming-a-Power-User/assets/123623728/fa1207bd-7951-46b4-b6de-04dcc91a8e6b)

  - This will grab all the logs that have error within the name. 

Make sure to see if the errors are all coming from a root error. 

Looking at the logs in Real time
  - Command
    - tail 
  - tail -f /var/log/syslog
![image](https://github.com/Andyjs789/Intro-to-Operating-Systems-and-Becoming-a-Power-User/assets/123623728/78e3dd70-50d0-464f-bc3e-11a141a55d79)

  - Turn off Bluetooth in the top right corner and all the information logging data will be in real time. 

##
