# Advanced tiling in xfce

HAY QUE USAR [[QUICKTILE](https://ssokolow.com/quicktile/commands.html)]. Luego los comandos son tipo `quicktile move-to-right` o desde config `jumpapp quicktile left` y `jumpapp quicktile right`. Para ver los comando usar `quicktile --show-actions`. Tambien se puede definir los comandos en un config file (no lo he probado aun).

## Mission Control 

https://docs.xfce.org/apps/xfdashboard/start

## Otros



[MR Window Fences](
https://gitlab.xfce.org/xfce/xfwm4/-/merge_requests/59  )

[All Tiling Issues](https://gitlab.xfce.org/xfce/xfwm4/-/issues/?search=tiling&sort=created_date&state=opened&first_page_size=20)

Intentar hacerlo con xdotool: Tendre que ver en que monitor estoy, ver que tantos pixeles hay, y luego ejecutar
https://eckyputrady.medium.com/using-xdotool-as-a-tiling-window-solution-fea360a16c85


[Issue Fill vertical y horizontal not working](https://gitlab.xfce.org/xfce/xfwm4/-/issues/743)

[Quicktile](https://ssokolow.com/quicktile/)

## Alternative

https://github.com/blrsn/zentile


# keyboard shortcuts
```
f1 - 
f2 - 
f3 - make smaller
f4 - fill or max
Shift F3 - jumpapp quicktile trigger-rezize
Shift F4 - jumpapp quicktile trigger-move

f5 - tile left 
f6 - tile left
Shift F5 - jumpapp quicktile left
Shift F6 - jumpapp quicktile right
f7 - move to left monitor 
f8 - move to right monitor
Shift F7 - jumpapp quicktile move-to-top && jumpapp quicktile horizontal-maximize
Shift F8 - jumpapp quicktile move-to-center && jumpapp quicktile horizontal-maximize
Shift F9 - jumpapp quicktile move-to-bottom && jumpapp quicktile horizontal-maximize

f9 - 
f10 - 
f11 - 
f12 - mission control /usr/local/bin/xfdashboard

INS, HOME, DEL , END tile 1/4
PgU, PgD tile 1/2 
```

# keyboard old
```
1
jumpapp chrome

2
jumpapp slack

3
jumpapp xreader

4
jumpapp /usr/bin/xfce4-terminal

5
jumpapp thunar

6
wmctrl -xa phpstorm

7
jumpapp spotify

8
wmctrl -xa gimp

9
jumpapp zoom

0
jumpass spotify

-
/usr/bin/move-to-next-monitor

Return
/usr/bin/xfce4-terminal

J
xdotool getactivewindow windowmove 1 1;xdotool getactivewindow windowsize 1195 1025

K
xdotool getactivewindow windowmove 1200 1;xdotool getactivewindow windowsize 800 1025

D
xfce4-appfinder

Shift+Super+Delete
xflock4

```




