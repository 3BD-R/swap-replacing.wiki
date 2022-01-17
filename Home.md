- first great new partition for swap using CLI or gparted or whatever way you want and on hard drive you want.
- use `blkid` to know the UUID of swap partition.
- add UUID to > `/etc/fstab`.
 
**modify the kernel parameters :**   
-  ~   ~   ~ > `/etc/default/grub`  in `resume=UUID=`
-  ~   ~   ~ > `/boot/grub/grub.cfg`  ... ⚠️ be aware here ... you have to add UUID around 5 times on this file be focused 