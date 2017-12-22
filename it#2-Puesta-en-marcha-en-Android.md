Para la utilización de la librería `@ionic-native/facebook` de Facebook es necesario utilizar `Cordova` puesto que ofrece la posibilidad de emular Android, este paso es requerido para su correcto funcionamiento.

Para ello, como la carpeta generada `www` es generada en la carpeta `reciclaClient-heroku` tal y como se indica [aquí](https://github.com/bertus193/reciclaWeb/wiki/Heroku#2-rama-heroku-frontend), se ha optado por crear un link en la carpeta `reciclaClient` desde `reciclaClient-heroku`:


```
//Para mac:
$ ln -s /complete-path/reciclaWeb/reciclaClient-heroku/www /complete-path/reciclaWeb/reciclaClient/www;
```

## Configuración

Una vez generado el enlace a la carpeta:
1. Se instalará la librerería.
2. Se asignará un APP_ID de facebook a la aplicación.
3. Se añadirá la máquina virtual Android a cordova.

```
$ npm install --save @ionic-native/facebook
$ ionic cordova plugin add cordova-plugin-facebook4 --variable APP_ID="yourappid" --variable APP_NAME="yourappname"
$ ionic cordova platform add android

```

## Ejecución

Para su ejecución se utilizará el siguiente comando desde la carpeta `reciclaClient`:
```
$ ionic build
$ ionic cordova run android
```

Para ejecutar en el móvil habrá que ponerlo en modo depuración USB y ejecutar:

```
$ adb devices
$ ionic cordova run android --target=YourAdbDeviceID
```

## Posibles problemas

A veces se pierde la dirección ANDROID_HOME, generando el siguiente error:

```
java.lang.IllegalStateException: buildToolsVersion is not specified.
```

Para solucionarlo se deberá ejecutar el siguiente comando:

```
$ export ANDROID_HOME="/Users/yourUser/Library/Android/sdk/"
```