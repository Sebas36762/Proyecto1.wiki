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

**DoubleLinkedList:** Según se indica en la página web DelftStack(2021), "una lista doblemente enlazada almacena la dirección del nodo anterior y del siguiente", es decir, presenta dos punteros uno para el nodo previo y otro para el nodo siguiente, lo que permite movilizarse en ambas direcciones, ahora bien, teniendo en cuenta la descripción anterior esta estructura de datos se implemento en el programa de la manera en la que el enunciado dado lo solicitaba. Esta estructura se encuentra en el paquete `"DoubleLinkedList"` y en la clase `"DoubleLinkedList"` en donde se crea por medio de los métodos de `addCasilla( )` y `Casillas( )` siendo este último quien le propicia la particularidad de dar un tipo de casilla de manera aleatorea; los nodos(cada casilla) que componen esta estructura(la lista doblemente enlazada) se apoya de la clase `"DoubleNode"` ubicada en el mismo paquete, en donde se crean los métodos para la creación de los nodos especificamente `setPrev( )` y `getNext( )`, además se presentan otros métodos para la asignación de los tipos de casilla.

**StackList:** Stack o pila, esta estructura se implementó en el código fuente del programa como un método llamado `StackLabels( )`, el cual se creó para lograr el almacenamiento los diferentes JLabel que se utilizan para poder asignar un tipo de casilla a cada nodo de la lista doblemente enlazada, lo que en la interfaz gráfica serían las casillas de tablero; como se observó en el contenido del curso, para esta estructura se implemetaron otros métodos como `push( )` para agregar un elemento tipo JLabel al stack, método `pop( )` para eliminar alguno de los elementos agregados y finalmente `peek( )` para sacar el elemento del top.
***


**d. Descripción detallada de los algoritmos desarrollados:**

* **Algoritmo de Singleton:** En el desarrollo del proyecto se implementó el algortimo de "Singleton Pattern", el cual según se indica en la página Geek for Geeks(2020), "este es un patrón de diseño que restringe la instanciación de una clase a un objeto"; este patrón de diseño se utilizó en el código fuente del proyecto para la construcción del dado, dado el cual es utilizado para el movimiento aleatorea que caracteriza en una parte la jugabilidad. Singleton Pattern dentro del archivo del proyecto se encuentra en la clase **"Dice"** que a la vez se enceuntra dentro del paquete **"BoardElements"**; para su implementación primero se declaró una variable de tipo **private static** donde esta se instanciaba a si misma, seguido se creó un constructor tipo **private**, el cual se encontraría vacío, finalmente se creó un método **"public static"**, por medio del cual se instancia la clase "Dice" utilizando `Dice.getInstance( )` desde cualquier otra clase.

* **Algoritmos vitales:** Además del Singleton, el programa cuenta con algunos otros algoritmos que son vitales para su funcionamiento, y no se hace referencia a característicasespeciales o particularidades, a continuación algunos de estos:

  * **Conexión servidor-cliente:** Este algoritmo es el que crea la conexión entre los puentes dados por los sockets, para su creación se utlizan métodos `public void linkC( )` para el cliente y `public void linkS( )` para el servidor. Entrando en detalle en el método `linkC( )` se instacia el socket donde se le da el host, siendo este "LocalHost", y un puerto, "7777", por medio del cual es que se da la conexión como tal, además este contiene la variable "sender" a la cual se le asigna como el canal para poder realizar la transferencia de datos, en cuanto al método `linkS( )` este de igual manera cuenta con la instanciación del socket del servidor al cual se le asigna el puerto "7777" para realizar la conexión y además se acepta la llegada del socket del cliente, nuevamente se asigna la variable "sender" como canal de envío y se da inicio a los hilos creados.  

  * **Threads servidor-cliente:** Los hilos que se crean se consideraron como algoritmos vitales puesto que por medio de estos es que se realiza la transferencia de datos desde el servidor al cliente y viceversa, los hilos en sí se crean en los métodos `public void run( )` respectivos para cada clase. El método `run( )` tanto del cliente como del servidor contiene dentro de un try catch diferentes métodos instanciados, los cuales le permiten al hilo: recibir los datos que se le trasfieran ya sea un String o una lista, la actualización del movimiento de los jugadores, el uso del sistema de turnos y la realización del movimiento de la casilla de reto según sea el caso, finalmente este método emplea una iteración para poderse mantener abierto y a la escucha por medio de un while.

* **Algoritmos de apoyo:** Pese a no ser algoritmos que toman protagonismo es importante hacer mención a lo que decidimos llamar algoritmos de apoyo; se consideraron algoritmos de apoyo a aquellos **métodos** que su implementación es de importancia para los algoritmos vitales, dentros de estos métodos se pueden mencionar: `sendMsg( )`, este es un método para el envío de datos tipo String, `updateMove( )`, método que se emplea para la actualización de los movimientos realizados por los jugadores en la ventana respectiva, `sendList( )`, este método realiza el envío de un lista convertidad en String donde parte del servidor y se recibe y descompone en el cliente. 

* **Algoritmo DoubleLinkedList:** Pese a ya ser mencionado como una estructura de datos desarrollada, los integrantes del equipo de trabajo consideramos que es importante hacer la mención, de manera indirecta, de este algoritmo y los métodos que en el se implementan, puesto que de una u otra manera este termina siendo importantes para el programa.

Son entonces los anteriores algunos de los algoritmos desarrollados en el código fuente o bien en el programa.


***


**e. Problemas(bugs) encontrados en el trabajo:**

* Un posible bug que se puede llegar a presentar es que en alguna de las ejecuciones completas del programa, uno de los jugadores podría llegar a salirse de los límites dados, incluso llegar a desaparecer, esto como se menciona es algo que sucede en escasas ocasiones puesto que la maoyría de test que se le hicieron al estar por completo tuvieron una ejecución completa exitosa.

*** 