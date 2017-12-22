La aplicación requiere de inicio de sesión por tanto, ha de ser guardada tanto en el servidor como en el cliente. Para poder almacenar dicha versión se ha optado por la librería `@ionic/storage` la cuál proporciona setters y getters para almacenar la información que se precise.

Dicha librería requiere una muy pequeña base de datos en el cliente para almacenar las variables en caso de cerrar la aplicación que se instalará mediante:

```
$ ionic cordova plugin add cordova-sqlite-storage
```

Todo lo referente a las llamadas a esta librería se realiza en un `provider` llamado `SessionProvider`.

La llamada al get del token se realizará desde el constructor al arrancar la aplicación para saber si existe ya algún valor en la base de datos. Tras esto, se comprobará con la base de datos del servidor y si coincide, se iniciará sesión automáticamente.

To-do servidor