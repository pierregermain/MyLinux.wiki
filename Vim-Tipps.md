# Tipps

- [Vimnotes](https://github.com/shinokada/vimnotes/wiki)  
- [La chuleta](https://github.com/pierregermain/MyTux/blob/master/dotfiles/vim/.vim/chuleta.md)

# Realizar una chuleta para vim

### vimrc

```
""""""""""""""""""""""""""""""
" Chuleta (activado con <Leader-h>
""""""""""""""""""""""""""""""
" My Vim Shortcuts
let g:chuletaOpen = 0
let s:call_chuleta = '<leader>h'

execute "noremap " . s:call_chuleta " :call <SID>call_chuleta()<CR>"

function! s:call_chuleta()
        wincmd l
        call <SID>ExpandFilenameAndExecute("vsplit", "~/.vimrc.chuleta.md")
endfunction

function! s:ExpandFilenameAndExecute(command, file)
        if !g:chuletaOpen
          execute a:command . " " . expand(a:file, ":p")
          let g:chuletaOpen = 1
        else
          execute bufwinnr(".vimrc.chuleta.md") . "wincmd q"
          let g:chuletaOpen = 0
        endif
endfunction

```

### La chuleta

```

# Which is my Leader
search mapleader (by default /, I use ,)

#Wrap lines visually
:set wrap linebreak nolist

#Spell
:set spelllang=es
:set spelllang=en
:set spell
:set nospell
]s | search next
[s | search next
zg | Add good word
zw | Add wrong word
z= | suggest

#Paste

,pp | paste in new line

"+p | paste clipboard
"+y | yank to clipboard

#Move cursor
H | move cursor height
M | move cursor middle
L | move cursor left

#Scroll
CTRL-D: Page down
CTRL-U: Page up
CTRL-E: Scroll down one line
CTRL-Y: Scroll up one line

zl | Horizontal Right
zh | Horizontal Left

#Mark
m | mark current line and position
z | position current line
' | move to marked line
` | move to marked line and position

#Fold
,f0 unfold all
,f1 fold all level 1
,f9 fold all level 9

#Tabs
,tn | :tabnew
,tc | :tabclose
,to | :tabonly

,t, |:tabnext
,tl | lasttab

,tm | :tabmove

#Select

vit | select text inside html
vat | select text around html

yit | yank text inside html
yat | yank text around html

daw | delete all word
yaw | yank all word

#Search

`*`      | search current selection
`#`      | `*` backward
:noh     | no highlight
,ff      | Display all lines of cursor word

#Sessions
,sl | sessionList
,ss | sessionSave
,sc | sessionClose

#Windows
^Wh Go Left
^Wl Go Right

^Wv Split Vertically
^Wn Split Horizontall

^Wc Close Window
^Wo Close Others

^WR Go Up
^Wr Go Down

#Reload Configuration
,sv

--------
#PLUGINS
--------

#PHP PIV
K | PHP Documentation

#Tabularize

,a= | Tabularizar por el carácter *a*

#EasyMotion
,,w | word forward
,,w | end of word forward
,,b | back

#Surround

ds"     | delete surround "
cs])    | change surround ] to )
cs"<q>  | change surround with <q>txt</q>
ysW(    | surround word with (
vllllS' | visual surround

#Nerdtree

,e    | open Nerd Tree
<C-E> | Toggle Nerd Tree

#Nerdcommenter
,cc       | comment
,c<space> | toggle comment

#Fugitive Git
,gs | git status
,fc | find merge conflicts

#TODO's

#Tagbar

# vim:set sw=2 ts=2 et:

```