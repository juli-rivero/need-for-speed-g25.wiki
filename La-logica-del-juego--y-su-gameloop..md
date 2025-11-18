# Lógica del Juego y GameLoop.

## 1. Resumen del gameloop

El servidor tiene un hilo dedicado a la lógica de juego en tiempo real (GameSessionFacade).  
Este hilo se encarga de:

- Actualizar cada carrera según el estado del match  
- Aplicar inputs de los jugadores  
- Simular física con Box2D  
- Detectar colisiones y checkpoints  
- Mantener tiempos, estados y condiciones de victoria  
- Generar snapshots que se envían al cliente para su renderización

La lógica se divide en dos niveles:

- **MatchSession**: gestiona el ciclo completo de un match compuesto por varias carreras, penalizaciones, intermisiones y resultados globales.
- **RaceSession**: gestiona la lógica interna de una carrera individual: checkpoints, tiempos, destrucción de autos, progreso de jugadores y comunicación con el mundo físico.

Toda la simulación se ejecuta en tiempo fijo (60hz aprox) dentro de `GameSessionFacade::run()`.

---

## 2. Arquitectura general del servidor (módulo de lógica)

La siguiente imagen resume los componentes principales involucrados en la parte de lógica y física del servidor:

<picture>
 <img width="1131" height="551" alt="sessionLogic" src="https://github.com/user-attachments/assets/20c09f84-73ba-4544-b934-b90e0677a0ff"/>
</picture>

Los módulos clave:

### GameSessionFacade
- Hilo principal del juego  
- Ejecuta el game loop  
- Recibe inputs provenientes de networking  
- Construye snapshots para el cliente

### MatchSession
- Controla:
  - Carreras del match  
  - Tiempos acumulados  
  - Penalizaciones  
  - Creación dinámica de cada RaceSession  
  - Transiciones de estado (Starting → Racing → Intermission → Finished)

### RaceSession
- Controla:
  - Estado de los jugadores durante la carrera  
  - Checkpoints  
  - Destrucción de autos  
  - Finalización por timeout o llegada  
  - Actualización de Car y aplicación de inputs

### Mundo físico (Box2DPhysicsWorld)
- Avanza Box2D en cada tick  
- Mantiene cuerpos físicos  
- Informa colisiones y sensores (checkpoints)

---

## 3. Diagrama de secuencia – GameLoop completo

Este diagrama representa el flujo principal que ocurre cada tick del servidor.
<picture>
<img width="987" height="857" alt="gameloopSequence-Ciclo_principal_del_GameLoop_" src="https://github.com/user-attachments/assets/3e7045bb-1956-4560-a058-b8d14439003c" />
</picture> .

---

## 4. Diagrama de secuencia – Input del jugador → Movimiento del auto

Explica cómo un input del cliente termina afectando el estado del auto en Box2D y en la lógica de carrera.

<picture>
<img width="1273" height="792" alt="inputSequence-Flujo_de_Input_del_Jugador__Movimiento_del_Auto" src="https://github.com/user-attachments/assets/5224dd46-b693-4eec-89db-e13077cafb45" />
</picture>
---

## 5. Diagrama de secuencia – Colisiones y Checkpoints

Muestra cómo Box2D detecta contactos, cómo se procesan en CollisionManager y cómo RaceSession actualiza el progreso del jugador.
<picture>
<img width="1493" height="1018" alt="collisionSequence-Ciclo_de_Física___Colisiones___Checkpoints__con_GameSessionFacade__run_" src="https://github.com/user-attachments/assets/a329ece2-913a-4f99-99fd-580dfbf278ab" />
</picture>


---

## 6. Flujos importantes explicados

A continuación se explican los flujos clave mostrados en los diagramas.

---

### Flujo A — Inicio de una carrera (MatchSession::startRace)

1. Se carga el mapa desde YAML mediante `MapLoader`  
2. Se crean paredes, puentes, checkpoints y spawn points  
3. EntityFactory crea cada entidad lógica + su cuerpo físico en Box2D  
4. CollisionManager registra los cuerpos  
5. Se crean los autos de los jugadores  
6. Se crea la RaceSession  
7. La carrera inicia en estado *Countdown*

<picture>
<img width="1261" height="659" alt="startinGameSequence-Inicialización_de_una_Carrera__MatchSession__startRace_" src="https://github.com/user-attachments/assets/a8fc3cdc-b8c1-4ef5-ad21-920c5c26f3a9" />
</picture>

---

###  Flujo B — GameLoop (actualización 60 FPS)

Para cada tick:

1. GameSessionFacade llama a `MatchSession::update`  
2. MatchSession delega en RaceSession  
3. RaceSession aplica inputs de jugadores  
4. Se avanza la física (`world.step(dt)`)  
5. CollisionManager procesa contactos  
6. RaceSession actualiza tiempos, checkpoints y estados  
7. GameSessionFacade crea un WorldSnapshot para enviar al cliente

---

###  Flujo C — Input del jugador durante la carrera

1. Un controlador de red recibe el input  
2. Lo reenvía a `GameSessionFacade::onPlayerEvent`  
3. MatchSession asocia el input al jugador  
4. RaceSession procesa el input en el siguiente tick  
5. El Car lo transforma en fuerzas/torques en Box2D

---

###  Flujo D — Detección de checkpoints y colisiones

Box2D detecta:

- Contactos físicos → posibles destrucciones  
- Contactos sensor → checkpoints

CollisionManager:

1. Mapea shapes → entities  
2. Genera eventos  
3. Notifica a RaceSession  
4. RaceSession actualiza progreso o elimina autos

---

## 7. Formato del StaticSnapshot

Se envía **una vez** al comenzar la carrera e incluye:

- Nombre del mapa y ciudad  
- Muros  
- Puentes  
- Checkpoints  
- Hints  
- Spawn points  
- CarStaticInfo

Esto evita enviar geometría en cada tick.

---

## 8. Formato del WorldSnapshot (enviado cada tick)

Incluye:

- Estado del match  
- Estado de la carrera  
- Tiempo transcurrido y countdown  
- Posición, velocidad, ángulo y health de cada auto  
- Nitro, frenado, aceleración  
- Progreso de checkpoints  
- Colisiones del tick  
- Lista de jugadores descalificados

El cliente en SDL utiliza este snapshot para renderizar escena y UI.

---

