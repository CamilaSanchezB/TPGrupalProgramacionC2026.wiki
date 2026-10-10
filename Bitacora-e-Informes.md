# Bitácora e informes

**Clases:** `datos.ClasesBitacora.Bitacora`, `datos.ClasesBitacora.RegitroBitacora`,
`datos.Mision.InformeMision`

Dos mecanismos de trazabilidad complementarios:

| | Bitácora | Informe |
|---|---|---|
| **Granularidad** | Evento por evento, cronológico | Resumen de una misión |
| **Momento** | Durante toda la operación | Al cerrar la misión |
| **Incluye rechazos** | Sí, con su motivo | Sí, en `observaciones` |
| **Mutabilidad** | Crece (append-only) | Inmutable: solo getters |
| **Quién escribe** | `AsistenteDeComando.registrar(...)` | `Mision.cerrar()` |

## Diagrama de clases

```mermaid
classDiagram
    direction TB

    class AsistenteDeComando {
        -Bitacora bitacora
        +registrar(String evento) void
        +mostrarReporteBitacora() void
        +getBitacora() Bitacora
    }
    note for AsistenteDeComando "Único escritor de la bitácora.<br/>Registra TODO: órdenes ejecutadas,<br/>rechazos y transiciones inválidas."

    class Bitacora {
        -ArrayList eventos
        +registrar(String descripcion) void
        +getEventos() ArrayList
    }
    note for Bitacora "Append-only.<br/>La lista es final: se asigna<br/>una sola vez."

    class RegitroBitacora {
        -LocalDateTime tiempoActual
        -String descripcion
        +getTiempoActual() LocalDateTime
        +getDescripcion() String
        +toString() String
    }
    note for RegitroBitacora "Inmutable: ambos campos final.<br/>Se sella la hora en el constructor<br/>con LocalDateTime.now()."

    class Mision {
        <<abstract>>
        -InformeMision informe
        +getInforme() InformeMision
    }

    class InformeMision {
        -String nombreMision
        -ResultadoMision resultado
        -Bitacora bitacora
        -int combustibleConsumido
        -int energiaConsumida
        -int desgasteGenerado
        -int combustibleFinal
        -int energiaFinal
        -int desgasteFinal
        -String observaciones
        +getNombreMision() String
        +getResultado() ResultadoMision
        +getBitacora() Bitacora
        +getCombustibleConsumido() int
        +getEnergiaConsumida() int
        +getDesgasteGenerado() int
        +getCombustibleFinal() int
        +getEnergiaFinal() int
        +getDesgasteFinal() int
        +getObservaciones() String
    }
    note for InformeMision "Solo getters, sin setters.<br/>No imprime nada: solo ofrece datos."

    AsistenteDeComando o-- "1" Bitacora
    Bitacora *-- "*" RegitroBitacora
    Mision *-- "0..1" InformeMision
    Mision o-- "1" AsistenteDeComando
    InformeMision o-- "1" Bitacora
```

## Qué queda registrado en la bitácora

Todo pasa por `AsistenteDeComando`, así que la bitácora es completa por
construcción.

| Origen del evento | Ejemplo de descripción |
|---|---|
| Consumo aceptado | `Consumo realizado, combustible: 4, energia: 5, desgaste: 4.` |
| Consumo rechazado | `Consumo rechazado: recursos insuficientes o desgaste excedido.` |
| Carga aceptada | `Carga de combustible realizada, combustible actual: 100` |
| Carga rechazada | `Carga de combustible rechazada: 50 (debe ser positiva y no superar la capacidad máxima).` |
| Mantenimiento | `Mantenimiento realizado, desgaste actual: 0` |
| Transición de motor | `Preparando salto...` / `Salto realizado, entrando en Warp...` |
| Transición inválida | `Transicion invalida: no se puede entrar en warp en estado Disponible` |
| Ciclo de misión | `Mision preparada`, `Recursos consumidos`, `Misión evaluada: EXITOSA`, `Mision cerrada: M-01 ... - EXITOSA` |
| Rechazo de misión | `Mision rechazada: Recursos Insuficientes` |
| Acción propia de la misión | `Objetivo alcanzado y asistencia realizada` |

