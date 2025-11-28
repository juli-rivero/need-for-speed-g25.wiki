# Sistema de NPCs — Documentación Técnica

## Resumen General

Se describe la **arquitectura completa del sistema de NPCs** implementado en el proyecto Need for Speed – Taller de Programación (FIUBA).  
Incluye:

- Arquitectura general del subsistema
- Explicación de cada archivo y responsabilidad
- Descripción del flujo de ejecución
- Detalles de IA (Steering Behaviors)
- Manejo de colisiones, capas y puentes
- Bibliografía usada en el diseño

**Bibliografía principal**:  
Craig Reynolds — “Steering Behaviors for Autonomous Characters”, 1999.

---

# 1. Arquitectura General del Sistema

<img width="890" height="1436" alt="npcLogic-Diagrama_de_Clases__Sistema_de_NPCs" src="https://github.com/user-attachments/assets/b4aa647f-4e48-4602-b430-f739a6c7a05a" />

---

# 2. Explicación de Archivos y Responsabilidades

## 2.1 `RoadGraph.h / RoadGraph.cpp`

### **Responsabilidad**
Construye un **grafo navegable de calles** usando los rectángulos del yaml generado con el editor.  
Este grafo sirve como mapa lógico para que los NPCs sepan:

- dónde están las intersecciones,
- qué nodos están conectados,
- en qué dirección pueden avanzar.

### **Principales estructuras**

#### `RoadShape`
Representa una calle horizontal o vertical proveniente del editor.

#### `IntersectionNode`
Un punto donde dos calles se cruzan.  
Incluye:

- id
- posición (b2Vec2)
- lista de `connectedRoadIds`

#### `RoadSegment`
Tramo entre dos nodos contiguos en la misma calle.

### **Algoritmo de construcción**
1. Detectar intersecciones entre pares de calles mediante overlap.
2. Crear nodos únicos usando heurística de “isNear”.
3. Ordenar nodos por posición a lo largo de la calle.
4. Crear segmentos consecutivos entre nodos.
5. Asociar cada segmento a sus nodos `a` y `b`.

### **Resultado**
Un grafo completo de navegación par simular el trafico en el juego.

---

## 2.2 `NPCVehicle.h / NPCVehicle.cpp`

### **Responsabilidad**
Es la clase que implementa la “IA de movimiento” del NPC, un wrapper de la clase Car.

Contiene:

- El `Car` físico Box2D (como cualquier auto)
- Nodo objetivo y nodo anterior
- Steering behavior (seek)
- Correcciones físicas como killLateralVelocity
- Rotación suave hacia el objetivo

### **Funciones clave**

#### `setTargetNode(node)`
Guarda previamente el nodo anterior para evitar retrocesos.

#### `steeringSeek()`
Implementación del comportamiento “seek” de Reynolds:
1. desired = normalizar(target - pos)
2. desired *= velocidad deseada
3. steering = desired - velocidad actual
4. applyForce(steering)

#### `killLateralVelocity()`
Cancela derrape lateral para mantener la estabilidad.

#### Rotación suave
Evita saltos bruscos de ángulo.

---

## 2.3 `TrafficSystem.h / TrafficSystem.cpp`

### **Responsabilidad**
Es el **cerebro global del tráfico**.  
La clase encargada de:

- Spawnear NPCs
- Asignar nodo inicial
- Actualizar cada NPC en cada frame
- Seleccionar siguiente nodo al llegar a uno

### **Selección de siguiente nodo**
Regla principal:

1. Obtener todos los nodos que compartan al menos un ID de calle con el nodo actual.
2. **Descartar el nodo previo** para impedir retrocesos.
3. Si no quedan candidatos → permitir volver (calles sin salida).
4. Elegir uno al azar entre candidatos válidos.

---

## 2.4 `EntityFactory.cpp`

### **Responsabilidad**
Crea entidades del mundo físico:

- Autos de jugador
- Autos NPC
- Edificios / railings
- Checkpoints
- Sensores de puentes

Para NPCs, createNpcCar():
1. crea body Box2D
2. asigna categoría CATEGORY_NPC
3. crea objeto Car con EntityType::NPCCar
4. registra en CollisionManager

---

## 2.5 Sistema de Capas (OVER / UNDER)

### **Motivación**
Un puente debe permitir:

- autos arriba y abajo
- autos que pasan por capas distintas → **no colisionan**
- autos en la MISMA capa → sí colisionan

### **Implementación**

En `Car::setLayer()` se actualiza:

- `categoryBits` (tipo de auto: PLAYER o NPC)
- `maskBits` (qué puede chocar conmigo)



---

# 3. Explicación del Movimiento (IA – Steering)

### Basado en Craig Reynolds (1999)

Los NPCs no siguen una spline ni un polinomio.  
Se mueven físicamente con fuerzas, actuando como un "agente" autónomo.

### Beneficios

- Giro suave
- Ajuste dinámico en tiempo real
- No se salen del camino
- No requieren precomputación
- Se integran con Box2D perfectamente

### Kill Lateral Velocity
Ayuda a que el auto “agarre” la calle, evitando derrape excesivo.

### Rotación suave (clamp)
Evita girar de golpe al objetivo.

---

# 4. Snapshots y Cliente

Cada NPC envía en `NpcInfo`:

- posición
- ángulo
- tipo de auto
- capa
- tamaño

El cliente renderiza ordenado:

1. world UNDER (piel baja)
2. autos UNDER
3. decks de puente
4. autos OVER
5. overpasses

---

# 5. Conclusión

El sistema implementado logra:

- Movimiento suave y realista
- Navegación inteligente basada en grafo
- Sin retrocesos gracias a previousNode
- Integración total con Box2D
- Comportamiento natural al cruzar puentes con capas
- Tráfico fluido sin choques entre NPCs (como simplificacion)

El diseño está hecho par poder extenderse fácilmente para:

- Semáforos
- Sistema de prioridades
- Carriles múltiples
- Conducción agresiva o defensiva
- Comportamientos contextuales (evitar jugador, seguirlo, etc)

---
# 6. Bibliografía

### **Principal**
Craig Reynolds — *Steering Behaviors for Autonomous Characters*, 1999.

### **Complementaria**
- Box2D Manual — categorías y máscaras de colisión
- Programming Game AI by Example — Mat Buckland




