# Filesystems  
## Review of Filesystems  

- **Filesystem** 
  - A file system is used to keep track of files and file storage on a disk. Without a file system, the operating system wouldn't know how to organize files. 
    - Default file systems:
      - Windows: NTFS
      - Ubuntu: ext4 
    - Cross operating system support is minimal. 
      - NTFS can go to ext4 but not vise versa. 
        - You would need to wipe/reformat or wipe the USB drive and add a file system that's compatible with all three operating systems.  
    - Fat32 supports all of the systems. 
      - Shortcomings:
        - Can't be larger than 32gigabytes. 
          - Might be enough for a small USB drive, but not really great for much else. 

## Disk Partitioning and File System Essentials  

- **Partition** 
  - A piece of the disk that you can manage. 
    - When creating multiple partitions, it gives the illusion that you're physically dividing a disk into separate disks. 
  - Can place both Linux and Windows OS's together on one disk. 
    - Just switch partitions to use the other. 
> When formatting a file system on a partition, it becomes a volume. 

- **Partition Table** 
  - Tells the OS how the disk is partitioned. 
    - Tells you which partitions you can boot from, how much space is allocated to partition, etc. 
  - There are two main partition table schemes: 
    - **Master boot record (MBR)** (Old Standard)
      - A traditional partition table and it's mostly used in the Windows OS. 
      - Only lets you have volumes sizes of two terabytes or less.
      - Uses **Primary Partitions** 
        - You can only have four primary partitions on a disk. If you want to add more, you have to take a primary partition and make it into something known as an extended partition. 
          - Inside the extended partition, you can make a logical partition. 
    - **GUID Partition Table (GPT)**
      - A volume size greater than two terabytes and it only has one type of partition. 
        - You can make as many as you want 

Earlier we learned a bios standard called *UEFI*. To use UEFI booting, your disk has to use the and partition table.

## Windows: Disk Partitioning and Form Filesystem  

- Example: Reformatting a USB stick. 
  - Get to Computer Management in settings. 
  - When clicking on USB, it will first show FAT32. 
  - 5 options appear when formatting
    - *Volume Label:* 
      - Name 
    - *File system:*
      - Changes from FAT32 to NTFS for windows 
    - *Allocation Unit Size:* 
      - Otherwise known as "Cluster Size" or "Block Size" refers to the size of the chunks that a solid state drive (SSD) or hard disk drive (HDD) is divided into.
        - Data that will need to be saved will spread out across those chunks. 
        - This means that if you store lots of small files, you'll waste less space with small block sizes. If you store a large files, larger block sizes will mean you'll need to read less blocks to assemble the file. 
    - *Perform a Quick Format:* 
      - The difference between a quick format and a full format is that in a full format, Windows will do a little extra work to scan the disk or a USB drive, in our case, for errors or bad sectors. This extra work will make the formatting process a little longer. 
    - *Enable file and Folder Compression:* 
      - The decision to enable or disable compression comes with a trade-off. If you enable compression, your files and folders will take up less space on the disk, but compressed files will need to be expanded when you open them, which means the computer's processor will need to do some extra work. 

- **Command Line Partitioning** 
  - diskpart
    -  A terminal-based tool built for managing disks right from the command line. 
  - Example: Reformatting USB 
    -  diskpart
      - Opens up another terminal window where the prompt should read diskpart. 
    - list disk
      - Shows you what the current disks are on the system. 
    - Select disk 1
      - You know it's disk 1 because the USB has a much smaller size. 
    - clean 
      - Removes all partitions or volume formatting
    - create partition primary
      - Creates a blank partition
    - select partition 1
      - The number of our new partition
    - active
      - marks it active
    - format fs=NTFS label=my-thumb-drive quick
      - Formats the disk with NTFS with the name "my thumb drive" and on the quick setting. 

