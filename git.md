# Recover Git Modes

```
git diff -p | \
grep -E '^(diff|old mode|new mode)' | \
sed -e 's/^old/NEW/;s/^new/old/;s/^NEW/new/' | \
git apply
```

# Creación de Branch

    git checkout master
    git pull origin master
    git checkout -b tu-branch

# Borrado de Branch

    git push origin --delete tu-branch

# Squash
Sirve para borrar commits pasados de un branch

```
git checkout MI-BRANCH
git rebase -i origin/master
```

 - Va a salir un editor con todos los commits. Mira los comentarios del mismo editor que te sale (al final del mismo) para entender lo que hay que hacer. 
 - Básicamente lo que vas a hacer es quedarte con un "pick" y los demás ponerle un "s". Guardas el fichero.
 - Te va a salir otra pantalla, borra todas esas lineas que ya no necesitas. Quedate con un mensaje para el nuevo commit.


Para proseguir con el squash por si te sales del editor, puedes usar:

``` 
git rebase --continue
```

# Búsqueda de commits

```
git log --diff-filter=M --summary | grep cadena-a-ser-buscada
```

Donde --diff-filter=M puede ser:

 - Added (A), 
 - Copied (C), 
 - Deleted (D), 
 - Modified (M), 
 - Renamed (R), 
 - have their type (i.e. regular file, symlink, submodule, …​) changed (T), 
 - are Unmerged (U), 
 - are Unknown (X),
 -  or have had their pairing Broken (B)

```
$ git log --all --grep='cadena-a-ser-buscada'
```

# Merge

Sin Rebase:
```
git fetch
git checkout master
git pull origin master
git checkout your-branch
git merge master
```

Con Rebase:
```
git checkout master-branch
git pull --rebase
git checkout your-branch
git merge master-branch --no-ff
```

# Git Links
http://ohshitgit.com
