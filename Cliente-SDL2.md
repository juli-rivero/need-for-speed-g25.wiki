La siguiente pagina explica a nivel técnico y de implementación como fue diseñado e implementado el cliente SDL2 del visual, el cual el usuario utiliza para jugar una partida.

Dicho componente se implemento exclusivamente utilizando [los bindings de SDL2 para C++ libsdl2pp](https://libsdl2pp.github.io/), tomando componentes visuales y auditivos de otras fuentes (mencionados al final de la pagina).

## Teclas

Las siguientes teclas se soportan en el cliente:
| Tecla | Accion |
| --- | --- |
| Arriba / W | Acelerar. |
| Abajo / S | Desacelerar. |
| Izquierda / A | Girar a la izquierda. |
| Derecha / D | Girar a la derecha. |
| Barra espaciadora | Activar nitro. |
| 1 | Durante carreras, aplicar mejora a aceleracion. |
| 2 | Durante carreras, aplicar mejora a velocidad maxima. |
| 3 | Durante carreras, aplicar mejora a nitro.
| 4 | Durante carreras, aplicar mejora a la vida actual. |
| Alt + V | Trampa (Vida infinita). |
| Alt + G | Trampa (Ganar instantáneamente). |
| Alt + P | Trampa (Destruir todos los coches instantáneamente). |

## Estructura

<img width="908" height="387" alt="image" src="https://github.com/user-attachments/assets/b73fbc80-8b67-4e1d-9138-0bdce217f6c7" />

Internamente el provecto se encuentra dividido en las siguientes clases principales:

| Clase | Descripción |
| --- | --- |
| Game | El "cerebro" del juego, dicho de una forma. Maneja el gameloop, la actualización de estado interno y orquesta las actualizaciones de video y audio de Sound y Screen. |
| Screen | Maneja toda la parte visual del juego, encolando llamadas hacia un [componente Renderer de SDL2](https://libsdl2pp.github.io/classSDL2pp_1_1Renderer.html). |
| Sound | Maneja toda la parte auditiva, utilizando un [componente Mixer de SDL2](https://libsdl2pp.github.io/classSDL2pp_1_1Mixer.html) para manejo de canales y volumen. |

Y las siguientes clases auxiliares:
| Clase(s) | Descripción |
| --- | --- |
| SdlApp | Inicializacion de componentes SDL utilizados por Game, Screen y Sound, actuando como capa de abstracción del resto del juego. |
| PlayerCar y NpcCar | Componentes auxiliares de Game que actúan como pseudo-structs, calculando datos relevantes para un jugador y para un NPC de los datos guardados del snapshot actual. Ambas heredan de BaseCar para componentes comunes (como posición y capa de renderizado) |
| SdlButton | Componente auxiliar de Screen con pasos para dibujo de un botón en pantalla y manejo de eventos relevantes a ello. |
| AssetsScreen y AssetsSound | Componentes generales, diseñados para ser usados como singleton, con todas las fuentes visuales usadas por Screen y Sound respectivamente. |

Para mas detalles entre la conexión entre el cliente y el servidor, véase la pagina [Protocolo](https://github.com/juli-rivero/need-for-speed-g25/wiki/Protocolo).

## Manejo de Snapshots

El cliente opera con dos tipos de snapshots: el snapshot estático, el cual contiene configuración de la carrera, y el snapshot normal, enviado en cada actualización del servidor, con información de la partida en si.

Para evitar race conditions respecto a modificar el estado del snapshot mientras el cliente lo lee, el cliente toma un paso explicito para crear una copia local de los datos a utilizar, asegurándose uso exclusivo a ellos mediante un mutex. Esta copia local unicamente se modifica en este paso y se utiliza para actualizar Screen y Sound luego del mismo, lo cual no permite ninguna race condition.

## Operación por Frame (clase Game)

Mas en especifico, en cada frame, operando con una velocidad planeada de 60 FPS (≈ 0.017ms por frame), realiza las siguientes operaciones, las cuales se pueden encontrar en el método `Game::start()`:
1. Procesar eventos pendientes de SDL, enviándolos mediante la API a servidor si fuese necesario.
2. Actualizar el estado interno, guardando copias de los eventos relevantes del ultimo snapshot recibido en el cliente.
3. Detectar cual es la información que corresponde al jugador actual.
4. Actualizar la cámara para que este centrada en el jugador actual.
5. Dibujar todos los componentes de la pantalla.
6. Actualizar componentes auditivos, en caso de ser necesario.
7. Ir al siguiente frame.

## Componente visual (clase Screen)

El componente visual soporta distintas "capas de renderizado", indicadas en los snapshot como UPPER y LOWER, lo cual causa el siguiente orden de prioridades respecto a que componente del juego debería estar arriba

Los componentes son, de menor a mayor prioridad:
* La ciudad en si
* Coches en capa LOWER
* Puentes
* Coches en cada UPPER
* Carteles ("overpasses")
* Checkpoints
* HUD

De esta forma el cliente soporta dibujar coches debajo de puentes, pero en si debajo de carteles.

## Componente de sonido (clase Sound)

El componente de sonido maneja ambos la musica, la cual nunca se interrumpe, y los efectos de sonido, los cuales operan bajo un sistema de prioridades con un limite de un sonido por jugador, evitando sobrecargar al jugador con decenas de sonidos.

Los efectos son, de menor a mayor prioridad:
* Frenar
* Activar Nitro
* Chocar
* Explotar

Si un jugador que ya tiene un sonido asignado intenta reproducir uno de mayor prioridad, este sobrescribe y frena completamente el anterior. La única excepción siendo los sonidos de siguiente checkpoint y de terminar la carrera. Estos unicamente se reproducen para el jugador actual y no entran bajo ninguna prioridad (o sea, siempre se reproducen).

Adicionalmente para estos efectos el sonido se atenuá basado en que tan lejos de la cámara esta.

## Fuentes Usadas
A continuación, todas las fuentes usadas para imágenes y sonidos específicos.

| Archivo(s) | Fuentes |
| --- | --- |
| assets/cars/*.png | Sprites de Grand Theft Auto (GBC), rippeados por [JCMSantoro](https://www.spriters-resource.com/profile/jcmsantoro/). |
| assets/cities/*.png | Sprites de Car Jack Streets (Mobile), rippeados por [Solink](https://www.spriters-resource.com/profile/solink/). |
| assets/fonts/OpenSans-Regular.ttf | Fuente de uso libre por Steve Matteson. |
| assets/misc/arrow.png | Asset original. |
| assets/misc/explosion.png | [spr_realisticexplosion de Deltarune](https://www.spriters-resource.com/pc_computer/deltarune/asset/162192/), originalmente de "Pyromania! - Playing with Fire" (1998).
| assets/sound/*.ogg | Efectos de sonido tomados de [Freesound](https://freesound.org/).
| assets/sound/*.mp3 | Musica tomada del canal de YouTube [The B Brothers](https://www.youtube.com/@TheBBrothers20).

Para los sonidos, ver el archivo "assets/sound/Fuentes Usadas.txt" para mas detalles de fuentes especificas.