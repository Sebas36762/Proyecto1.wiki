**Institución:** Instituto Tecnológico de Costa Rica.

**Área:** Ingeniería en Computadores.

**Curso:** Algoritmos y Estructuras de Datos I.

**Profesor:** Antonio Gonzales Torres.

**Grupo:** 02.

**Proyecto #1:** Math Socket.

**Equipo de trabajo:** 06.

**Integrantes:** 

* Gustavo Alvarado Aburto | 2021055170.

* Sebastián Chaves Ruiz   | 2021032506.

* Byron Mata Fuentes      | 2021430403.

**Año:** 2021


***


**a. Breve descripción del problema:**

El problema que se presenta es la elaboración de un juego de mesa para dos jugadores simultáneos, este se llama "Math Socket", el juego consiste de un tablero de mínimo 4x4 y máximo de 6x6, dentro de este deben de existir tres tipos de casillas: reto, túnel y trampa, cada una de estas tiene un función y/o movilidad especial para cada caso, la ubicación de cada una de las casillas debe de ser aleatorea, pero esta debe de mantener una proporción de 50% para las casillas de trampa y túnel y el otro para las de reto. La comunicación entre los jugadores debe de ser por medio de sockets un como servidor y otro como cliente, la jugabilidad será por turnos y cada jugador se podrá mover por el tablero con un dado que tendrá como número máximo un 4. Finalmente dado que le flujo del juego no siempre es hacia adelante, el tablero se deberá representar como una lista doblemente enlazada y los nodos de esta corresponderán a cada casilla.


***


**b. Diagrama de clases:**


***


**c. Descripción de las estructuras de datos desarrolladas:** 

**DoubleLinkedList:** Según se indica en la página web DelftStack(2021), "una lista doblemente enlazada almacena la dirección del nodo anterior y del siguiente", es decir, presenta dos punteros uno para el nodo previo y otro para el nodo siguiente, lo que permite movilizarse en ambas direcciones, ahora bien, teniendo en cuenta la descripción anterior esta estructura de datos se implemento en el programa de la manera en la que el enunciado dado lo solicitaba. Esta estructura se encuentra en el _**paquete**_ `"DoubleLinkedList"` y en la _**clase**_ `"DoubleLinkedList"` en donde se crea por medio de los métodos de `addCasilla( )` y `Casillas( )` siendo este último quien le propicia la particularidad de dar un tipo de casilla de manera aleatorea; los nodos(cada casilla) que componen esta estructura(la lista doblemente enlazada) se apoya de la _**clase**_ `"DoubleNode"` ubicada en el mismo **_paquete_**, en donde se crean los métodos para la creación de los nodos especificamente `setPrev( )` y `getNext( )`, además se presentan otros métodos para la asignación de los tipos de casilla.

***


**d. Descripción detallada de los algoritmos desarrollados:**

**Algoritmo de Singleton:** En el desarrollo del proyecto se implementó el algortimo de "Singleton Pattern", el cual según se indica en la página Geek for Geeks(2020), "este es un patrón de diseño que restringe la instanciación de una clase a un objeto"; este patrón de diseño se utilizó en el código fuente del proyecto para la construcción del dado, dado el cual es utilizado para el movimiento aleatorea que caracteriza en una parte la jugabilidad. Singleton Pattern dentro del archivo del proyecto se encuentra en la clase **"Dice"** que a la vez se enceuntra dentro del paquete **"BoardElements"**; para su implementación primero se declaró una variable de tipo **private static** donde esta se instanciaba a si misma, seguido se creó un constructor tipo **private**, el cual se encontraría vacío, finalmente se creó un método **"public static"**, por medio del cual se instancia la clase "Dice" utilizando Dice.getInstance() desde cualquier otra clase.

**Algoritmos vitales:** Además del Singleton, el programa cuenta con algunos otros algoritmos que son vitales para su funcionamiento, y no se hace referencia a característicasespeciales o particularidades, a continuación algunos de estos:

* Conexión servidor-cliente: Este algoritmo es el que crea la conexión entre los puentes dados por los sockets, en donde para su creación se utlizan métodos como `linkC( )` para el cliente y `linkS( )` para el servidor. Entrando en detalle en el método `linkC( )` se instacia el socket donde se le da el host, siendo este "LocalHost", y un puerto, "7777", por medio del cual es que se da la conexión como tal, además este contiene la variable "sender" a la cual se le asigna como el canal para poder realizar la transferencia de datos, en cuanto al método `linkS( )` este de igual manera cuenta con la instanciación del socket del servidor al cual se le asigna el puerto "7777" para realizar la conexión y además se acepta la llegada del socket del cliente, nuevamente se asigna la variable "sender" como canal de envío y se da inicio a los hilos creados.  




***


**e. Problemas(bugs) encontrados en el trabajo:**


*** 