### Tareas realizadas en Arch linux 

En este Wiki apunto las tareas que he realizado en mi última instalación de Arch Linux. He intentado hacer una instalación minimalista, instalando pocos paquetes. En algunos casos (cómo por ejemplo para el caso del uso de pandoc_resume) no tuve paciencia y he tenido que instalar bastantes paquetes derivados.

### Básico (Arch Linux 2016.04)
 - Instalar un Entorno gráfico [xfce](https://wiki.archlinux.org/index.php/Xfce)
    - `cp /etc/X11/xinit/xinitrc ~/.xinitrc` para poder usar un entorno gráfico tipo XFCE
 - InstalarNavegado web
   - chromium
 - Instalar Logitech Marble Mouse
   - Meter en `/etc/X11/xorg.conf.d` mi configuración del Logitech Marble Mouse (`10-evdev.conf`). Más info en  [mi wiki](https://github.com/pierregermain/MyTux/wiki/Logitech-Marble-Mouse)
 - Instalar Sonido 
    - pulseaudio
    - pulseaudio-ctl con yaourt
    - alsa-utils
    - pavucontrol
 - Para montar USB's instalar
    -  `udisks2`
    -  `gvfs` (es un daemon, mejor usar un mount Tool solo para montar para ahorrar RAM)
    - ~~instalar `udevil`~~
    -  `thunar-volman`
 - Para montar Particiones. `vi /etc/fstab`
 - Instalar Editor de Textos
    - `gvim`. Obtener mis configs con stow
 - Habilitar Wireless. Ver MAC
  - `wireless_tools` instala *iwconfig*
 - Instalar programa de Particionado
   - `gparted`
 - Instalar utilidades de archivado: `unzip`

### Git, Dotfiles (Arch Linux 2017.01)

 - Instalar programa de Versionado
  - `git`
 - Habilitar Ssh: Instalar
  - `openssh`
 - Para poder usar git de forma eficiente hay que habilitar la [llave privada ssh](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/). 
 - Configurar Ficheros Ocultos (dotfiles): https://github.com/pierregermain/MyTux/tree/master/dotfiles

### Office
  - PDF: simplemente con `Chromium` puedes leer PDF's
  - `libreoffice-still `

### Mi CV en Markdown
  - Realizo mi CV con [pandoc_resume de mszep](https://github.com/mszep/pandoc_resume). Para ello necesitamos `pandoc`
  - Vamos a necesitar paquetes de AUR, entonces:
    - Instalar [yaourt](https://archlinux.fr/yaourt-en)
    - [context-minimals-git](https://aur.archlinux.org/packages/context-minimals-git/) del AUR. Una vez instalado no olvidar hacer:
      - source /opt/context-minimals/setuptex
      - mtxrun --generate

### Video
  - Para grabar tutoriales: `simplescreenrecorder`
  - Para ver videos: `mpv`
  - Para activar micrófono interno: abrir `pavucontrol` y habilitar duplex en configruation.
  - Para presentaciones minimalistas: http://tools.suckless.org/sent/
  - `xfce4-screenshooter` para pantallazos

### Configurar sudo
  - Para ciertos comandos (por ejemplo `wifi-menu`) me cansa tener que meter la contraseña todo el rato. Hacer `visudo` y descomentar/modificar la siguiente parte del fichero:

```
## Same thing without a password
%wheel ALL=(ALL) NOPASSWD: /usr/bin/wifi-menu
```

Esto lo que hace es que todos los usuarios que pertenecen a *wheel* puedan conectarse a internet sin contraseña.

### Musica

 - modificar /etc/fstab para montar automáticamente MUZ
 - crear link simbólico a mi música:

```
cd /
sudo mkdir media
cd media/
sudo ln -s /run/media/pierre pierre
```
 - quodlibet: instalar configuraciones con stow

### Imágenes
 - `pinta`

### Terminal
 - `autojump`
 - ~~`rxvt`~~ `termite`
 - `ranger` con las dependencias `w3m`
 - `htop`

### i3wm
 - `i3-wm`
 - modificar *.xinitrc*
 - `conky`
 - `dmenu-extended` del AUR


### LAMP
  - Ver mis tutoriales en youtube.

### 2018.10

 - Instalar `gimp`
 - Instalar `fish`
 - Instalar `nvim`

TODO's
 - unzip GUI
 - Visualizador de imagenes desde el SO
 - thunar mejorado
 - TODO Firewall Gufw
 - TODO Editar videos http://www.openshotvideo.com/
 - TODO Ficheros importantes encriptados, particion encriptada
 - TODO Gnotes
 - TODO Thunderbird
 - TODO Mutt
 - TODO Links Simbolicos
 - TODO Realizar git pull recursivamente en muchas carpetas
 - TODO Gestión contraseñas
 - TODO Manejador de clipboard https://github.com/cdown/clipmenu/
 - ~~TODO autojump~~ (con fish ya no hace falta)
 - TODO Encriptar USB, HD, etc. 
     https://wiki.archlinux.org/index.php/EncFS
     https://wiki.archlinux.org/index.php/Disk_encryption#Comparison_table



