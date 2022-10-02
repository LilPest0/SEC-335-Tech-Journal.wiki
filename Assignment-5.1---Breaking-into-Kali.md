# Single-user mode Debian hack
* Restart Kali Linux box, press spacebar upon reboot
* Select `Kali/GNU Linux`, press E
* Find the `Linux /boot/vmlinuz...quiet splash` line
  - add `single init=/bin/bash` at the end of this line
  - "single" = single user mode
  - "init=/bin/bash" = instructs system to boot using /bin/bash
* CTRL+X
* At root prompt, execute:
```
mount -rw -o remount /
passwd
df -h
sync
umount /
```
_(Mounts as read and write, changes password)_