# Tipps:

## Mount by sshfs

```
sshfs vagrant@192.168.56.106:\
/home/vagrant/public_html/xxxx \
/home/pierre/webapps/xxxx-sshfs
```

Howto config:
 1. `ssh vagrant@192.168.56.106`
 1. Put your `.ssh/id_rsa.pub` in `/home/vagrant/.ssh/authorized_keys`


### Recent Files

recent:///



### SSD
   - Bajarle el SWAP si usas SSD

            http://community.linuxmint.com/tutorial/view/328

   - Mas Trucos SSD

            http://community.linuxmint.com/tutorial/view/293
            http://community.linuxmint.com/tutorial/view/1366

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
