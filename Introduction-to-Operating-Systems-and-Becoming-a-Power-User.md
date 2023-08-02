# Basic Commands  
## List Directories in a GUI 

In windows, file systems are assigned to drive letters such as C or D or X; each drive letter is a file system. 

- **Root Directory** 
  - The parent for all other directories in the file system. 
    - The C: Drive root folder is a **Parent Directory** and the contents inside are **Child Directories**
    - C\ and X\ 
> Subdirectories are separated by backslashes (\), Linux uses forward slashes (/) 

- **Size of the File vs Size on Disk** 
  - Size of the file is the actual size of said file.
  - Size on Disk is the how much space it occupies on the hard drive. 

- **Absolute Path** 
  - One that starts from the main directory
- **Relative Path**
  - The path from your current directory. 

## Windows: List Directories in CLI (Command Line Interfaces)  

- There are a couple of command line interfaces on Windows. 
  - Command Prompt 
  - PowerShell 
    - A lot of commands used for PowerShell is similar to others. 
      - **PowerShell Commands** 
        - ls (List directory)
          - Not a command but more of a parameter. 
        - ls C:\ 
          - Shows all the directories in the root of your C drive.
            - **Program Files (x86)** 
              - Contains most of the applications and other programs that are installed in Windows. 
            - **Windows**
              - Where the Windows operating system is installed. 
        - Get-Help
          - Text describing the parameters of the 'ls' command. 
        - Get-Help ls-Full 
          - More detailed parameters. 
        - -Force C:\
          - Sees all the hidden files in the directory. 

## Linux: List Directories 

Main directory in Linux filesystem is called a **Root Directory**

Uses forward slash / instead of backwards \
> /home/Cindy/Desktop

- **Linux Commands** 
  - ls /
    - All the directories under the root directory. 
      - **/bin** 
        - Stores our essential binaries or programs.
          - the ls command is located in the /bin folder. 
      - **/etc** 
        - Stores important system configuration files. 
      - **/home**
        - Personal directory for users. Holds documents, pictures and etc. 
      - **/proc** 
        - Contains information about currently running processes. 
      - **/user**
        - Does not contain our user files, meant for user installed software.
      - **/bar**
        - Stores our system logs and basically any file that constantly changes. 
  - **Flag**
    - A way to specify additional options for a command. 
      - Can specify a flag by using a hyphen (-). 
      - Every command has flag options. 
        - ls --help 
          - Gives what commands can be used with ls and what they do. 
  - **Man (Manual)** 
    - man ls
      - Gets the same information as --help but with more details. 
  - -l 
    - Shows detailed information about files and folders in the format of a long list. 
      - Categories/Outputs 
        - The first column here are file permissions. Okay, next up is the number of links a file has. Next, we have the file owner, then the group the file belongs to. Groups are another way we can specify access. So then we have the file size, the time stamp of last modification. And finally the file or directory name.
  - -a (All Option)
    - Shows all the files in the directory including hidden files. 
    
## Windows: Changing Directories in the CLI

