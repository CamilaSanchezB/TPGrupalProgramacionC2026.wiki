# TP Grupal Programación C2026 — Wiki

Simulador de una nave estelar escrito en Java 8 (Maven). El sistema modela una
**nave** con recursos limitados, un **motor warp** con estados, una **tripulación**
con haberes liquidables, **misiones** con un ciclo de vida fijo y una **bitácora**
que deja constancia de todo lo que ocurre.

El diseño se apoya en cuatro patrones de diseño, uno por subsistema:

| Patrón | Subsistema | Clase raíz | Página |
|---|---|---|---|
| **State** | Motor Warp | `EstadoMotorBase` | [Patrón State](Patron-State-MotorWarp) |
| **Template Method** | Misiones | `Mision` | [Patrón Template Method](Patron-Template-Method-Mision) |
| **Decorator** | Origen del tripulante | `Decorator` | [Patrón Decorator](Patron-Decorator-Tripulantes) |
| **Factory** | Creación de naves | `NaveFactory` | [Patrón Factory](Patron-Factory-Naves) |

## Índice

- [Arquitectura](Arquitectura) — capas, paquetes y dirección de dependencias.
- [Modelo de dominio](Modelo-de-Dominio) — diagrama de clases completo.
- [Contratos](Contratos) — PRE / POST / INV de cada clase pública.
- [Patrón State — Motor Warp](Patron-State-MotorWarp)
- [Patrón Template Method — Misiones](Patron-Template-Method-Mision)
- [Patrón Decorator — Tripulantes](Patron-Decorator-Tripulantes)
- [Patrón Factory — Naves](Patron-Factory-Naves)
- [Liquidación de haberes](Liquidacion-de-Haberes)
- [Bitácora e informes](Bitacora-e-Informes)
- [Visor universo paralelo](Visor-universo-paralelo)
- [Escenarios de prueba](Escenarios-de-Prueba)
- [Compilar y ejecutar](Compilar-y-Ejecutar)

## Vista de 10.000 pies

```mermaid
flowchart TB
    Main["presentacion.Main<br/>(escenarios A-D)"]
    Asistente["AsistenteDeComando<br/><i>único canal de acceso a la nave</i>"]
    Liquidador["LiquidadorHaberes"]
    Nave["Nave<br/>(abstracta)"]
    Motor["MotorWarp<br/><b>State</b>"]
    Recursos["Recursos<br/>combustible / energía / desgaste"]
    Tripulacion["TripulantesCollection<br/><b>Decorator</b> por origen"]
    Mision["Mision<br/><b>Template Method</b>"]
    Bitacora["Bitacora"]
    Factory["NaveFactory<br/><b>Factory</b>"]

    Main --> Factory
    Main --> Asistente
    Main --> Liquidador
    Factory -.->|crea| Nave
    Mision -->|ordena y consulta| Asistente
    Asistente --> Nave
    Asistente --> Bitacora
    Nave --> Motor
    Nave --> Recursos
    Nave --> Tripulacion
    Liquidador --> Tripulacion
```

## Reglas de oro del diseño

1. **Nadie toca la nave directamente.** Toda orden pasa por `AsistenteDeComando`,
   que consulta antes de operar, registra en la bitácora y rechaza sin efectos
   secundarios (`OperacionRechazadaException`).
2. **Consultar antes de ordenar.** Cada orden tiene su consulta previa
   (`puedeConsumir`, `puedeCargarCombustible`, `estaDisponible`, …). Si la consulta
   da `false`, la orden no se emite.
3. **Todo o nada.** Una operación rechazada deja el estado exactamente como estaba.
4. **El estado del motor es un objeto, no un `if`.** Las transiciones inválidas las
   rechaza el propio estado actual.
5. **Las subclases completan pasos, no alteran el orden.** `Mision.realizar()` es
   `final`.