- **Cluster (allocation unit size)** 
  - The minimum amount of space a file can take up in a volume or drive.
  - Cluster size is the smallest division of storage possible in a drive. Cluster size is important because a file will take up the entire size of the cluster regardless of how much space it actually requires in the cluster. 
    >- For example: if the cluster size is 4kb (the default size for many formats and sizes) and the file you're trying to store is 4.1kb, that file will take up 2 clusters. This means that the drive has effectively lost 3.9 kb of space for use on a single file. 
- **Volume**
  - A single accessible storage area with a single file system; this can be across a single disk or multiple. 
- **Partition** 
  - A logical division of a hard disk that can create unique spaces on a single drive. Generally used for allowing multiple operating systems. 

## Windows: Mounting and Unmounting a Filesystem 

- **Mounting** 
  - Making something accessible to the computer, like a filesystem or a hard disk. 
  - In this case, we want to make our USB drive accessible, so we mount the file system to drive. Windows does this for us automatically. You might have noticed this. If you plug in a USB drive, it'll show up under your list of drives and you can start using it right away. When you're done using the drivers, we'll just have to safely eject or essentially unmount the drive by right-clicking and selecting Eject.

## Linux: Disk Partitioning and Formatting a Filesystem    

In Linux, there are a few different partitioning command line tools we can use. One that supports both mbr and gpt partitioning is the parted tool. 
  - Parted can be used in two modes: 
    - Interactive:
      - Launched into a different program
    - Command Line:
      - You just run commands while still in your shell. 

Commands: 
  - parted-l 
    - Shows what disk are connected to the computer 
      - Shows:
        - /dev/sda 128GB 
          - The "a" means it's first. 
        - Partition Table: gpt 
        - Number Field
          - Number of partitions on the disk
            >- EX:  Say that there are 3 partitions. To choose the second one it is /dev/sda2 
        - Start/End
          - The offset from the beginning of the disk, that is, the “distance” from the start of the disk. The start value indicates where you want the new partition to begin. It can be specified in several ways -- an absolute value for size/space, a percentage of the disk size, etc. 
        - Size 
          - The size of the partition 
        - File system
          - fat32/ext4/linux-swap 

- EX: Formatting the USB into two partitions 
  - sudo parted /dev/sdb
    - The "b" is the second option. 
    - parted goes into interactive mode where it's no long -$, it becomes (parted).
  - From here, you still want to be in the parted tool. (parted)  
    - print
      - Shows disk details
      - Shows unrecognized disc label. 
    - mklabel gpt
      - creates a disc label formatted to gpt. 
    - mkpart 
      - Needs to have the following information, what type of partition we want to make, what file system we want to format, and the start of the disk, and the end of the disk.
        - mkpart primary ext4 1MiB 5 GiB
          - Using primary partition with ext4 (Linux filesystem), starts at 1 mebibyte and the endpoint is five gibibytes. 
        - quit 
          - Gets out of interactive and back to normal
    - sudo mkfs -t ext4 /dev/sdb1
      - formats the partition

Remember from an earlier course, that data sizes have long been referred to in two different ways, using the exact data measurement, and the estimated data measurement. Remember that one kibibyte is actually 1024 bytes, while one kilobyte is 1000 bytes. We haven't really had to care about this distinction before. Some operating systems sometimes measure one kilobyte as 1024 bytes, which is confusing, but when dealing with data storage, we want to make sure we're using the precise measurements, so we don't waste precious storage space. 

## Linux: Mounting and Unmounting a Filesystem  

cd /dev/sdb won't work because it says it is not a directory. Therefore we must create a directory then mount the file system of our USB drive to this directory. 
  - sudo parted -l 
    - Shows the list. What we want is to access /dev/sdb 1 
  - sudo mount /dev/sdb1 /my_usb/ 
    - There was already a directory under the root usb. Now we can go to the USB and start writing to the new file system. 
  - UUID (Universally unique ID) 
    - Necessary for fcstab
  - sudo block ID
    - This will show the UUID for block device IDs aka storage device IDs. 
  - sudo umount /my_usb or sudo umount /dev/sdb1 
    - Both will unmount the same. 
  - /etc/fstab 
    - Will open up unique device ID's, their mount points, what type of file system they are, etc. 

