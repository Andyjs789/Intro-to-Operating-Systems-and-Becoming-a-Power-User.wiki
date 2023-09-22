# Life of Process  
## Programs vs Processes Revisited    

- **Programs** 
  - The applications that we can run, like the Chrome Web Browser. 
  - A piece of software. 

- **Processes** 
  - Programs that are running. 
    - To calculate the information that our software contains, we need to give it resources so that it can be run. When processes are run, they take up hardware resources like CPU and RAM.

- **Process ID (PID)** 
  - A unique, positive number that represents a process. Because the process ID is a unique identifier, it can be used to direct signals between processes. 

## Windows: Process Creation and Termination  

- **Session Manager Subsystem (smss.exe)** 
  - The first non kernel and user mode that starts when Windows boots up. 
    - The smss.exe process is in charge of setting some stuff up for the OS to work. It then kicks off the login process called windlogon.exe. 
    - With the login process, the client server runtime subsystem called csrss.exe also is started.
      -  Handles running the Windows GUI and command-line console. 

In Windows, each new process that's created needs a parent to tell the operating system that a new process needs to be made.
  - The child process inherits some things from its parent, like variables and settings, which we can collectively refer to as an environment. 
    - But after the initial creation step, the child is pretty much on its own. 
      - EX: Opening up PowerShell and within PowerShell opening up notepad. 
        - The PowerShell is the *Parent* and the Notepad opened WITHIN PowerShell is the *Child.* 

- taskkill 
  - Halts the process. 
    - Uses the Process ID number 
      - taskill /pid 5856 (PID of notepad) 

## Linux: Process Creation and Termination    

In Linux, processes have a parent child relationship. This means that every process that you launch comes from another process. 
  - EX: less /etc/some_file | grep Hello 
    - The less command would be the parent process to the grep. 

If all processes come from another process, there must be an initial process that started this all, Init. 
  - **Init**
    - Starts up other processes that we need to get our computer up and running.
    - When you start up your computer, the kernel creates a process called init, which has a PID of one.

# Managing Processes    
## Windows: Reading Process Information    

Think of processes as programs and motion. Consider all the code for your internet browser. It sits there on your hard drive quietly waiting for its time to shine. 
Once you start it up, the operating system takes that resting code, then turns it into a running, responding, working application. In other words, it becomes a *process.*
 
On the Windows operating system, the task manager or taskmgr.exe is one method of obtaining process information. 
  - You can open it with the *Ctrl+Shift+Esc* key combination or by locating it using the start menu. 

- **Getting the PID**
  - While in task manager, you can click on the details menu option.
    - You can see a lot of other information you can get the task manager to display include the PID. 
  - **Command Prompt** 
    - tasklist 
      - Shows all the running processes.
  - **PowerShell** 
    - get-process 
      - Shows all the running processes. 

## Linux: Reading Process Information    

- **ps (Process Status)** 
  - Linux provides a utility called ps (which stands as abbreviation for “Process Status”) for viewing information related with the processes on a system. 
  - The ps command is used to list the currently running processes and their PIDs along with some other information, which depends on different options  
  - **Reading the ps list** 
    - PID
      - Process ID
    - TTY
      - The terminal associated with the process
    - STAT
      - The processes status:
        - R: Running
        - T: Stopped
        - S: Interruptible Sleep
          - The task is waiting for an event to complete before it resumes. 
    - TIME 
      - The total CPU time that the process has taken up. 
    - COMMAND
      - The name of the command we're running. 

- **ps -ef** 
  - The e flag is used to get all processes, even the ones run by other users. 
  - The -f flag is for full, which shows you full details about a process. 
  - **Breaking down the process details** 
    - UID
      - The User ID of who launched the process 
    - PID 
      - Process ID
    - PPID 
      - The parent ID 
    - C
      - The number of children processes the process has
    - STIME
      - The start time of the process
    - TTY
      - The terminal associated with the process
    - TIME 
      - The total CPU time that the process has taken up. 
    - COMMAND (CMD) 
      - The name of the command we're running.  

- ps -ef | grep Chrome
  - This will filter and give us a list of processes that have the name Chrome in them. 

> Remember everything in Linux is a file, even processes. 

To view the files that correspond to processes, we can look into the /proc directory. 
  - ls -l /proc 

## Windows: Signals    

- **Signal** 
  - A signal is a way to tell a process that something's just happened. 
    - You can generate a signal with special characters on your keyboard, and through other processes and software.
  - One of the most common signals, SIGINT.
    - SIGINT (Signal Interrupt) 
      - You can send a signal to a running process with Control C key combination. 
        - EX: Open up command prompt
          - diskpart
            - Opens a window that diskpart runs in. 
          - Control + C
            - Closes/Interrupts the diskpart window. 

## Linux: Signals    

In Linux, there are lots of signals that we can send processes. These signals are labeled with names starting with sig. 
  - SIGINT works in Linux as well. 
    - Control + C also works as well. 

## Windows: Managing Processes    

- **Process Explorer** 
  - A utility Microsoft created to let IT support specialist, systems administrators and other users look at running processes. 
