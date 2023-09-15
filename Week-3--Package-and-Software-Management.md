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