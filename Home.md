# Tipps:

## Linux Mint - Edit GRUB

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

## Mount by sshfs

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

# FreeCiv

### Linux Mint

```
sudo apt-get install freeciv-client-gtk freeciv-sound freeciv-server
```

# Gimp Plugins

https://github.com/auris/gimp-save-for-web  
https://github.com/alessandrofrancesconi/gimp-plugin-bimp

# Autohotkeys en Linux: xdotools y xclip

Ejemplos

Paste y siguiente pestaña en chrome
```
xdotool click 1 \
&& xdotool key --clearmodifiers ctrl+v \
&& xdotool key --clearmodifiers key Escape \
&& xdotool key --clearmodifiers ctrl+Tab \
&& xdotool key --clearmodifiers super+Right
```

Scrolldown y click
```
xdotool key --clearmodifiers super+Left \
&& xdotool key End \
&& xdotool click 1 \
&& xdotool key --clearmodifiers super+Right \
&& xdotool key Up
```

# docx

```
sudo apt-get install unoconv odt2txt     # installs both tools
doc2odt test.doc                         # creates test.odt
odt2txt test.odt                         # displays the contents in the terminal
```
# i3wm en Mint

Get

https://github.com/pierregermain/MyTux/tree/ce2330dd9ffe084718d06dbcbf341ebde458741f/dotfiles/i3/.i3

```
i3-dependencies.sh
sudo apt-get intall i3 i3lock suckless-tools i3status dunst
```
Put `i3` in processes and remove process `xfwm4`. Save Session.
