# Tipps

[Vimnotes](https://github.com/shinokada/vimnotes/wiki)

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

[La chuleta](https://github.com/pierregermain/MyTux/blob/master/dotfiles/vim/.vim/chuleta.md)