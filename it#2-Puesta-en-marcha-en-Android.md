Iteración #2 - Puesta en marcha en Android
================

Para la utilización de la librería `@ionic-native/facebook` de Facebook es necesario utilizar `Cordova` puesto que ofrece la posibilidad de emular Android, este paso es requerido para su correcto funcionamiento.

Para ello, como la carpeta generada `www` es generada en la carpeta `heroku-client` tal y como se indica [aquí](https://github.com/bertus193/reciclaWeb/wiki/Heroku#2-rama-heroku-frontend), se ha optado por crear un link en la carpeta `reciclaClient` desde `reciclaClient-heroku`:

```
//Para mac:
$ ln -s /complete-path/reciclaWeb/reciclaClient-heroku/www /complete-path/reciclaWeb/reciclaClient/www;
```