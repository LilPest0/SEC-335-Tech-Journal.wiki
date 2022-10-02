# Single-user mode Debian hack
* Restart Kali Linux box, press spacebar upon reboot
* Select `Kali/GNU Linux`, press E
* Find the `Linux /boot/vmlinuz...quiet splash` line
  - add `single init=/bin/bash` at the end of this line
  - "single" = single user mode
  - "init=/bin/bash" = instructs system to boot using /bin/bash
![image](https://user-images.githubusercontent.com/90120192/193461687-cc542205-cce3-49c8-8413-d6b57ad54d37.png)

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
![image](https://user-images.githubusercontent.com/90120192/193461773-c5d387b4-aee2-4fb0-a5fa-2c9ceafee3f8.png)