![image](https://github.com/Andyjs789/Intro-to-Operating-Systems-and-Becoming-a-Power-User/assets/123623728/86c8eddb-866f-42c3-aaeb-7af43727ee30)  
  - Presented with a view of the currently active processes in the top window pane. 
  - This is useful if you need to figure out which processes use a certain file or if you want to get insight into exactly what a process is doing and how it works. 
    - You can search for a process easily in Process Explorer by either pressing Control F or clicking on the little binocular button. 
  - When you right click a process, you're given options of:
    - Kill Process
      - Kills the process
    - Kill Process Tree
      - Kills all the descendants. Any child process started from it will be stopped. 
    - Restart
      - Stop and start the process again. 
        - When restarted, the program will automatically be under procexp.exe 
          - This is because when it closed and started up, it was due to the Process Explorer. 
    - Suspend
      - Suspend and continue at a later time. 
        - The word suspended will appear in the output of Process Explorer. 
        - Does not consume the resources it did when it was active. 

## Linux: Managing Processes    

Commands: 
  - Kill 
    - Kills the process 
    - The kill command without any flags sends a termination signal or *SIGTERM.*
      - This will kill the process but it'll give it some time to clean up the resources it was using. If you don't give the process a chance to clean up some of the files it was working with, it could cause file corruption. 
  - SIGKILL 
    - Will kill the process without allowing it to clean up
    - To send a SIGKILL signal, you can add a flag to the kill command
      - kill -kill (PID) 
      - This is a last resort for the terminating process. 
  - SIGSTP 
    - It will put the process into a suspended state. 
    - To send this, you can use the kill command with the flag TSTP. 
      - kill -TSTP (PID) 
      - Control + Z also does the same. 
  - SIGCONT 
    - Continues the suspended process. 

# Process Utilization  
## Windows: Resource Monitoring    

In Windows, one of the most common ways to take a look at how the system resources are doing is by using the resource monitoring tool. 
![image](https://github.com/Andyjs789/Intro-to-Operating-Systems-and-Becoming-a-Power-User/assets/123623728/e9e3eb87-707f-4f60-9229-68434506367a)

The monitoring tool, shows an overview of all the resources on the system. Each tab is dedicated to displaying information about a particular resource on the system. 
  - You can get a less detail orientated information through the Process Explorer. 
    - Right click on the process you want to look at and then hit properties. 
      - Then click performance graph and it'll show you the CPU usage, private bytes, and I/O. 

You can also access this information on Command Line and PowerShell.
  - PowerShell
    - Get-Process
      - Without any options or flags, we get processed information for each running process on the system.
      - NPMK
        - Non paged memory the process is using. 
        - The K stands for the unit, kilobytes. 
      - This shows a lot of information, but an example of wanting to just display the top three processes using the most CPU would be:
        - Get-Process | Sort CPU -descending | Select -first 3 -Property ID, ProcessName, CPU
          - Get-Process to receive all the information
          - The | (Pipe) is used to connect the output of that command to the sort command. 
          - We sort the output of Get-Process by the CPU column, descending to put the biggest numbers first.
          - Then we pipe that information to the select command. 
          - Using select, we picked the first three rows from the output of sort and pick only the property ID, name and CPU and out to display. 

## Linux: Resource Monitoring    

Command:
  - top
    - Shows the top processes that are using the most resources on the machine.    
    - We also get a quick snapshot of total tasks running or idle. CPU usage, memory usage and more.
![image](https://github.com/Andyjs789/Intro-to-Operating-Systems-and-Becoming-a-Power-User/assets/123623728/1a1833b8-33c9-4021-aa21-0988e4b74b35)  
  - One of the most common places to check when using the top command are the fields percentage CPU and percentage MEM. 
    - This shows what CPU and memory usage a single task is taking up. 

A common situation you might encounter is when a user's computer is running a little slow. It could be for lots of reasons, but one of the most common ones is the overuse of hardware resources.
  - If you find that a top shows you a certain task is taking up a lot of memory or CPU, you should investigate what the process is doing.

Command:
  - uptime
    - This command shows information about the current time, how long your system's been running, how many users are logged on, and what the load average of your machine is.
      - Load average
        - This shows the average CPU load in one, 5, and 15 minute intervals.
  - LSOF 
    - Lists open files and what processes are using them. 
      - EX: Let's say you have a USB drive connected to your machine. You're working with some of the files on the machine. Then when you go to eject the USB drive, you get an error saying device or resource busy. You've already checked that none of the files on the USB drive are in use or opened anywhere. This is where LSOF would come in handy. 

In Linux, a load is the set of processes that a central processing unit (CPU) is currently running or waiting to run. A load for a system that is idle with no processes running or waiting to run is classified as a 0. Every process running or waiting to run adds a value of 1 to the load. This means if you have 3 applications running and 2 on the waitlist, the load is 5. The higher the load, the more resources are being used, and the more the load should be monitored to keep the system running smoothly.

# Module 5 Glossary  

-**Background processes/Daemon processes:** Processes that run or take place in the background

-**Client/Server runtime subsystem:** System that handles running Windows GUI and Command line

-**Environment:** Whatever settings or variables a child process inherits from the parent’s process

-**Multilingual user interface:** Interface that offers and support different languages

-**Processes:** Help the computer run programs 

-**Process Explorer:** A utility Microsoft created to let IT support specialists and system administrators look at running processes

-**Process ID:** Unique identifier for processes on your computer

-**Programs:** The applications that we can run

-**Resource monitoring:** The most common way to quickly take a peek at how system resources are doing

-**Session manager subsystem:** Process that is in charge of setting some stuff up to work for the OS

-**Signal:** A way to tell a process that something has just happened

-**Suspended apps:** A command that will tell the OS to suspend background mobile apps

-**Task Manager:** A Windows utility that allows you to gain information about what tasks you have running in the background 

-**Termination signal:** A kill command that will stop whatever process you tell it to

