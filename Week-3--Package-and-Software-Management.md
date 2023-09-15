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

## Linux: Archives  

7-Zip is also available to use in Linux. 
  - To extract the file using 7-Zip, use the command 7z and the flag e for extract, and then the file you want to extract. 
  >- EX: 7z e my_archive.tar (This extracts from a tar file) 

## Windows: Package Dependencies 

**Dependencies** 
  - Dependencies is a rewrite of the legacy software Dependency Walker which was shipped along Windows SDKs, but whose development stopped around 2006. Dependencies can help Windows developers troubleshooting their dll load dependencies issues. 
  - Counting on other pieces of software to make an application work, since one bit of code depends on another. 
    - **Dynamic Link Libraries (DLL)** 
      - A library that contains code and data that can be used by more than one program at the same time. Also, it's code that is bundled together to a single unit. 
        - This means all that shared code doesn't need to be loaded into memory for each application that wants to use it. Less memory overall is used. 
      - A given installation package will have all the resources and dependencies like DLLs right there in the package. The Windows installer will also handle managing those dependencies and make sure they're available to the program (MSI). 

DLL hell is a problem of the past. To fix it, most shared libraries and resources in Windows are managed by something called side-by-side assemblies or SXS.
  - **Side-by-side Assemblies (SXS)** 
    - Most of these shared libraries are stored in a folder at c\windows\winsxs.
    - The SXS system also supports access to multiple versions of the same shared library automatically so that other applications using the same library won't suddenly stop working. 

If an application needs to use a shared library to perform a task, that library will be specified in something called a manifest.
  - **Manifest** 
    - This tells Windows to load the appropriate library from the SXS folder. 
    - In addition to manifest, the SSX system and installers bundle dependencies together in their installation packages.

**Windows Package Manager** 
  - It helps install and maintain the libraries and other dependencies that your installed software needs to use.
    - find-package
      - Locates software along with its dependencies. 

EX:
Let's say you wanted to install the Sys internals package, which is a set of tools released by Microsoft that can help you troubleshoot all sorts of problems on your Windows computers. 
  - Find the Sys internal package
    - Find-Package sysinternals - Includedependencies 
      - An error pops up
        - This error pops up because the default source of packages in PowerShell is the PowerShell gallery, which doesn't contain the Sys internals package. 
          - Therefore we tell PowerShell where it is. 
            - Chocolatey 
              - Used to get software and software updates installed on many machines at once. Like many DevOps tools, Chocolatey is used to automate repetitive tasks. Specifically, Chocolatey can deploy software packages, applications, zips, binaries, scripts, and installers on Windows machines.
    - Add a package source (Chocolatey)
      - Register-packagesource -name choclatey -providername chocolatey -location http://chocolatey.org/api/v2 
    - Verify both sources of software are good to go
      - Get-packagesource 
    - Then locate again
      - Find-package sysinternals -includedependencies 
    - Install it with Install-package

# Package Manager  
## Windows: Package Manager 

The "apt" command is an advanced package tool is actually a package manager for the Ubuntu operating system. 

**Package Manager** 
  - Makes sure that the process of software installation, removal update and dependency management is as easy and automatic as possible. 

Chocolatey: 
Chocolatey is built on some existing Windows technologies like PowerShell and lets you install any package or software that exists in the public Chocolatey repository. You can add any software that might be missing to the public repository. You can even create your own private repository if you need to package something like an internal company application. Configuration management tools like SCCM and Puppet even integrate with Chocolatey. 

## Linux Package Manager 
    
Package manager is APT for Ubuntu. 
  - APT package manager is used to extend the functionality of the package. It makes package installation a lot easier. It installs package dependencies for us, makes it easier for us to find packages that we can install, cleans up packages we don't need, and more. 

Installing the open-source graphical editor GIMP using APT.
  - sudo apt install gimp 
    - APT grabs the dependencies that this package requires automatically and asks us if we want to install it. 
    - It shows 0 upgraded 18 newly installed, zero removed and 16 not upgraded. This gives us a good overview of what we're doing to the packages on our machine.
  - sudo apt remove gimp 
    - Removes the package 
    - Removes dependencies for us that we're not using anymore because we don't need gimp. 
  - We didn't have to download the gimp package when installing, but how?
    - Thanks to package repository. 
    - The repository source file in Ubuntu
      - /etc/apt/sources.list 
    - Your computer doesn't know where to check for software if you don't explicitly add the package or repository links to this file. 

