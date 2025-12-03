El siguiente diagrama muestra la comunicación entre el cliente y el servidor, donde el servidor asigna a cada cliente un manejador cuyas responsabilidades y componentes son simétricos a los que existen en el cliente.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/3a30238e-89ee-4542-9091-e378d877495d">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/a6769bb3-e9c5-4394-a485-07bd363a0a2c">
  <img src="https://github.com/user-attachments/assets/a6769bb3-e9c5-4394-a485-07bd363a0a2c" alt="diagrama que representa la conexión entre cliente y servidor">
</picture>


## Cliente

El cliente cuenta con dos entornos gráficos:

-   **Qt** para las ventanas estáticas (buscar sala, crear sala, sala de
    espera, selección de vehículo).\
-   **SDL** para la ventana de juego en tiempo real.

Ambos interactúan con el **Sender del cliente**, quien implementa la
**API de Requests**.\
Por lo tanto, los componentes del cliente utilizan la API sin conocer
detalles de red: es el Sender quien construye y envía los mensajes al
servidor.

El **Receiver del cliente** recibe todos los mensajes provenientes del
servidor y los envía a **todos los `ResponseListener` registrados**.\
Cada listener decide si reaccionar o ignorar el mensaje.\

### Sincronización

Receiver y Sender son dos hilos aparte del principal.
Es tarea de los que reciben las respuestas el sincronizar ambos hilos 
con las estructuras que sean mas convenientes

-   **Qt** utiliza
    `QMetaObject::invokeMethod(..., Qt::QueuedConnection)` para reenviar
    eventos al hilo principal.\
-   **SDL** utiliza:
    - Dos mutexes para la sincronización de elementos en los que sólamente se necesita conseguir el más reciente, como los snapshots e información de la última carrera
    - Una cola provista por la cátedra para la sincronización de elementos en donde todos son importantes, como los eventos de colisiones recibidas.

## Servidor

La estructura del servidor es similar a la del cliente.

Cada cliente conectado posee un **ClientHandler**, que contiene:

-   Un **Sender** para enviar mensajes al cliente.\
-   Un **Receiver**, que implementa el escuchador de peticiones.\
-   Un conjunto de **controladores particulares**, creados dinámicamente
    según la fase en la que se encuentre el cliente (buscar sala, sala
    de espera, juego, etc.).

Todos los controladores específicos **heredan de un listener de
peticiones**.\
Esto significa que:

-   El Receiver del ClientHandler recibe una petición.\
-   Se la envía a **todos los controladores registrados**.\
-   Cada controlador puede **reaccionar o ignorar** la petición según el
    tipo.

### Sincronización

-   **Mutexes** para manejar estructuras compartidas entre múltiples
    clientes (monitor de clientes, monitor de salas, sala accedida por multiples clientes).\
-   **Colas internas** en el gameloop, que produce snapshots a
    intervalos fijos.

### Véase también

Para saber sobre que mensajes se intercambian entre el cliente y el servidor, véase [Protocolo](https://github.com/juli-rivero/need-for-speed-g25/wiki/Protocolo)
