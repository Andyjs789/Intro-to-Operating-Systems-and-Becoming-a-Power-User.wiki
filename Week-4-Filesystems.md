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