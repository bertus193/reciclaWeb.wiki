Iteración #1 - Diagrama de clases
================

Se hará una primera versión de la interfaz de la aplicación con el fin de conocer la opinión del tipo de usuario que utilizará la aplicación.

![screen shot 2017-11-25 at 12 34 18](https://user-images.githubusercontent.com/22213393/33230087-ff6069bc-d1dc-11e7-841e-2f3aba531d16.png)

## Entidades

### DinstanceRoute.

## Navegación entre entidades.

En este caso, se utiliza navegación para establecer relaciones las cuales no se desea persistir los atributos de destino, se utilizará para las siguientes relaciones:
- User -> Position:
    CurrentPosition: La posición actual del usuario se va calculando conforme va moviendose el usuario, por tanto, no requiere persistir dicho dato.
- DistanceRoute -> Position.
    userPosition: Al igual que la posición de un usuario la posición respecto la ruta del usuario no es necesario ser almacenada.
