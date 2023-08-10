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
- **Wildcard** 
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

Commands:
- cat (concatenate)
  - Allows you to display a specific line or lines from a file to have a quick look.
- more
  - Will get the contents of the file, but will pause once it fills the terminal window.
    - When the more command is ran, we're launched into a separate program from shell. This means that we interact with the more program with different keys. 
      - **Enter key** 
        - Advances the file by one line. 
      - **Space**
        - Advances the file by one page 
          - The page is one terminal window size
      - **Q key**
        - Allows you to quit out of more and go back to your shell. 
- -head (parameter)
  - Add a number after -head parameter to show the amount of lines you want. 

## Linux: Display File Contents  

Commands:
- cat
  - Similar to windows
- less
  - Similar to more but with more functionality
  - Different keys 
    - **Up and Down keys and Page up and Page Down**
    - **g key (lowercase)** 
      - This moves to the beginning of a file 
    - **G key (capital)**
      - This moves to the end of a text file
    - /word_search 
      - Used like the find function
    - **q** 
      - This will quit
- -head
  - Will show you the first 10 lines of the file
- -tail
  - Will show you the last 10 lines

## Windows: Modifying Text Files   

Recommended Notepad++ 
- Can open multiple files and tabs
- **Syntax Highlighting**
  - Displays text in different colors and fonts to help you categorize things. 

No good default editor for the CLI, but can edit the file text by opening up through CLI to notepad++. 
  >- EX: start notepad++ hello.txt 

## Linux: Modifying Text Files  

Lots of editors for Linux, but will focus on **nano**. 
- To edit a file in nano, just type nano then the filename. 
- All the commands will be shown at the bottom but you can edit the text just like any other text editor. 

## Windows PowerShell  

Commands:
- Get-Alias
  - Gets the aliases in the current session. This includes built-in aliases, aliases that you have set or imported, and aliases that you have added to your PowerShell profile. By default, Get-Alias takes an alias and returns the command name. 
    >- EX: Get-Alias ls > ls = Get-ChildItem THEREFORE Get-ChildItem C:\ = ls
      >- The reason it's childitem is because the parent is the root directory and the child is the contents inside. 

There are 3 ways to execute commands. 
- Real PowerShell commands
- Aliases
- cmd.exe
  - Commands from the old MSDOS days of Windows, but they can still be run due to backwards compatibility.
    - dir 
      - This is the equivalent of ls
    - /?
      - This is the same as get-help 

## Windows: Searching within Files   

To search for a word existing in multiple files:
- GUI
  - **Windows Search Service**
    - This service indexes files on your computer by looking through them on a schedule. It then compiles a list of names and properties of the file that it finds into a database, this is a time consuming and resource intensive process. So on many Windows servers though search service isn't installed or is disabled, on Windows 8 and Windows 10 desktop computers it's often enabled for files in your home directory, but not for the entire hard drive. By default, the Windows Search Service will let you find files based on their name, path, the last time they were modified, their size or other details, but by default you can't search for words inside the files. 
    - How to enable: 
      - Open the Start menu and then type indexing, you'll see the indexing options in your results of the search, click on that.
      - Now we want to change the settings for the user folder which is where all the home directories are stored. Select Users and then click Advanced.
      - Now select the File Types tab and select Index Properties and File Contents, click Ok. Now close out of the indexing options. When you do this, the Windows Search Service will start to rebuild the index based on your new settings. This could be super fast or it could take a while, it all depends on how many files you have and how large they are. On this system, I've already let the re indexing complete. Now I can use Windows Explorer in my home directory to find files that have a specific word in them.

    - To do this in *Notepad++* just press CTRL+SHIFT+F to open the Find in Files dialog. 

- PowerShell 
  - sls (Select Desk String) also Select-String
    - Finds words or other strings of characters and files. 
    - Strings are a way for the computer to represent text. 
    - Could be a word, part of a word, a phrase or more complicated patterns.

## Windows: Searching within Directories  

Commands: 
- -Filter 
  - Will filter the results for file names that match a pattern
  - EX: To search for executable files
    - ls 'C:\Program Files\' -recurse -filter *exe

## Linux: Searching within Files  

Commands
- grep
  - similar to the Select-String command
  - Can use to search in multiple files
    >- EX: grep cow *_animals.txt 

## Windows: Input, Output, and the Pipeline  

Every Windows process and every PowerShell command can take input and can produce output. To do this, we use something known as I/O streams or input/output streams.

