![heroku-logo](https://user-images.githubusercontent.com/22213393/33238648-1e6c7d68-d292-11e7-922f-e18acad95c4b.png)


Se ha decidido utilizar Heroku para poseer una versión en la nube siempre disponible.

## 1. Rama heroku-BackEnd.
```
$ heroku create reciclaweb-server --remote reciclaweb-server
$ heroku ps:scale api=1 --remote reciclaweb-server
$ git push reciclaweb-server master
-> $ git subtree push --prefix reciclaServer reciclaweb-server master
-> $ git push reciclaweb-server `git subtree split --prefix reciclaServer master`:master --force
```

## 2. Rama heroku-FrontEnd.

Para utilizar Heroku, puesto que no se puede ejecutar directamente `ionic` se ha decidido utilizar un subproyecto llamado `reciclaClient-heroku` basado en `node express`, para ello se ha configurado el proyecto `reciclaClient` para generar los ficheros en la carpeta www de dicho directorio mediante la siguiente configuración:

```
//package.json (./reciclaClient)
[...]
"config": {
    "ionic_www_dir": "../reciclaClient-heroku/www"
  }
[...]
```

Ejecutando `ionic build`

Por tanto se ha tenido que añadir una regla de excepción en el .gitignore de este nuevo directorio `!www/`

Para crear la nueva rama y desplegar:
```
$ heroku create reciclaweb-client --remote reciclaweb-client
$ heroku ps:scale web=1 --remote reciclaweb-client
$ git push reciclaweb-client master
-> $ git subtree push --prefix reciclaClient-heroku reciclaweb-client master
-> $ git push reciclaweb-client `git subtree split --prefix reciclaClient-heroku heroku`:master --force
```

## 3. Rama heroku-FrontEnd-Admin.
```
$ heroku create reciclaweb-admin --remote reciclaweb-admin
-> $ git subtree push --prefix reciclaAdmin reciclaweb-admin master
-> $ git push reciclaweb-admin `git subtree split --prefix reciclaAdmin heroku`:master --force
```
## 4. Configurar Buildpack.

Heroku a veces no detecta el tipo de proyecto, por tanto, se debe de indicar el tipo de buildpack que se utilizará para ambos proyectos:
```
$ heroku buildpacks:set heroku/java
$ heroku buildpacks:add --index 1 heroku/nodejs --app reciclaweb-client
$ heroku buildpacks:add --index 1 heroku/nodejs --app reciclaweb-admin
```

## 5. Resetear.
```
$ heroku restart --app reciclaweb-server
$ heroku restart --app reciclaweb-client
$ heroku restart --app reciclaweb-admin
```

## 6. Resetear conexiones

Dado el limite de 20 conexiones a la base de datos se deben resetear utilizando:
```
heroku pg:killall
```

## 7. Guardar backup base de datos
```
$ heroku pg:backups:capture --remote reciclaweb-server
$ heroku pg:backups:download --remote reciclaweb-server
$ pg_restore --schema-only -f reciclaweb.sql latest.dump
```