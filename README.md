# grab

You're in the GRUB rescue shell (grub>). This happens when GRUB can't find your boot configuration file.
To fix it, here's what to do:
Step 1 — Find your boot partition
Type this at the grub> prompt:
ls
It will list drives like (hd0), (hd0,1), (hd0,2), etc.
Step 2 — Find which partition has your OS
Try each partition:
ls (hd0,1)/
Look for folders like boot/, etc/, home/ — that's your Linux root.
Step 3 — Set the root and boot manually
Once you find the right partition (e.g. hd0,1):
set root=(hd0,1)
linux /boot/vmlinuz root=/dev/sda1 ro
initrd /boot/initrd.img
boot

Replace vmlinuz and initrd.img with the actual filenames you see in /boot/ — use ls (hd0,1)/boot/ to check.


After booting — Fix GRUB permanently
Once you're inside your OS, run:
bashsudo update-grub
sudo grub-install /dev/sda

What caused this? Usually a failed OS update, deleted partition, or changed drive order.
Can you tell me what OS you're using (Ubuntu, Arch, etc.) and what ls shows? I can give you the exact commands.
