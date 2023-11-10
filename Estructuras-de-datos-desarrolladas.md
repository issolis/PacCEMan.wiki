## Estructura para abstraer la matriz del juego

### Node (Struct)

Esta estructura define cada casilla de la matriz como un nodo. Cada nodo referencia a punteros up, down, right, left, (direcciones en inglés) de modo que cada nodo guardará un referencia a sus nodos adyacentes. Además, se guarda referencia al nodo padre Y guarda un atributo id que es específico para cada nodo.

### NodeList  (Struct)

Es basicamente un lista que guarda elementos de tipo Node. Tiene dos punteros, uno a un nodo que será la cabeza de la lista y otro nodo que apunta al sigueinte elemento de la lista. 
En el proyecto esto se utiliza para crear una lista de nodos abiertos y otra lista de nodos cerrados, la cual será de mucha utilidad para la creación de un algoritmo Pathfiding que se explicará en otra sección.

### NodeID (Struct)

La estructura NodeID es simplemente una estructura que guarda un miembro id además de tener la posibilidad de guardar un apuntador a un nodo siguiente.


Las tres estructuras mencionadas permiten generar un estructura por medio del método "MadeMatrix(row, col)", esta estructura al final será una matriz de 15 por 15 en la cuál cada casilla de la matriz estará conectada a las casillas circundantes (a excepción de las diagonales), también cada una de las casillas tendrá su propio id, de modo que podrá ser fácilmente encontrado. Los Id's son creados utilizando la siguiente fórmula: <br>
<p align="center">id = j+(i-1)*15</p>

Donde i representa las filas que pueden variar de 1 a 15 y j representa las columnas que varían entre 1 a 14.