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

### Hilos

En cada cliente hay tres hilos:
- Un hilo para recibir respuestas.
- Un hilo para enviar peticiones.
- El hilo principal donde corren las salas con Qt en un momento y el gameloop con SDL en otro.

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

### Hilos

El servidor utiliza:

- El hilo principal que inicializa los otros hilos y se queda en escuchando por entrada estandar si se escribe una 'q' para cerrar el servidor.
- Un hilo del aceptador, que escucha si un nuevo cliente quiere establecer un servidor.
- Por cada cliente hay 3 hilos:
  - Un hilo para escuchar peticiones del cliente.
  - Otro hilo para enviar respuestas al cliente.
  - Un tercer hilo que maneja a los controladores individuales para que no haya deadlocks cuando un listener se quiere desuscribir en medio de un callback.
- Un hilo por cada gameloop (una vez que se inicio partida).

### Sincronización

-   **Mutexes** para manejar estructuras compartidas entre múltiples
    clientes (monitor de clientes, monitor de salas, sala accedida por multiples clientes).\
-   **Colas internas** en el gameloop, que produce snapshots a
    intervalos fijos.

## Api / Listener

### Cliente

Para solicitar cambios al servidor se utiliza una Api, para recibirlos se hereda de Connexion::Listener y se sobreescribe la función.

- Para obtener todas las sesiones activas se utiliza `request_search_all_sessions` y se recibe por `on_search_response`.
- Para unirse a una sesion se utiliza `request_join_session` y se recibe, en caso de exito, por `on_join_response`, el cual proporciona información más detallada sobre la sesión y sobre los coches disponibles.
- Para obtener la información de la capacidad máxima de las sesiones y saber que mapas hay, para definirlo antes de crear una sesió, se utiliza `request_static_session_data` y se recibe por `on_static_session_data_response`.
- Cuando se crea una session, se une al mismo tiempo, se utiliza `request_create_and_join_session` y se recibe por `request_join_session`.
- Para salir de una sesion, se utiliza `request_leave_current_session` y se recibe una respuesta por `on_leave_response`.
- Para setear que coche se elige, se utiliza `choose_car` y se recibe por `on_session_snapshot`.
- Para declarar que se esta listo para la partida, se utiliza `set_ready` y se recibe por `on_session_snapshot`.
- Una vez se empieza la partida (todos los jugadores estan listos), se recibe informacion sobre el mapa por `on_start_game`
- Cuando se cambia de circuito, se recibe un paquete sobre el nuevo circuito por `on_new_race`
- En partida, se pueden enviar acciones con `start_turning`, `stop_turning`, `start_accelerating`, `stop_accelerating`, `start_breaking`, `stop_breaking`, `start_using_nitro`, `cheat` y `upgrade`. Todo cambio se ve reflejado en los continuos `on_game_snapshot`
- Las colisiones no aparecen en cada snapshot. Además es importante cada colision, no como los snapshots que se pueden ignorar y quedarse con el último de estos. Por este motivo, las colisiones se reciben como eventos en `on_collision_event`.

### Server

Los mensajes recibidos y enviados por el servidor son inversos a los de los clientes, todo lo que el cliente envía como peticiones, el servidor lo recibe como peticiones, y todo lo que el cliente recibe como respuestas, el servidor las envia como respuestas.

## Véase también

Para saber sobre cómo los mensajes se intercambian entre el cliente y el servidor, véase [Protocolo](https://github.com/juli-rivero/need-for-speed-g25/wiki/Protocolo)