Each process and Windows has three different streams:
- stdin (standard in)
- stdout (standard out)
- stderr (standard error) 
You provide input to a process by adding things to the standard instream, which flows into the process. When the process creates output, it adds data to the standard out stream, which flows out of the process.
At the CLI, the input that you provide through the keyboard goes to the standard instream of the process that you're interacting with. This happens whether that's PowerShell, a text editor or anything else. 
The process then communicates back to you by putting data into the standard out stream, which the CLA writes out on the screen that you're looking at. 

Commands
- echo
  - Alias: Write-Output
  - Prints out our keyboard input to the screen. 
- > (redirect or operator)
  - Lets us change where we want our standard output to go.
    - Instead of having the output come out on our screen, it would go to said destination. 
      - If the file exists, it will override it for us, otherwise, it will make a new file. 
- >>-Append
  - If we don't want to overwrite an existing file, we use this parameter. 
  - Append is to add on as an attachment. 
- < (redirect or operator)
  - Instead of getting inputs from the keyboard, it gets it from the file that we're requesting 
- | (Pipe operator (SHFT+\))
  - To send the output of one command to the input of another command. 
  - This will pass the output of cat to the input of select-string. 
    - EX: cat words.txt | select-string st
      - This will show the list of words that have st in it's wording. 
    - EX" cat words.txt | select-string st > st_words.txt 
      - This will create a new file called st words with the words in it.
- $null
  - It's nothing
  - A special variable that contains nothing, literally a blackhole. 

We see errors like we're supposed to. But what if we didn't want to see these errors? It turns out we can just redirect the output of error messages in a different output stream called standard error. The redirection operator can be used to redirect any of the output streams, but we have to tell it which stream to redirect.
- rm secure_file 2>errors.txt. 
  - This moves the error message to error.txt 
  - The 2 
    - Each output streams are numbered
      - 1. stdout - the output
      - 2. stderr - the error

## Linux: Input, Output, and the Pipeline  

Similar to Windows, Linux has three different streams:
- stdin (standard in)
- stdout (standard out)
- stderr (standard error) 

To redirect messages in Linux 
- ls/dir/fake_dir 2>error_output.txt
  - This will make a file error_output and the error message will appear there. 

/dev/null = $null

## Windows and Linux Advanced Navigation  

**Regular Expressions** 
- Used to help you do advanced pattern-based selections. 

# Module 1 GLossary  

- **Absolute path**: It is one that starts from the main directory

- **Alias**: A nickname for common commands

- **Appending flags**: A way to add the data of the file without erasing existing data

- **Bash**: The language used to interact with the shell

- **CLI**: Command line interpreter

- **Command line**: A text interface program for a computer that inputs text commands and translates them to the operating system

- **Escape characters**: A concept that means that the next character after the back tick should be treated literally

- **.exe**: A file extension found in Windows for an executable file 

- **Groups**: A collection of users

- **GUI**: A graphical user interface

- **Hidden files**: A set of files that are not visible either to avoid alteration or simply because you don’t want someone to see them

- **Hot key**: A keyboard shortcut that does a particular task

- **I/O Streams**: An input stream handles data flowing into and out of a program

- **Parameter**: A value that is associated with a command 

- **Parent directory & child directories**: A parent directory is a directory that houses all subsequent child directories

- **Paths**: A main directory that branches off and holds other directories and files

- **Prompt**: A prompt shows you which directory you’re currently in

- **Regular expression**: A pattern matching language that describes words, phrases, or more complicated patterns; regular expressions are used to help you do advanced pattern based selection

- **Relative path**: It is a path from your current directory

- **Root directory**: A parent directory for all other directories in a file system

- **Shell**: A shell is a command line interpreter for Linux

- **Standard error (stderr)**: A data stream that redirect the output of error messages in a different output stream. It works both in Linux and Windows

- **Standard In (stdin)**: A data stream in which the input that you provide through the keyboard goes to the standard in stream of the process that you're interacting with. It works both in Linux and Windows

- **Standard out (stdout)**: A data stream that when a process creates output, it adds data to the standard out stream, which flows out of the process. It works both in Linux and Windows

- **Stdin, stdout, stderr**: Three data streams created when you launch a Linux command

- **Subdirectories**: A directory below or at a deeper level in the directory hierarchy

- **Tab completion**: A way to auto-complete a command or file names and directories 

- **Wildcard**: A character that is used to help select files based on a certain pattern

- **Windows Search service**: A service that indexes files on your computer by looking through them on a schedule