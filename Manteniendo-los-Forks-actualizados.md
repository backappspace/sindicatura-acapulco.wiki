# Importante

La rama "master" de su fork debe mantenerse SIEMPRE limpia, es decir, su rama master debe mantenerse actualizada solo con los cambios que tenga la rama "master" del repositorio original (upstream/master). La rama master del fork del proyecto nunca debe tener los commits de sus proyectos (jamas hacer "merge" de "mi-rama" a "master").

# Trabajando en su fork

Después de hacer fork de algún proyecto deben recordar que sus features o issues deben ser creadas en una nueva rama creada desde master.

Una vez creados los cambios:
1.- Se hace commit
2.- Se empuja la rama a su fork (origin/***)
3.- Se solicita el merge request (MR)
4.- En caso que la rama empujada esté desfasada, es necesario "traer" los cambios de upstream/master a origin/master y de ahí jalarlos a la rama actual de trabajo (rebase).

Ej.

```bash
# Suponiendo que estamos trabajando en el fork y
# tenemos que crear un nuevo feature o resolver un issue
# ~ Proyecto (master)

git checkout -b feature_usuarios # se crea una nueva rama a partir de master
# Switched to a new branch 'feature_usuarios'

touch Example.MD
git add * 
git commit -m "TEST"
git push origin feature_usuarios

# Se solicita MR en Github

# Suponiendo que master tiene 10 commits nuevos (es decir ahora nuestra rama "feature_usuarios"
# está 10 commits atras! Necesitamos actualizar nuestra rama o de lo contrario no permitirá 
# aceptar el MR.
# ~ Proyecto (feature_usuarios)

git checkout master
git pull upstream master
git push origin master
git checkout feature_usuarios
git rebase master # Con esto se traen los cambios de "origin/master" a "feature_usuarios"
git push origin feature_usuarios -f # Forzamos la actualizacion de los datos para sobreescribir la historia

# ¡Es todo!
```


# Manteniendo origin/master actualizada (fork)

```bash
git checkout master
git pull upstream master
git push origin master
```
