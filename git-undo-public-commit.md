Hacemos

```
     git log
```

que nos muestra los siguientes commits

```
commit a49000 (commit privado)
commit 691000 (commit privado)
commit 33b000 (commit publico malo)
commit ce1000 (commit de merge bueno)
commit d33000 (commit bueno)
```

Hacemos un nuevo branch por si las moscas

```
   git checkout -b failcommit
   git branch
   git log
```

Miramos los últimos commit

```
   git show 
   git show HEAD~
   git show HEAD~1
   git show HEAD~2
   git show HEAD~1
   git log
```

Vamos reseteando lentamente

```
   git reset --hard 691000
   git log
   git reset --hard 33b000
   git log
   git revert -m ce1000 (se hace con -m al ser un merge)
   git revert HEAD~0
   git log
```

Bajamos el commit bueno

```
   git checkout ce1000
   git branch
   git checkout failcommit 
   git checkout master 
   git status
   git reset --hard 33b000
   git log
   git revert HEAD~0
   git log
   git branch
   git pull origin master 
   git push origin master 
```
