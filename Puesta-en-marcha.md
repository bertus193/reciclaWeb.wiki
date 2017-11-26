Puesta en Marcha
=====================

1. [Arrancar el servidor](#1-arrancar-el-servidor)
2. [Iniciar cliente.](#2-iniciar-cliente)
3. [Ejemplo de funcionamiento](#3-ejemplo-de-funcionamiento)
4. [Heroku](#4-heroku)

Para la puesta en marcha se necesitará:

##  1. Arrancar el servidor.

Para arrancar el servidor es necesario ejecutar `AmbuPlannerController`
```
$ cd reciclaServer/
$ mvn install
$ mvn spring-boot:run
```

## 2. Iniciar cliente.

```
$ cd reciclaClient/
$ ionic serve
```

## 3. Ejemplo de funcionamiento.

To-Do

## 4. Heroku.

- Rama heroku-BackEnd:
```
$ heroku create reciclaweb-server --remote reciclaweb-server
$ heroku ps:scale api=1 --remote reciclaweb-server
$ git push reciclaweb-server master
-> $ git subtree push --prefix reciclaServer reciclaweb-server master
-> $ git push reciclaweb-server `git subtree split --prefix reciclaServer master`:master --force
```

- Rama heroku-FrontEnd:

Para utilizar Heroku, puesto que no se puede ejecutar directamente `ionic` se ha decidido utilizar un subproyecto llamado `reciclaClient-heroku` basado en `node express`, para ello se ha configurado el proyecto `reciclaClient` para generar los ficheros en la carpeta www de dicho directorio mediante la siguiente configuración:

```
//package.json (./reciclaClient)
[...]
"config": {
    "ionic_www_dir": "../reciclaClient-heroku/www"
  }
[...]
```

Por tanto se ha tenido que añadir una regla de excepción en el .gitignore de este nuevo directorio `!www/`

Para crear la nueva rama y desplegar:
```
$ heroku create reciclaweb-client --remote reciclaweb-client
$ heroku ps:scale web=1 --remote reciclaweb-client
$ git push reciclaweb-client master
-> $ git subtree push --prefix reciclaClient-heroku reciclaweb-client master
-> $ git push reciclaweb-client `git subtree split --prefix reciclaClient-heroku master`:master --force
```

Además será necesario configurar los buildpack:
```
$ heroku buildpacks:set heroku/java
$ heroku buildpacks:add --index 1 heroku/nodejs --app reciclaweb-client
```