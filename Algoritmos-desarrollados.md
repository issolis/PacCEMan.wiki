## Algoritmo de Pathfinding

El algoritmo de Pathfinding es una de las bases del juego desarrollado, ya que determina el movimiento de los fantasmas los cuales son los enemigos del juego. Es cierto que cada fantasma tiene un "comportamiento" diferente pero todos parten del algoritmo de Pathfinding. Se explicará como funciona el algoritmo y la manera en la que cada fantasma se desplaza por el mapa.

El algoritmo de Pathfinding utilizado en el presente proyecto utiliza el algoritmo A* para determinar la mejor ruta. Una vez creada la matriz como estructura de datos (la manera en la que se crea se explicó en la sección anterior), el algoritmo hace uso de la lista _OpenNodeList_ la cual aloja los nodos que se están evaluando en un momento determiando y la lista _ClosedNodeList_, la cual guarda los nodos bloqueados o ya revisados. Incialmente el algoritmo lo que hará es guardar los nodos que representan obstáculos en la _ClosedNodeList_. Ahora, se llamará al algoritmo de Pathfidning brindando como parametros de entrada el id del nodo inicial y el id del nodo final.
El algoritmo A* basa su funcionamiento en la evaluación de tres parámetros:

* g cost: El cual representa que tan lejos se encuentra el nodo que está siendo evaluado del nodo de partida.
* h cost (heurística): Este indica que tan lejos está el nodo valuado del nodo final.
* f cost: Esta es simplemente la suma del g cost y el h cost.

Si dos o más nodos tienen el mismo valor de f, entonces se tomará el nodo que tenga el menor h cost y en caso de que el h cost también sea el mismo, se puede tomar cualquier nodo de manera aleatoria.

Volviendo al Pathfinding desarrollado para este proyecto, lo primero que se hace es calcular el el valor del h cost para cada nodo mediante el método **defineH**. Llegados a este punto el algoritmo empieza a calcular el valor de g y f para los nodos que circundan el nodo de inicio y acá se empieza un bucle, ya que nuevamente se tomará el nodo con el valor de f cost más bajo, se calculan los valores de g y f y así sucesivamente hasta llegar al nodo final. Una vez que se encuentra la ruta más corta, esta se envía al cliente para que siga el camino respectivo.

En el juego se consideran 4 fantasmas, cada uno se mueve por el mapa de una manera ligeramente distinta, pero todos utilizan el algoritmo de Pathfinding de algún modo para lograrlo. El fantasma azul, persigue al jugador en todo momento por lo que el punto final que se le pasa al Pathfinding es la localización del jugador. El fantasma café se mueve aleatoriamente por el mapa de modo que se escoge un nodo final aleatorio cada 3 segundos para lograr ese efecto. El fantasma rojo también se mueve aleatoriamente, pero si se encuentra a menos de tres bloques del jugador, empezará a seguirlo hasta que el jugador salga del rango. Finalmente el fantasma rosado se mueve de manera aleatoria pero en momentos aleatorios empezará a seguir al jugador por unos segundos.

## Algoritmo para manejo de señales del control
El control creado para el juego tiene un algoritmo específico mediante el cual las señales se transmiten desde cada uno de los botones del control hasta el cliente. 

Se crea una clase llamada _ArduinoSignalReader_; dicha clase hereda a su vez de la clase _Thread_ de java, para poder generara un hilo que se mantenga activo y escuchar cualquier señal que pueda recibir desde el control. Si una señal es captada por dicho hilo, este guardará la señal en una lista compartida de tipo **BlockingQueue** de manera tal que el cliente pueda estar consultando esa lista periodicamente e ir extrayendo las diferentes señales provenientes del control que hayan sido recopiladas en esa cola compartida.

![inicioRedimensionadoSinFondo](https://github.com/issolis/PacCEMan/assets/50973343/2692b7aa-fbd7-4aec-8fbe-b24ce320b05c)
