# BlaCEkJack

## Requisitos
### Sistema Operativo: Linux
### DrRacket 7.4

## Instrucciones de juego

### EN LA PANTALLA DE INICIO
* Se ingresan los nombre de usuarios que van a jugar.
* Máximo tres usuarios.
* No se pueden dejar campos en blanco.
* No se puede repetir nombre.
* Los nombre no pueden iniciar con "-".
* El "-" representa que no hay jugador.
* El botón de "Cancelar", regresa todos los valores a los de inicio.
* El botón de "Ok", revisara que los nombres de usuarios cumplan lo estipulado anteriormente, en el caso que lo cumplan iniciara el juego; en caso contrario regresa todos los valores a los de inicio.

### EN LA PANTALLA DE JUEGO
![Pantalladejuego](https://user-images.githubusercontent.com/38637984/67419438-ed2d3b80-f589-11e9-8f09-70afde2c1507.png)
1. Lista de jugadores, incluyendo al Crupier.
2. Botones de pedir carta y "plantarse" para cada jugador.
3. Botón de "Salir", termina el programa.
4. Zona de jugador, contiene el nombre y la puntuación del jugador.
* Cada jugador solo puede darle una vez al botón de pedir carta por ronda.
* Si el jugador se "planta" no se le dará mas el turno.
* Si el jugador tiene un puntaje mayor o igual a 21, se plantara automáticamente.
* El valor de la carta "As" se le dará automáticamente, según el puntaje que tenga el jugador en el momento, si es menor o igual a 10 se le dará el puntaje de 11; en caso contrario se le dará el valor de 1.
* Cuando todos los jugadores se hayan "plantado" y el Crupier se haya plantado, se ira a la pantalla de puntuaciones.

### EN LA PANTALLA DE PUNTUACIONES
* Se puede ver los jugadores ordenados según el puntaje.
* El jugador que gana es el mas cercano a 21, pero si se paso de este valor no puede ganar.
* Se puede ver la cantidad de victorias que tienen los jugadores.
* El botón de "Play Again", permite jugar otra vez manteniendo los jugadores y sus rachas.
* El botón de "Finish", termina el programa.