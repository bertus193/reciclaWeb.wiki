Puesta en Marcha
=====================

1. [Configuración](#1-configuración)
2. [Arrancar el servidor](#2-arrancar-el-servidor)
3. [Iniciar cliente.](#3-iniciar-cliente)
4. [Ejemplo de funcionamiento](#4-ejemplo-de-funcionamiento)

Para la puesta en marcha se necesitará:

##  1. Configuración

### Base de datos:

Se deben modificar los siguientes valores:
```
//file: /reciclaServer/src/main/resources/application.properties
spring.datasource.url = jdbc:postgresql://host:5432/database
spring.datasource.username
spring.datasource.password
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
$ ionic serve
```

## 4. Ejemplo de funcionamiento.

To-Do