## Swap 

**Virtual Memory** 
  - How our OS provides the physical memory available on our computer, like RAM, to the applications that run on the computer.
    -  It does this by creating a mapping of virtual to physical addresses. 
    - This makes life easier for the program which needs to access memory, since it doesn't have to worry about what portions of memory other programs might be using. 
  - It doesn't have to keep track of where the data it's using is located in RAM. 
  - Gives us the ability to use more memory than we physically have. 
    - To do this, it dedicates an area of the hard drive to use a storage space for blocks of data called pages.
      - When a particular page of data isn't being used by an application, it gets evicted, which means it gets copied out of memory onto the hard drive. This is because accessing data on RAM is fast, much faster than the hard drive where space is at a premium. Because of this, the operating system wants to keep the most commonly access data pages in RAM. It then puts stuff that hasn't been used in awhile on the disk. 
        - Basically utilizes RAM to go for the more used pages because it's accessed faster through RAM than hard drive. 
  - In Windows, pages saved to disk are stored in a special hidden file on the root partition of a volume called page file.sis. 
  - Windows automatically creates page files and it uses the memory manager to copy pages of memory to be read as needed. 
    - The memory manager of an operating system handles the main memory of a computer, especially RAM. In this way, the memory manager must perform a myriad of activities to enable the processing units to access code and data and then execute processes. 
  - Windows provides a way to modify the size, number, and location of paging files through control panel applet called system properties. You can get to the system properties applet by opening up the Control Panel. 

A paging file is an optional tool that uses hard drive space to supplement a system’s RAM capacity. The paging file offloads data from RAM that has not been used recently by the system. Paging files can also be used for system crash dumps or to extend the system commit charge when the computer is in peak usage. However, paging files may not be necessary in systems with a large amount of RAM.

## Linux: Swap    

- **Swap Space** 
  - In Linux, the dedicated area of the hard drive used for virtual memory. 
  - The swap space is located on disk, in the form of a partition or a file. Linux uses it to extend the memory available to processes, storing infrequently used pages there. We usually configure swap space during the operating system installation. 
  - In practice, you would create swap partitions for your main storage devices like hard drives and SSDs. 

- EX: Partitioning the rest of the USB as swap. 
  - sudo parted /dev/sdb
    - goes into (parted) mode
  - mkpart primary linux-swap 5GiB 100%
    - The 100% indicates that we should use the rest of the free space on our drive. 
    - This is not enough because Swap isn't actually a file system. 
  - Quit
  - sudo mkswap /dev/sdb2 
  - sudo swapon /dev/sdb2
    - enables swap 
  - If we want to automatically mount swap space every time the computer boots up, just add a swap entry to the / etc/fstab file. 

## Windows: Files  

Our OS manages actual file data, file metadata, and file systems. 
  - **File Metadata** 
    - Includes everything else like the owner of the file, permissions, size of the file, its location on the hard drive, and so on. 
  - How does NTFS store and represent the files we're working with on our operating system? 
    - NTF uses something called the **Master File table or MFT** to keep everything straight. 
    - Every file on a volume has at least one entry in the MFT, including the MFT itself. Usually, there's a one to one correspondence between files and MFT records. 
      - If a file has a whole lot of attributes, there might be more than one record to represent it. 
        - Attributes are things like the name of a file, its creation timestamp. Whether or not a file is read only, whether or not a file is compressed, the location of the data that the file contains, and many other pieces of information. 
    - One important part of a files entry in the MFT is an identifier called the **file record number**. 
      - This is the index of the files entry in the MFT.
    - **Shortcut** 
      - A shortcut is just another file and another entry in the MFT, but it has a reference to some destination so that when you open it up you can get take to that destination. 
      - NTFS provides two other ways to access files like shortcuts. 
        - **Symbolic links** 
          - Similar to shortcuts but at the file system level. 
          - When you create a symbolic link, you create an entry in the MFT that points to the name of another entry or another file.
            - The main difference is that the symbolic link treats it as a substitute in very meaningful way. 
              - EX: Creating a file with text hello and then creating a shortcut for file (file1)
                - Opening up the shortcut in command prompt, shows up with  a lot of unreadable text. 
                - When opening up with a symbolic link that text will be read as hello. 
          - Creating a Symbolic link with the EX:
            - mklink file_1_shortcut.lnk
              - Opening this will show exactly what the original file has. 
        - **Hard Links** 
          - When you create a hard link in NTFS, an entry is added to the MFT that points to the linked file record number, not the name of the file.
            - This means the file name of the target can change and the hard link will still point to it.
          - mklink /H file_1_hardlink file_1.txt
            - Since a hard link points out the file record number and not the file name, you can change the name of the original file and the link will still work. 

