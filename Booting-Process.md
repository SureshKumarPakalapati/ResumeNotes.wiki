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

[Booting](https://onedrive.live.com/view.aspx?resid=C065668371064210%21372&id=documents&wd=target%28Quick%20Notes.one%7C94F39237-EC72-42A2-AA03-D39A0611880B%2FBooting%20Process%7CAF29D2F4-33DD-47A5-A5D6-EE3DF34AC6E8%2F%29 onenote:https://d.docs.live.net/c065668371064210/Documents/Suresh%20Kumar's%20Notebook/Quick%20Notes.one#Booting%20Process&section-id={94F39237-EC72-42A2-AA03-D39A0611880B}&page-id={AF29D2F4-33DD-47A5-A5D6-EE3DF34AC6E8}&object-id={477E2744-23D6-4D8B-9DEA-741613B7418C}&63)
