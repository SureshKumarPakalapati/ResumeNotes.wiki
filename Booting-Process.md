POST/BIOS: Performs all hardware checks whether everything is working fine or not. Now it will proceed with BIOS BASIC I/O SYSTEM which will store the information about boot loader.

MBR: MASTER BOOT LOADER which will store the information about secondary boot loader. MBR is divided in to three phases Boot Loader: which store the info about secondary boot loader ,
Partition table ,Magic number.

GRUB: It is used to select the kernal and filesystems. The default configuration file for grub is /etc/grub.conf which contains kernal info and initram info.
GRUB is used to select an os if multiple operating systems are running.

Kernal: Kernal is used for selecting the runlevel and It loads all the modules to run the OS. It will check the /etc/fstab file and runs fsck program to check the filesystem state. If everything is fine then it will initiate run levels.

Init : Looks at /etc/inittab file to decide the run level

0-halt
1-Single user mode
2-Single user mode with Networking
3-Multi user mode
4-unused
5-Multiuser mode  with GUI
6-Reboot.