## Linux: Files    

- **Inode** 
  - Metadata and files are organized into an Inode. 
  - Inodes are similar to the Windows NTFS MFT records. 
  - The Inode itself doesn't actually store file data or the file name
    - Numeric GUID of the owner. Size of the file. File type: regular, directory, device etc… Date and Time of Last modification of the file data. Date and Time of Last access of file data.

Shortcuts in Linux are referred to as soft links or sim links. 
  - **Softlink** 
    - They are similar to symbolic links in windows, they point to another file. \
    - To create a softlink 
      - -s
        - EX: ln -s important_file important_file_softlink 
  - **Hardlink** 
    - Similar to Windows, hard links don't point to a file and Linux they link to an Inode which is stored in an Inode table on the file system. 
    - When you're creating a hard link, you're pointing to a physical location on disk or more specifically on the file system.  
      - If you deleted a file of a hard link, all other hard links would still work.
    - To create a hardlink 
      - -h
        - EX: ln important_file important_file_hardlink
    - Hard links are great, if you need to have the same file stored in different places, but you don't want to take up any additional space on the volume. This is because all the hard links point to the same space on the volume.
      - You could use soft links to do the same thing. But what if you moved one file, broke the soft link and forgot about all the other places that you used it. Those would be broken too, it may take some time to clean up.

When using the ls -l (Example file) important_file command, it shows -rw-rw-r--1 
  - The 1 represents the amount of hardlinks this file has. 
    - When the hard link count of a file reaches zero, then the file is completely removed from the computer.  

## Windows: Disk Usage 

Windows provides a command line utility called disk usage as part of its sys internals tool offering that DU utility can print out the usage of a given disk and tell you how many files it has. It can be useful for creating scripts which might need text-based output instead of visual reports, like the pie chart and disk management. 

**Disk Clean up** 
- This housekeeping includes things like deleting temporary files, compressing old and rarely use files, cleaning up logs, and emptying the recycle bin. 

**Defragmentation** 
- The idea behind disk defragmentation is to take all the files stored on a given disk and reorganize them into neighboring locations. Having files ordered like this will make life easier for rotating hard drive disks that use an actuator arm to write to and read from a spinning disk. 
  - This is less of a benefit for solid-state drives since there's no physical read-write head that needs to move around a spinning disk. 
    - For these kinds of drives, the operating system can use a process called *trim* to reclaim unused portions of the solid-state disk. 

## Linux: Disk Usage    

- du -h
  - The du or disk usage command shows us the disk usage of a specific directory. If you don't specify a directory, it'll default to your current one.
  - The dash h flag gives you the data measurements in human readable form. You should use the du Command if you want to know how much disk space is being used by files in a directory. 
- df -h
  - Shows how much free space you have on your machine. 

Linux generally does a good job of avoiding fragmentation more than windows, defragmentation is not necessary. 

## Windows: Filesystem Repair      

