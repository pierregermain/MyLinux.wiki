# Virtualbox Alt - Tab

If you are in your VM, and want to Alt-Tab in your Host OS you must:
 - Press and release Host Key (Right Ctr)
 - Press Alt-Tab

# Linux Mint 18.1, Notas sobre instalación dual boot con windows

## Hardware Usado

```
HP Zbook bla bla bla
```


## Creación del USB

Preferentemente desde Linux Mint con `Usb Image Writer`. SIno busca en la wiki de Linux Mint uso de `dd`

## Particionado

Hacer shrink desde windows. Crear dos particiones pero no formatearlas

## Instalación

### Boot
Arrancar el sistema, presionar a saco (Esc o F12)
Usar UEFI

### Instalación

Instalar, una partición para root, otra para home
No hace falta swap en nuevas computadoras

## Windows ya no esta, no sale en grub !!!

NTA, haz esto:

```
sudo os-prober 
```
Te va mostar un mensaje tipo *Windows Chain loader*

Ahora haz esto

```
sudo update-grub
```

y ya debe mostrarse Windows en Grub :)

## Display

#### Estado
```
inxi -Fx
sudo systemctl status systemd-backlight@backlight:acpi_video0.service


```

#### Cambio de Brightness

Esto me funciona:

Desde la terminal

```
xrandr --output eDP-1 --brightness 0.1
xrandr --output eDP-1 --brightness 0.7
xrandr --output eDP-1 --brightness 1
```

~~Cuando funcionó arranque con GRUB usando `acpi_backlight=video`~~

## Video

EL Video brighness no funciona, pero al actualizar a la última de Linux Mint ya funciona. Eso se hace mediante upgrade, no update.