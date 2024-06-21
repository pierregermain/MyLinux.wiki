Requisitos:

 - xdotools
 - xclip
 - wmctrl

Ejemplos

## Copiar desde una pestaña a otra (Vert a Horizontal)
```
#Copy "Nr"
xdotool key --clearmodifiers ctrl+c \
&& xdotool key --clearmodifiers ctrl+Tab \
xdotool key --clearmodifiers ctrl+a \
xdotool key --clearmodifiers ctrl+a \
xdotool key Return

```


## Paste y siguiente pestaña en chrome
```
while true; do sleep 2;
xdotool click 1 \
&& xdotool key --clearmodifiers ctrl+v \
&& xdotool key --clearmodifiers key Escape \
&& xdotool key --clearmodifiers ctrl+Tab \
&& xdotool key --clearmodifiers super+Right
done;
```

## Copiar y pegar dos campos a un campo
```
wmctrl -a " Google Chrome" && sleep 0.5s \
&& xdotool key Ctrl+a \
&& xdotool key Ctrl+c \
&& xdotool key --repeat 3 Tab \
&& xdotool key Ctrl+v \
&& xdotool key Shift+Tab \
&& xdotool key Ctrl+a \
&& xdotool key Ctrl+c \
&& xdotool key Tab \
&& xdotool key End \
&& xdotool key space \
&& xdotool key Ctrl+v ;

```

## Copiar dos líneas y pegarlas en otro campo



## Click y siguiente pestaña
```
while true; do sleep 1; xdotool key click 1; sleep 1; xdotool key --clearmodifiers ctrl+Tab; done
```

## Mouse Move Relative
```
while true; do sleep 1; xdotool mousemove_relative 50 50 ;sleep 1; xdotool mousemove_relative -- -50 -50; done 
```

## Scrolldown y click
```
xdotool key --clearmodifiers super+Left \
&& xdotool key End \
&& xdotool click 1 \
&& xdotool key --clearmodifiers super+Right \
&& xdotool key Up
```


## Vagrant Up, Mount,vagrant ssh
Opens a new terminal with vagrant ssh, and an other one to the mounted vagrant
```
#/bin/bash
set -x
HOUSE='/home/pierre'
PATH_VAGRANT="$HOUSE/webapps/project-name-vagrant/"
PWD_MOUNT='password'
PATH_MOUNT="$HOUSE/webapps/project-name-sshfs"
cd $PATH_VAGRANT
vagrant halt
sleep 2
vagrant up
xdotool exec xfce4-terminal && sleep 1 && xdotool type "sh $PATH_VAGRANT/mount_sbbimmo.sh;" && xdotool key Return && xdotool sleep 2 && xdotool type $PWD_MOUNT && xdotool key Return
xdotool exec xfce4-terminal && xdotool sleep 2 && xdotool type "cd $PATH_MOUNT;git status" && xdotool key Return
xdotool exec xfce4-terminal && sleep 1 && xdotool type "cd $PATH_VAGRANT;vagrant ssh" && xdotool key Return
```

# Move mouse to next display

```
#!/bin/bash
#
# Move the current mouse cursor to the next monitor.
#
# Only works on a horizontal monitor setup.
# Also works only on one X screen (which is the most common case).
#

#get mouse position
mdata=`xdotool getmouselocation`
echo $mdata

#display width
w=`xdotool getdisplaygeometry | cut -d" " -f1`
echo $w

#extract x/y coordinates
x=`echo "$mdata"|cut -f1 -d' '|cut -d: -f2`
y=`echo "$mdata"|cut -f2 -d' '|cut -d: -f2`

echo $x
echo $y

if [[ $x -gt $w ]]
then
  x_new=`expr $x - $w`
else
  x_new=`expr $x + $w`
fi


# Move the cursor
xdotool mousemove $x_new $y
```

# Script to make window smaller

```
pierre@7550 ~/Scripts/windows-manager$ cat windowsizesmall.sh                                                                                                                                                     
#!/bin/bash
# Script to make window  15% smaller (15% = 85/100)

win_id=$(xdotool getactivewindow) # Get active window id

# Use xwininfo, grep, and awk to extract window width and height
win_info=$(xwininfo -id $win_id)
win_width=$(echo "${win_info}" | grep 'Width:' | awk '{print $2}')
win_height=$(echo "${win_info}" | grep 'Height:' | awk '{print $2}')

new_width=$((win_width * 85 / 100))
new_height=$((win_height * 85 / 100))

xdotool windowsize $win_id $new_width $new_height

```