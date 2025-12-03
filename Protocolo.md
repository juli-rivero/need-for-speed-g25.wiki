Para el proyecto, se decidió aprovechar los operadores de inserción `<<` y extracción `>>` que utiliza el lenguaje c++ para estructuras de entrada y salida, como `std::cout`, `std::cin` y `std::ostringstream`.

Así, el protocolo `Protocol`, tiene funciones de base para enviar o recibir `uint8_t`, `uint16_t`, `uint32_t`, `float`, `string` y `vector`. Y permite extender el envío y recibo de otras estructuras desde otros archivos.

Las estructuras que se encuentran en `common/structs.h` se pueden enviar y recibir por protocolo al importar el archivo `common/dto/structs_serializable.h`. Pero, aunque estas estructuras sean serializables, estas no se utilizan de tal forma, sino que se utilizan las estructuras de `common/dto` que actúan como wrapper de las mismas, para así separar responsabilidades.

> [!NOTE]
> El significado de `dto` es Data Transfer Object. Es decir, solamente se utilizan en la comunicación y no en la lógica del servidor ni del cliente. Las estructuras que si se utilizan con este objetivo son las de `common/structs.h`

Los senders y receivers, a fin de cuentas, solo envían las estructuras `dto::Request` y `dto::Response`. Estas estructuras son `std::variant` de todos los dtos en `dto_search` (estructuras para la navegacion de sesiones), `dto_session` (estructuras una vez esta en una sesión, no en partida) y `dto_game` (estructuras una vez se está en partida)

Se puede inundar en los archivos de `common/dto` para entender como cada estructura se encarga de enviar o recibir los atributos que tiene, sin acceder a atributos de atributos. Cada atributo "sabe" cómo ser enviado o recibido debido al correcto uso de los operadores `>>` `<<` ya mencionados.

El protocolo usa internamente un `Socket` provisto por la catedra Veiga, Taller de Programación.

## Interfaces de Protocol

La clase `Protocol` implementa `ProtocolReceiver` y `ProtocolSender`, de tal forma que los `Receiver` solo utilizan `ProtocolReceiver` y los Sender solo `ProtocolSender`

### ProtocolSender

Además de declarar el envío de los tipos de datos primitivos ya dichos, declara el uso de:

- `send()`: para enviar todos los datos almacenados en buffer
- `is_stream_send_closed()`: para ver si la conexión para enviar esta cerrada
- `close_stream_send()`: para cerrar la conexión de envío

> [!NOTE]
> Los paquetes no son enviados tan pronto son insertados, sino que se envian al hacer `protocol.send();` o `protocol << ProtocolSender::send;`

### ProtocolReceiver

Además de declarar el recibo de los tipos primitivos, declara:

- `is_stream_recv_closed`, `close_stream_recv`: idem a `is_stream_send_closed` y `close_stream_send`, pero para recibo.
- `get<T>()`: para recibir un tipo de dato.

> [!TIP]
> En vez de hacer `uint_8 i; protocol >> i;`, se puede hacer `auto i = protocol.get<uint8_t>()`.

## Tests

Los tests estan hechos con ayuda de la dependencia de google tests.

Se pueden correr los tests con `make tests`.

En cada test del protocolo, se utiliza una clase `ProtocolTest` (que se encuentra en 'protocol_mock_class', que instancia un protocolo del cliente y uno del sender para poder usarlo en cada prueba.

En el archivo `protocol_core.cpp` se testea el envío y recibo de todos los tipos primitivos desarrollados directamente en el archivo de la clase `Protocol`, asi como el envio y recibo de varios a la vez.

En el archivo `protocol_variants` se testea que la variante que se envia sea la que se recibe y no otra.

En el archivo `protocol_search`, `protocol_session`, `protocol_game` se testean las estructuras especificas de cada archivo `dto_search`, `dto_session` y `dto_game,` de tal forma que lo que se envía sea exactamente lo que se recibe.