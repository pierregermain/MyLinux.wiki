Requisitos:

 - xdotools
 - xclip

Ejemplos

## Paste y siguiente pestaña en chrome
```
xdotool click 1 \
&& xdotool key --clearmodifiers ctrl+v \
&& xdotool key --clearmodifiers key Escape \
&& xdotool key --clearmodifiers ctrl+Tab \
&& xdotool key --clearmodifiers super+Right
```

## Copiar y pegar dos campos a un campo
```
xdotool click 1 \
&& xdotool key --clearmodifiers ctrl+a \
&& xdotool key --clearmodifiers ctrl+c \
&& xdotool key --reapeat 3 --clearmodifiers Tab \
&& xdotool key --clearmodifiers ctrl+v \
&& xdotool key --clearmodifiers shift+Tab \
&& xdotool key --clearmodifiers ctrl+a \
&& xdotool key --clearmodifiers ctrl+c \
&& xdotool key --clearmodifiers Tab
&& xdotool key --clearmodifiers End
&& xdotool key --clearmodifiers space 
&& xdotool key --clearmodifiers ctrl+v \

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