Puesta en Marcha
=====================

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

## Ejemplo de funcionamiento.


To-Do


```
heroku create reciclaweb-server --remote reciclaweb-server
heroku ps:scale api=1 --remote reciclaweb-server
git push reciclaweb-server master
-> git subtree push --prefix reciclaServer reciclaweb-server master
-> git push reciclaweb-server `git subtree split --prefix reciclaServer master`:master --force
```

```
heroku create reciclaweb-client --remote reciclaweb-client
heroku ps:scale web=1 --remote reciclaweb-client
git push reciclaweb-client master
-> git subtree push --prefix reciclaClient reciclaweb-client master
-> git push reciclaweb-client `git subtree split --prefix recicla client master`:master --force
```
