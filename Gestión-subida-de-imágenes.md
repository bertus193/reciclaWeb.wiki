La aplicación requiere la manipulación de imágenes por parte del usuario, desde su subida, por ejemplo para añadir productos reciclados a un perfil.

Por tanto es requerido el almacenamiento de dichos ficheros en un repositorio mediante `FTP`.

Para ello, se utilizarán las siguientes librerías para la captura de fotos y el almacenamiento de éstas.

```
$ npm install --save @ionic-native/camera @ionic-native/file @ionic-native/file-path @ionic-native/transfer
$ ionic cordova plugin add cordova-plugin-camera
$ ionic cordova plugin add cordova-plugin-file
$ ionic cordova plugin add cordova-plugin-file-transfer
$ ionic cordova plugin add cordova-plugin-filepath

```