When we read or write something to a drive, we actually put it into a buffer or cache first. 
  - **Data Buffer** 
    - A region of RAM that's used to temporarily store data while it's being moved around.
      - When you copy something from your OS to your USB drive, it first gets copied to a data buffer because RAM operates faster than hard drives.
      - If you don't properly unmount a file system and give your buffer enough time to finish moving data, you run the risk of data corruption. 

The NTFS file system has some advanced features built into it that can help minimize the danger of corruption. As well as try to recover when the file system does get damage. 
  - **Journaling** 
    - Logs changes made to a file metadata into a log file called the NTFS Log. 
      - By logging these changes NTFS creates a history of the actions it's taken. This means it can look at the log to see what the current state of the file system should be.
      - If a crash or bug does cause corruption, the file system can initiate recovery process that will use that log to make sure the system is in a consistent state. 
  - **Self-healing** 
    - Just as the name sounds, it makes changes to minor problems and corruptions on the disk automatically in the background. 
      - Fsutil repair query C:
        - Will show you how the self-healing process is going. 

When things get really bad and there's some serious or catastrophic disk corruption like bad disk sectors, disk failures and more. You can turn to the NTFS check disk utility. The recovery features NTFS has built into it mean that you don't usually need to run check disk but is available in emergencies. 
  - chkdsk
    - Gives you a read-only report on the health of the disk but won't make any modifications or repairs. 
      - To make the check disk to fix any problems it finds, use /f
        - specifying a driver too:
          - chkdsk /F D:

## Linux: Filesystem Repair  

- fsck or file system check
  - Make sure the file system is UNmounted. 
    - There's a high chance that it will damage the file system if you run fsck on it. 

On some versions of Linux, fsck actually runs on your computer when you boot it to check for any issues and attempt to auto repair the file system.

## Module 4 Glossary 

- **Command line mode:** When you are able to run commands while still in your current shell

- **Data:** Actual content of a file

- **Data buffer:** A region of RAM that’s used to temporarily store data while it’s being moved around

- **Defragmentation:** A process of taking all the files stored on a given disk and reorganizing them into neighboring locations

- **Disk Management utility:** Native tool for Windows that helps with managing disk space

- **File record number:** The index of the files entry in the MFT

- **File system:** Used to keep track of files and file storage on a disk

- **Hard link:** When created in NTFS, an entry is added to the MFT that points to the linked file record number, not the name of the file. This means the file name of the target can change and the hard link will still point to it

- **Inode:** A file structure for metadata and files

- **Interactive mode:** When the parted tool launches you into a separate program

- **Master boot record (MBR):** a traditional partition table within a storage disk that lets you have volume sizes of 2 terabytes or less and is mostly used in the Windows OS

- **Master file table (MFT):** A way NTFS stores and represents the files you’re working with on your operating system

- **Memory manager:** A Windows OS program that helps manage virtual memory 

- **Metadata:** Tells us everything we need to know about a file, including who created it, when it was last modified, who has access to it, and what type of file it is.

- **Mounting:** Making a file or hard disk accessible to the computer

- **Partition table:** How the disk is partitioned on an OS

- **Shortcut:** An entry in the MFT that has a reference to some destination, so that when you open it up, you get taken to that destination

- **Softlinks:** A shortcut in Linux, that allows us to link to another file using a file name

- **Swap space:** The allocated space where the virtual memory is stored on the hard drive when the amount of physical memory space is used up or full

- **Symbolic links:** Work similarly to shortcuts, but at the file system level. The key difference is that the operating system treats them like substitutes for the file they're linked to in almost every meaningful way

- **System properties:** A control panel applet that allows you to edit the size and number and location of paging files

- **Trim:** A command to delete unused data blocks so the space can be used for the computer’s storage needs

- **UEFI:** A new standard for BIOS

- **UUID:** Universally Unique ID

- **Virtual memory:** A combination of hard drive space and RAM that acts like memory which our processes can use

- **Volume:** A format for a filesystem on a partition