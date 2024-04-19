# Dependencies

https://github.com/pierregermain/MyTux/blob/master/dotfiles/i3-dependencies.sh

# Howto install

i3wm en XFCE Linux Mint
Get

https://github.com/pierregermain/MyTux/tree/ce2330dd9ffe084718d06dbcbf341ebde458741f/dotfiles/i3/.i3

i3-dependencies.sh
sudo apt-get intall i3 i3lock suckless-tools i3status dunst
Put i3 in processes and remove process xfwm4. Save Session.


# Postinstall

delete
 - /tmp
 - ~/.cache

must have:

 - clipit
 - lxappearance 
 - brightnessctl: `sudo usermod -a -G video pierre`
 - vim vundle https://github.com/VundleVim/Vundle.vim
 - wasavi for chrome https://chrome.google.com/webstore/detail/wasavi/dgogifpkoilgiofhhhodbodcfgomelhe


nice to have:
 - autojump 