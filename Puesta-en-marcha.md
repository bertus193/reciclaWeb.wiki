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
//File: /reciclaWeb/reciclaClient/package.json
"cordova-plugin-googlemaps": {
        "API_KEY_FOR_ANDROID": "API_KEY",
        "API_KEY_FOR_IOS": "API_KEY",
```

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