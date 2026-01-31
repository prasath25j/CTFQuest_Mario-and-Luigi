GRUB init=/bin/bash Boot Bypass – CTF Write-up

Challenge Overview

The target Linux system allows kernel boot parameter editing from the GRUB menu.
By abusing this feature, it is possible to bypass the normal init process and directly obtain a root shell.

This write-up shows how root access was gained and how the flag was retrieved.


Objective

Gain root access without valid credentials and read the flag.


Technique Used

GRUB kernel parameter injection using:

init=/bin/bash


Exploitation Steps

1. Reboot the target machine.

2. At the GRUB menu, highlight the default boot entry
   (example: Debian GNU/Linux).

3. Press e to edit the entry.

4. Find the line starting with:  linux

5. Append the following at the end of the line:  init=/bin/bash

6. (Recommended) Change the filesystem mount option from:  'ro' to  'rw'

7. Boot using: Ctrl + X
 

Result

The system boots directly into a root shell:

root@(none):/

in here you can access the files 
move into root directory using : cd root

there you can find the flag file