## Flujo de un rechazo: la constancia precede a la excepción

```mermaid
sequenceDiagram
    autonumber
    actor Cliente
    participant A as AsistenteDeComando
    participant N as Nave
    participant B as Bitacora

    Cliente->>A: cargarCombustible(50)
    A->>N: puedeCargarCombustible(50)
    N-->>A: false
    A->>A: rechazar("Carga de combustible rechazada: 50 ...")
    A->>B: registrar(motivo)
    Note over B: El evento YA está asentado
    A--xCliente: OperacionRechazadaException(motivo)
    Note over N: La nave no fue modificada
```

El orden importa: `rechazar(...)` primero registra y después lanza. Así el
rechazo queda en la bitácora aunque el cliente capture la excepción y siga
adelante.

## Formato de salida

`mostrarReporteBitacora()` imprime:

```text
=== INFORME OFICIAL DE LA MISIÓN ===
[2026-10-09T21:14:03.112] -> Mision preparada
[2026-10-09T21:14:03.118] -> Consumo realizado, combustible: 4, energia: 5, desgaste: 4.
[2026-10-09T21:14:03.118] -> Recursos consumidos
[2026-10-09T21:14:03.119] -> Objetivo alcanzado y asistencia realizada
[2026-10-09T21:14:03.119] -> Misión evaluada: EXITOSA
[2026-10-09T21:14:03.120] -> Preparando salto...
[2026-10-09T21:14:03.120] -> Salto realizado, entrando en Warp...
[2026-10-09T21:14:03.121] -> Salto realizado
[2026-10-09T21:14:03.121] -> Salto terminado, la nave vuelve a estar disponible.
[2026-10-09T21:14:03.122] -> Mision cerrada: M-01 Intercepcion y asistencia - EXITOSA
```

## Cómo se arma el informe

`Mision.cerrar()` compara los recursos que guardó `preparar()` contra el estado
final de la nave:

```mermaid
flowchart TB
    Prep["preparar()<br/>recursosIniciales = snapshot de la nave"] --> Ejec["ejecutarAccion()<br/>consume los requisitos"]
    Ejec --> Cerrar["cerrar()"]
    Cerrar --> Calc["combConsumido = inicial - final<br/>enerConsumida = inicial - final<br/>desgGenerado = final - inicial"]
    Calc --> Inf["new InformeMision(...)"]

    Rech["rechazar(...)<br/>recursosIniciales queda en null"] --> Cerrar
    Cerrar -.->|"si recursosIniciales == null"| Zero["consumos = 0"]
    Zero --> Inf
```

Una misión rechazada **igual genera informe**: con consumos en 0, el estado
actual de la nave y el motivo en `observaciones`.

## Contratos

### `Bitacora`

- `registrar(descripcion)` — **PRE:** la descripción no puede ser nula ni vacía.
  **POST:** el evento queda registrado con su descripción y la fecha y hora del
  registro.
- `getEventos()` — devuelve la lista de registros.

### `RegitroBitacora`

- Inmutable: `tiempoActual` y `descripcion` son `final`.
- La hora se sella en el constructor con `LocalDateTime.now()`.
- `toString()` devuelve `[<tiempo>] <descripcion>`.

### `InformeMision`

- **INV:** `nombreMision`, `resultado` y `observaciones` nunca son `null`.
- **INV:** `combustibleConsumido >= 0`, `energiaConsumida >= 0`, `desgasteGenerado >= 0`.
- **INV:** `0 <= combustibleFinal, energiaFinal, desgasteFinal <= 100`.
- **INV:** es inmutable: ningún dato puede modificarse después de creado.
- Constructor — **PRE:** `nombreMision != null` y `resultado != null`; si no,
  lanza `IllegalArgumentException("El informe necesita misión y resultado")`.
- El informe **no imprime nada**: solo ofrece datos. La presentación es
  responsabilidad de `presentacion`.
