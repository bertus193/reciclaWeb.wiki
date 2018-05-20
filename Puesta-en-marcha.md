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

## 4. Ejemplo de funcionamiento.

To-Do