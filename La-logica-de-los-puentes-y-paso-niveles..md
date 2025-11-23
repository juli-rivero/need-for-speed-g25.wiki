#  Sistema de Puentes y Overpasses

Este documento explica cómo funciona la lógica de **puentes**, **overpasses**, **barandas**, **sensores** y **layers de renderizado** dentro del motor del juego.  
Toda esta infraestructura permite que un auto pueda **pasar por arriba o por abajo** de otra carretera sin colisionar incorrectamente, y que el cliente lo renderice del modo apropiado.

---

##  1. Buildings: residential, railing, bridges y overpasses

El YAML del mapa permite definir distintos tipos de estructuras dentro de `buildings:`:

### **1.1 Residential**
Bloques comunes de edificio.  
Tienen colisión normal (WALL) y se renderizan al nivel del auto.

```yaml
- type: residential
  vertices:
    - { x: 20, y: 20 }
    - { x: 40, y: 20 }
    - { x: 40, y: 40 }
    - { x: 20, y: 40 }
```

Los *residential* se usan para formar la ciudad y sus obstáculos principales.

---

### **1.2 Railing (barandas del puente)**  
Son pequeños muros que se colocan a los lados del puente para evitar que el jugador "se caiga" cuando está sobre el puente.

```yaml
- type: railing
  vertices:
    - { x: 50, y: 50 }
    - { x: 150, y: 50 }
    - { x: 50, y: 52 }
    - { x: 150, y: 52 }
```

Las barandas:
- Solo afectan autos que están en **layer OVER**
- Se usan mask bits especiales (`CATEGORY_RAILING`) propios en Box2D
- Evitan que el jugador se salga del puente mientras está arriba

---

### **1.3 Bridge (la plataforma transitable)**  
Representa la superficie por la que el auto puede conducir cuando está **en layer OVER**.

```yaml
- type: bridge
  vertices:
    - { x: 50, y: 50 }
    - { x: 150, y: 50 }
    - { x: 150, y: 65 }
    - { x: 50, y: 65 }
```

El puente en sí no determina si un auto pasa arriba o abajo: eso lo determinan los **sensores**.

---

### **1.4 Overpass (siempre se renderiza arriba de todo)**  
Son objetos decorativos o estructuras elevadas que **siempre** deben aparecer encima de los autos.

```yaml
- type: overpass
  vertices:
    - { x: 180, y: 60 }
    - { x: 240, y: 60 }
    - { x: 240, y: 80 }
    - { x: 180, y: 80 }
```

Los overpasses **no tienen colisión**, son puramente visuales y sirven para simular pasadas elevadas en la ciudad.

---

##  2. Sistema de Render Layer (UNDER / OVER)

Cada auto tiene un **RenderLayer**:

```cpp
enum class RenderLayer { UNDER, OVER };
```

- **UNDER** → el auto circula por debajo del puente  
- **OVER** → el auto circula sobre la plataforma del puente  

Esto afecta:
- Renderizado del auto  
- Con qué colisiona (muros, barandas, etc.) gracias a los mask bits

Cada auto empieza en `UNDER` por defecto:

```cpp
car->setLayer(RenderLayer::UNDER);
```

---

##  3. Sensores del puente (BridgeSensor)

Los puentes cuentan con sensores que definen **cuándo un auto debe cambiar de layer**.

Se definen en YAML en la sección:

```yaml
sensors:
  upper:
    - { x: 50, y: 57, w: 6, h: 12 }
  lower:
    - { x: 100, y: 65, w: 40, h: 4 }
```

### Hay 2 tipos de sensores:
```cpp
enum class BridgeSensorType {
    SetUpper,   // El auto pasa a layer OVER
    SetLower    // El auto pasa a layer UNDER
};
```

### Lógica de colisión de sensor:

```cpp
if (sensor->getType() == BridgeSensorType::SetUpper) {
    car->setLayer(RenderLayer::OVER);
}
else if (sensor->getType() == BridgeSensorType::SetLower) {
    car->setLayer(RenderLayer::UNDER);
}
```

### ¿Dónde se colocan?

- **Sensores UPPER** → en los laterales cortos del puente  
  Permiten que el auto suba al puente.

- **Sensores LOWER** → en los extremos largos  
  Indican que el auto vuelve al nivel inferior.


<img width="619" height="297" alt="dsBuffer bmp" src="https://github.com/user-attachments/assets/1acedf24-95e6-4f91-ba3f-1c779ee2cb2b" />


---

##  4. Flujo completo: ¿Cómo sabe un auto si va arriba o abajo?

1. El auto se mueve normalmente en el mundo  
2. Al tocar un sensor:
   - Si es `SetUpper` → layer = OVER
   - Si es `SetLower` → layer = UNDER  
3. El render del cliente:
   - Si OVER → dibuja el auto por encima del puente
   - Si UNDER → dibuja el auto por debajo
4. Las barandas (`type: railing`) solo colisionan con autos en OVER  
5. Las estructuras `overpass` se dibujan siempre arriba de todo  


---

##  Tabla de entidades usadas y su funcion

| Elemento          | Función |
|------------------|---------|
| **bridge**       | Plataforma del puente |
| **railing**      | Barandas laterales (solo afectan layer OVER) |
| **overpass**     | Deck visual que siempre se dibuja arriba |
| **upper sensor** | Sube al auto al puente |
| **lower sensor** | Baja al auto al nivel normal |
| **RenderLayer**  | Determina si el auto va arriba o abajo |

---

