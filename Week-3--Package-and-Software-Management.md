# Software Distribution  
## Windows: Software Packages  

Software is usually packaged as a dote exe or executable file. 
  - **Executable File** 
    - Contain instructions for a computer to execute when they're run. 
      - Can be an MSI or a standalone custom installer. 
        - The standalone would have to come with all of the instructions. 
          - If you want precise granular control over the actions Windows takes when installing your software, then go custom. 

**Microsoft Install Package (MSI)** 
  - Used to guide a program called the Windows Installer in the installation, maintenance, and removal of programs on the Windows operating system.
  - Contains an installation database, summary information, and data streams for each part of the installation. The .msi file may also include internal source files and external source files needed for the installation. Windows Installer uses the information contained in the .msi file to install, maintain, and remove programs on Windows.  

**Windows Store** 
  - An application repository or warehouse where you can download and install universal Windows platform apps. 
    - Can run on any Windows devices like desktops or tablets. 
    - They use a format called APPX.

**Installing software on Command Line** 
  - A positive is that you can write a script or use a configuration management tool to install some software automatically without needing a human to click buttons in an installation wizard.
  - You open up a command prompt or PowerShell, change into the directory where the executable is and type in its name.
v- You can also just type the absolute path of the EXE from wherever you are in the file system, like this: C:\Users\cindy\Desktop\hello.exe.
  - Use the \? when running a package from the command line to see what kinds of sub commands the package might support. 

## Linux: Software Packages  

**Debian** 
  - Ubuntu uses
  - Packaged as a .deb 
    - To install you need to use the dpkg command
    - Use the "-i" flag for the install 
      >- EX: $ sudo dpkg -i atom-amd64.deb
    - To remove use the "-r" flag
    - To find other Debian packages that are installed, use dpkg-l (L for list) 
      - When you want to search for a specific package, use the GREP command. 
        >- EX: sudo dkpg -l grep atom 

## Windows Archives  

Popular archive types are .TAR, .Zip and .RAR

**Archives** 
  - Comprised of one or more files that's compressed into a single file. 

**Packaged Archives** 
  - The core or source software files that are compressed into one file. 

**Extracting and Compressing Archives in Command Line** 
  >-EX: Compress-archive -Path C:\User\Cindy\Desktop\CoolFiles\ ~\Desktop\Coolarchives.zip 
    - This will take everything from the Cool Files directory and compress it into the Coolarchives.zip.

