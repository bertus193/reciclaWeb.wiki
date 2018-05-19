## Diagrama final

<a href="https://user-images.githubusercontent.com/22213393/40271424-69332b1e-5b9d-11e8-9a39-2c3eb6044445.png"
target="_blank"><img src="https://user-images.githubusercontent.com/22213393/40271424-69332b1e-5b9d-11e8-9a39-2c3eb6044445.png"/></a>


## Historial

Se hará una primera versión de la interfaz de la aplicación con el fin de conocer la opinión del tipo de usuario que utilizará la aplicación.

<a href="https://user-images.githubusercontent.com/22213393/34272707-9f8d6994-e691-11e7-9e15-89c585ae2e93.png"
target="_blank"><img src="https://user-images.githubusercontent.com/22213393/34272707-9f8d6994-e691-11e7-9e15-89c585ae2e93.png"/></a>

## Entidades

### DinstanceRoute.

## Navegación entre entidades.

En este caso, se utiliza navegación para establecer relaciones las cuales no se desea persistir los atributos de destino, se utilizará para las siguientes relaciones:
- User -> Position:
    CurrentPosition: La posición actual del usuario se va calculando conforme va moviendose el usuario, por tanto, no requiere persistir dicho dato.
- DistanceRoute -> Position.
    userPosition: Al igual que la posición de un usuario la posición respecto la ruta del usuario no es necesario ser almacenada.