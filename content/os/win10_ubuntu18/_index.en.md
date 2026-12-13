---
title: Dual boot Windows 10 and Ubuntu 18.04
weight: 1
pre: "<b></b>"
---

Using a Dell G7 as an example.
Reference: [https://www.cnblogs.com/iamnewsea/p/7701464.html](https://www.cnblogs.com/iamnewsea/p/7701464.html)

#### 1. In Windows 10, create partitions: 5 GB (FAT32) for the Ubuntu installer and 100 GB for Ubuntu
{{% notice note %}}
If you run into problems, try converting the disk to MBR with DiskGenius.
{{% /notice %}}
#### 2. In Windows 10, extract ubuntu.iso to the 5 GB partition
#### 3. Install EasyUEFI, add a boot entry and set the 5 GB partition as the boot target

1. EasyUEFI Free edition can be downloaded from http://www.easyuefi.com/. Run the installer after downloading.
2. Click through "Next, OK, Finish" in the installer.
After installation, run it (or double-click the desktop icon) and click "Manage EFI Boot Option" in the main window.
![b1win.png](b1win.png)
3. In the middle column of the window, click the second green plus icon, "Create a new boot option".
![b2add.png](b2add.png)
4. In the panel, choose Linux as the type, enter "Ubuntu" as the description, and select the FAT32 partition in the partition chart (a dot appears above it).
![b3option.png](b3option.png)
5. Click "Browse" at the bottom right, expand the tree, select "\EFI\BOOT\grubx64.efi" and click "OK".
![b4grub.png](b4grub.png)
6. Click "OK" to return. In the boot list on the left, select "Ubuntu", click the first green up arrow to move it to the top, then go back to the main window.
![b5up.png](b5up.png)
7. Close all windows and restart. You can press Win+R and run `shutdown.exe -f -r -t 0`.
{{% notice note %}}
If you run into problems: disable Fast Startup in Windows 10, disable Secure Boot in the BIOS, and change SATA mode to AHCI?
{{% /notice %}}

#### 4. Boot with F12 and install Ubuntu: create an 800 MB partition for /boot and 100 GB for /, and install the boot loader to the /boot partition (/sda5?)