**Personal Package Archives (PPA)** 
  - Hosted on Launchpad servers
    - A website owned by the organization canonical limited. 
      - It allows open-source software developers to develop, maintain, and distribute software. 
      - You can add PPAs like you would a regular repository link but be a little careful when using a PPA instead of the original developers repositories. PPA software isn't as vetted as repositories you might find from reputable sources like Ubuntu. They can sometimes contain defective or even malicious software. 

Repositories update frequently by their repository managers. You can get the latest package updates with the "apt update" and "apt upgrade" commands. 
  - The apt update command updates the list of packages in your repositories so you get the latest software available, but it won't install or upgrade packages for you.
  -  You can use apt upgrade and it'll install any outdated packages for you automatically. 

# What's happening in the Background?  
## Windows: Underneath the Hood  

What happens in the underlying technology when you install or remove a program? 
- If the EXE contains code for a custom installation that doesn't use the Windows installer system, then the details of what happens under the hood will be mostly unclear. This is because most Windows software is distributed in closed source packages. 
  - **Closed Packages** 
    - Packages where you can't look at the source code to see what the program is doing.
      - You can use certain tools to check out the actions the installer is taking.
        - One way is to use the process monitoring program provided by the Microsoft Sys internals toolkit. 
          - This will show you any activity the installation executable is taking, like the files it writes and any process activity it performs. 

What about an MSI file or an executable wrapping and MSI? 
  - The application itself will be close sourced, so you won't be able to peek at the source code to see what it does. But installation packages that use the MSI format have a set of rules and standards they need to conform to so that the Windows installer system can understand their instructions and perform the installation. 
  - There are actually a combination of databases that contain installation instructions in different tables, along with all of the files, objects, shortcuts, resources and libraries the program will need all grouped together. The Windows installer uses the information stored in the tables in the MSI database to guide how the installation should be performed. 

**orca.exe** 
  - Orca is part of the Windows SDK or Software Development Kit, but you don't need to be a programmer to use it. Orca can help you edit or create Windows installer packages. 

## Linux: Underneath the Hood  

In Linux, software installations are more clear. 
Let's say we had an archive to install: 
  - Flappy app package
    - ls -l flappy\ app/
      - 3 lines appear: Flappy_app_code, README, and setup_script. 
        - Flappy_app_code 
          - This is a script file that will run a bunch of tasks on the computer in order to set up the package and then flappy app code. This is the actual software code.
        - README 
          - Standard file contained in source archives that has information about the archive.
        - Setup_script
          - Tells us how to install our package. 
            - A sample setup script can contain program instructions like compile flappy app code into machine instructions. Copy compiled flappy app, binary to /bin directory, or create a folder to /home / whatever the user name for flappy app is. 

In the end, the software developers decide what their software needs to work and runs tasks to get it working. It's up to the developer whether those tasks are creating files or updating directories. 

# Device Software Management   
## Windows: Devices and Drivers  

**Driver** 
  - Used to help our hardware devices interact with our operating system. 
  - In Windows, Microsoft groups, all of the devices and drivers on the computer together in a single Microsoft management console called the device manager. 
    - This grouping usually happens automatically when you plug in a new device, it's part of the plug and play system that Windows uses to automatically detect new hardware plugged into your computer.
  - When you plug in a new device, windows operating system will go through some steps to make it work.
    - First is to ask for the hardware ID which most hardware manufacturers will assign. 
      - Once Windows has the new devices hardware ID, the OS uses it to search for the right driver for the device. It looks for in a few places, starting with a local list of well known drivers. 
      - Windows will take the driver software it found and install it, so you can use your new device. 

## Linux: Devices and Drivers  

Ubuntu has a slightly messier way of showing us device management. In Linux, everything is considered a file, even hardware devices.
When a device is connected to your computer, a device file is created in the /dev directory.
  - **Character Devices** 
    - Keyboards or mouse transit data character by character. 
  - **Block Devices** 
    - USB drives, hard drives, and CDROMs transfer blocks of data. A data block us just a unit of data storage. 
    
So far, we've seen dash, which stands for a regular file, and a D, which stands for directory. But in this output, we can see we have a few other file types. Some of them have B for block device and C for character device.  
Some Block devices: 
  - You'll see a few files that start with /dev, /sda or /sdb. 
  - **Sd devices** 
    - Mass storage devices like our hard drives, memory sticks, etc. 
    - If you see an "a/b/c" after "sd" it just means the it was detected by order depending on which came to the computer first. 

Updating Drivers for Linux:
  - Device drivers aren't stored in the /dev directory. Sometimes they're part of the Linux kernel.
    - Kernel of our machine handles the interaction with hardware. The kernel is really monolithic piece of software that has lots of functions, including support for lots of hardware. 
      - Normally a lot of hardware support is built into the kernel so when you plug in a device, it automatically works. 
        - If there are devices that don't have support built into the kernel, they most likely have something called a kernel module. 
          - **Kernel Module** 
            - Extends the kernels functionality without them actually touching it. If you need to install a kernel module for a specific type of device, you can install it the same way we've been installing all software in Linux. 

