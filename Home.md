# Backup Ely's Dell
```
#Home
sudo rsync -aAXv --dry-run --delete /home/ /media/ely/home_backup
#USB Ely (OJO, comando en modo restore)
sudo rsync -aAXv --dry-run --delete /media/pierre/ely_backup/ /media/pierre/ely
#Linux
sudo rsync -aAXvS --dry-run --delete --exclude=/dev/* --exclude=/proc/* --exclude=/sys/* --exclude=/tmp/* --exclude=/home/* --exclude=/run/* --exclude=/mnt/* --exclude=/media/* --exclude=/cdrom/* --exclude=/swapfile --exclude=/lost+found / /media/ely/linux_backup
```

# Linux Mint - My fstab

```
pierre@pierremint ~ $ cat /etc/fstab 
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# ROOT / was on /dev/sda1 during installation
UUID=69f76b98-7a93-4c86-8d47-08a5bdbd4f67 /               ext4    noatime,errors=remount-ro 0       1
#UUID=d42b6d3d-fd43-424a-96dd-df45135053ab /               ext4    noatime,errors=remount-ro 0       1
# SWAP was on /dev/sda5 during installation
#UUID=cc4d1979-d76e-46b9-967f-86f34c2fa32d none            swap    sw              0       0
#HOME with DATA
UUID=aec41bbb-337e-4787-bb3d-d9ff3da9967c /home            ext4    defaults              0       2
#UUID=3bdc9155-d496-4108-bf7b-47041b8aaf17 /home            ext4    defaults              0       2
# VAR (must be on the same disk as root)
#UUID=xxxx /var            ext4    defaults              2       2
# DATA Unused
#UUID=af638de6-853f-4634-aaea-edbabbfe0630 /media/pierre/DATA            ext4    defaults              0       2
#UUID=644e4c9a-c5a6-46ec-8967-bcc07840b0d0 /media/pierre/DATA            ext4    defaults              0       2
# MUZ
UUID=d515f9b0-834d-4399-a192-47b91cff0fbf /media/pierre/MUZ            ext4    defaults              0       2

```

# Linux Mint - Edit GRUB

```
cat /boot/grub/grub.cfg        # To see Grub Config
cat /etc/grub.d/40_custom      # To see Custom Grub Entry
vim /etc/default/grub          # To modify grub menu default option
sudo update-grub               # To Update Grub
tail -n 50 /boot/grub/grub.cfg # See if Grub was updated

# To Test
$ sudo grub-emu # To exit press c on the father's window
```

### Grub Custom Menu Entry

```
#!/bin/sh
exec tail -n +3 $0
# This file provides an easy way to add custom menu entries.  Simply type the
# menu entries you want to add after this comment.  Be careful not to change
# the 'exec tail' line above.

menuentry 'linux mint ssd' --id linux-mint-ssd {
	insmod part_gpt
	insmod ext2
	set root='hd0,gpt5'
	search --no-floppy --fs-uuid --set=root 264f71ca-8e9b-4da6-a8a3-248f4b8907ea
	linux /boot/vmlinuz-4.8.0-53-generic root=UUID=264f71ca-8e9b-4da6-a8a3-248f4b8907ea ro quiet splash $vt_handoff
	initrd /boot/initrd.img-4.8.0-53-generic
}

```

### Grub Custom Menu Config

```
GRUB_DEFAULT=6
```

---

# Mount by sshfs

```
sshfs vagrant@192.168.56.106:\
/home/vagrant/public_html/xxxx \
/home/pierre/webapps/xxxx-sshfs
```

Howto config:
 1. `ssh vagrant@192.168.56.106`
 1. Put your `.ssh/id_rsa.pub` in `/home/vagrant/.ssh/authorized_keys`

---

# Recent Files

recent:///

### Teclado

 - Configurar Teclado con Xmodmap


# Gimp Plugins

https://github.com/auris/gimp-save-for-web  
https://github.com/alessandrofrancesconi/gimp-plugin-bimp


# docx

```
sudo apt-get install unoconv odt2txt     # installs both tools
doc2odt test.doc                         # creates test.odt
odt2txt test.odt                         # displays the contents in the terminal
```
# i3wm en XFCE Linux Mint

Get

https://github.com/pierregermain/MyTux/tree/ce2330dd9ffe084718d06dbcbf341ebde458741f/dotfiles/i3/.i3

```
i3-dependencies.sh
sudo apt-get intall i3 i3lock suckless-tools i3status dunst
```
Put `i3` in processes and remove process `xfwm4`. Save Session.
