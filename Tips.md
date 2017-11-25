Tips
================

# Heroku
Para la ejecución se utilizará `Heroku`, para arrancar el servidor se ejecutará:

```
$ heroku create
$ heroku buildpacks:set heroku/java
$ git subtree push --prefix reciclaServer heroku master
```

Para cambiar la rama:
```
$ git remote set-url heroku https://git.heroku.com/nombre-rama.git
```

Redeploy Heroku:
```
$ git commit --amend -C HEAD
$ git push heroku `git subtree split --prefix reciclaServer master`:master --force
```