# Windows: Operating System Updates  

**Security Patch** 
  - Software that's meant to fix up a security hole.
    - When you have an operating system update with security patches, it's vital that you install it right away. 

In versions of Windows before Windows 10z you can tell Windows to manage your updates in a few different ways. You can have the Windows update client install updates and patches that Microsoft releases automatically or you can let Windows update know that you want to decide whether or not you'd like to download and install them. You can even turn off updating entirely, but this is not recommended. 

Windows 10 does things differently. Instead of downloading a handful of independent updates that you can choose to apply or not apply to your computer, updates are cumulative. This means that every month a package of updates and patches is released that supersedes the previous month's updates.

# Linux: Operating System Updates  

When using the apt update and apt upgrade command, they might already install security updates for you. But when you run apt upgrade, it doesn't upgrade the core operating system. 

In Windows, our OS package is Windows 10, in Linux, it's the kernel along with other packages. 
  - The kernel controls the core components of our operating system. Like our word processors, the kernel is just another package. 
  - The kernel developers regularly include security patches, new features and fixes for bugs in their updates. To find out what current kernel version we have, the new command "uname" will be used. 
    - **uname** 
      - Gives us the system information. 
      - If you use the -r flag for kernel release you'll see what kernel version you have. 
        - uname -r 
  - To update the kernel and other packages, we use our apt command with full-upgrade. 
    - Before running this command, remember to update your application sources with apt update, sudo apt update. 

# Module 3 Glossary 

- **App Store apps:** A Package Manager that acts as a repository

- **App store repository:** A app store service that also acts as a repository

- **App stores:** A central managed marketplace for app developers to publish and sell mobile apps

- **APPX:** An APPX is another way to package contents of a file to act like a unit of distribution

- **Archive:** An archive is comprised of one or more files that are compressed into a single file" for verb agreement

- **Block devices:** A system that acts like USB drives and hard drive by transmitting data

- **Cache:** The assigned stored location for recently or frequently accessed data; on a mobile app it is where anything that was changed or created with that app is stored 

- **Character devices:** A way to transmit data character by character like a keyboard and mouse

- **Chocolatey:** A third party package manager for Windows

- **Closed source packages:** A source code that does not allow public access

- **Debian(.deb):** A Debian package is packaged as a .deb file

- **Device manager:** A console management system for your device

- **Driver:** Used to help our hardware devices interact with our Operating System

- **Dynamic-link libraries:** Programs that want to use functionality that the code provides can tap into it if they need to (shared libraries) 

- **Enterprise app management:** A management system that allows an organization to distribute custom mobile apps

- **Executable file:** A file containing instructions for a computer to execute when they’re run

- **Hardware ID:** A special string of characters assigned to hardware

- **Having dependencies:** A process of counting on other pieces of software to make an application work since one bit of code depends on another in order to work

- **Installing from source:** A process of installing from a source

- **Kernel module:** It extends the kernel's functionality so developers don't have to actually touch the Linux kernel

- **Library:** A way to package a bunch of useful code that someone else wrote

- **Manifest:** A library used if an application needs to use a shared library

- **Microsoft Install Package(.msi) and MSI files:** Microsoft Install Package is a file extension used to guide a program called Windows Installer in the installation, maintenance, and removal of programs of the windows operating systems. MSI files are a combination of of databases that contain installation instructions in different tables along with all the files

- **Mobile applications:** Software that is distributed on mobile OS devices 

- **Packaged archives:** The core or source software files that are compressed into one file

- **Packaged managers:** An application that makes package installation and removal easier

- **Personal package archives:** A software repository for uploading source packages to be built and published 

- **Portable Executable (PE) format:** Windows unique version of .exe

- **Process monitoring:** A way of monitoring what processes are happening during installation

- **Repository:** A server that acts like a central storage location for packages

- **SD devices:** Mass storage devices like hard drives

- **Security patch:** A piece of software that is meant to fix up a security hole

- **Side-by-side assemblies:** A system that manages most shared libraries and resources on Windows and supports access to multiple versions of the same shared library automatically

- **Side-loading:** A process of installing mobile apps directly without using an app store

- **Sysinternals package:** A set of tools released by Microsoft that can help you troubleshoot

- **Windows store:** A Windows store is an application repository or warehouse where you can download and install universal Windows platform apps

- **Windows update client service:** System that runs in the background on your computer to download and install updates and patches for your operating system

