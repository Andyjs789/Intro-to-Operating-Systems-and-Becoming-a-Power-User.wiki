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

If you type the first letter then "tab" then it will automatically choose the first directory with that letter. 
Continue to press tab to cycle through the options. 
- pwd
  - Tells you which directory you're currently in. 
- cd 
  - Stands for *Change Directory* and you just have to place the name of the directory to add it to your path. 
    >- EX: cd documents
- cd..
  - Moves up a level in directory
    - Can be used to replace a path in the directory 
      >- cd..\desktop 
- cd~ 
  - Shortcut for home directory 
    >- EX: cd ~\desktop 

## Changing Directories in Bash  

Most of commands shown for the Windows is similar to the Bash.
 - The largest difference is, of course, / instead of \ 

The difference between Bash tab complete and Windows tab complete is that if we have multiple options, it won't rotate through the options, but instead will show us all options at once. 

## Windows: Make Directories in the GUI and CLI 

**GUI** 
Right-click new. 

**CLI** 

- mkdir (make directories) 
  - EX: mkdir my_cool_folder
    - Without the _, it will try to assume every word is a new parameter to mkdir
      - Ways to work around _ 
        - Put it in quotes
          - Both ' and " work. 
        - Using back ticks ` 
          - EX: my` cool` folder 

## Linux: Make Directories in Bash 

mkdir is used here as well 

Instead of ` in windows, you can use a backslash \. 
You can also use quotes. 

## Windows Command History  

- history
  - Will show you the previous commands 
- ctrl and R 
  - Will give you a find options where it will complete your command that you are searching for depending on the letter used. 
  - if ctrl and R isn't available in the older version of PowerShell use #
    - Use # then tab to cycle through the items in your history. 
- clear 
  - clears your screen but not your history 

## Windows Copying Files and Directories 

- cp
  - to copy
    - EX: cp mycoolfile.txt C:\Users\cindy\Desktop
- Wildcard
  - A character that's used to help select files based on a certain pattern. 
    - EX: If I wanted to copy all my JPEGS 
      - * 
        - It's the pattern for anything. Essentially saying select all the files with the pattern. 
          - EX: JPEGS would be cp*.jpg and the path ~\Desktop or C:\users\andy\Desktop 

- To copy a whole directory cp 'bird pictures' ~\desktop
  - This will only copy the directory but not the contents
    - -recurse (Parameter/Flag)
      - List the contents of the directory
    - -verbose 
      - Copy doesn't output anything to the CLI by default unless there are errors. 
      - EX: cp "bird pictures" ~\desktop -recurse -verbose 

## Linux: Copying Files and Directories  

In Bash, the exact same commands can be used. 

for -recurse it will be -r

## Windows: Moving and Renaming Files, Directories 

- mv
  - Moves or renames directories
    - EX: mv .\blue_document.txt yellow_document.txt
      - This will rename the blue document into yellow 
    - EX: mv .\yellow_document.txt ~\documents
      - Moves the file into the documents 
    - EX: mv *_document.txt ~\documents
      - Moves all the files that have .txt into documents. 

## Linux: Moving and Renaming Files, Directory

- mv 
  - Will do the same and moves or renames 

## Windows: Removing Files and Directories 

- rm 
  - Removes files
    - This command does not put the file into the recycling bin, it will be completely erased. 
    - If you have permission, you will be able to delete important directories. 
      - It will ask you to confirm this deletion
        - Use the -force parameter to then delete it
          - rm 'file' -force 
        - Use -recurse to let PowerShell knows we understand the consequences. 

## Linux: Removing Files and Directories 

- rm
  - Same operations. 

# File and Text Manipulation  
## Windows: Display File Contents  

## Linux: Display File Contents  

## Windows: Modifying Text Files   

## Linux: Modifying Text Files  

## Windows PowerShell  

## Windows: Searching within Files   

## Windows: Searching within Directories  

## Linux: Searching within Files  

## Windows: Input, Output, and the Pipeline  

## Linux: Input, Output, and the Pipeline  

## Windows and Linux Advanced Navigation  
