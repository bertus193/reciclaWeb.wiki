Para la puesta en marcha se necesitará:

##  1. Configuración

Se deben modificar los siguientes valores:
```
//file: /reciclaServer/src/main/resources/application.properties
spring.datasource.url = jdbc:postgresql://host:5432/database
spring.datasource.username
spring.datasource.password
```

En el cliente se deberá modificar el archivo de configuración:
```
/reciclaClient/src/app/app-config.ts
```

Además de asignar un API Key correcto:
```
ionic cordova plugin add cordova-plugin-googlemaps --variable API_KEY_FOR_ANDROID="YOUR_ANDROID_API_KEY_IS_HERE" --variable API_KEY_FOR_IOS="YOUR_IOS_API_KEY_IS_HERE"
```

Fichero de inicialización de la base de datos (PostgreSQL): 
https://github.com/bertus193/reciclaWeb/blob/master/reciclaweb.sql

##  2. Arrancar el servidor.

Para arrancar el servidor es necesario ejecutar `AmbuPlannerController`
```
$ cd reciclaServer/
$ mvn install
$ mvn spring-boot:run
```

## 3. Iniciar cliente.

```
$ cd reciclaClient/
$ ionic serve --lab
```