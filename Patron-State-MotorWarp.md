# Patrón State — Motor Warp

**Paquete:** `datos.ClasesMotorWarp`

## Problema que resuelve

El motor warp solo acepta ciertas acciones según cómo esté. Resolverlo con un
`enum` y un `switch` obligaría a repetir la validación en cada método y a tocar
todos los `switch` cada vez que aparece un estado nuevo. Con **State**, el
estado es un objeto y **cada estado sabe qué transiciones acepta**; las demás las
rechaza por omisión.

## Roles del patrón

| Rol en State | Clase del proyecto |
|---|---|
| Context | `MotorWarp` |
| State (abstracto) | `EstadoMotorBase` |
| ConcreteState | `Disponible`, `PreparandoSalto`, `EnWarp`, `Enfriamiento` |
| Cliente | `Nave` (delega) → `AsistenteDeComando` (traduce la excepción) |

## Diagrama de clases del patrón

```mermaid
classDiagram
    direction LR

    class Nave {
        <<abstract>>
        -MotorWarp motorWarp
        +estaDisponible() boolean
        +prepararSalto() void
        +entrarEnWarp() void
        +iniciarEnfriamiento() void
        +estarDisponible() void
        +terminarSalto() void
    }
    note for Nave "Fachada: delega cada orden en MotorWarp.<br/>No conoce las clases de estado."

    class MotorWarp {
        -EstadoMotorBase estadoActual
        +MotorWarp()
        +setEstado(EstadoMotorBase nuevo) void
        +getEstadoActual() EstadoMotorBase
        +prepararSalto() void
        +entrarEnWarp() void
        +iniciarEnfriamiento() void
        +estarDisponible() void
        +terminarSalto() void
        +estaDisponible() boolean
    }
    note for MotorWarp "CONTEXT.<br/>INV: estadoActual != null<br/>Cada acción delega en estadoActual<br/>pasandose a si mismo (this)."

    class EstadoMotorBase {
        <<abstract>>
        #rechazar(String accion) void
        +prepararSalto(MotorWarp m) void
        +entrarEnWarp(MotorWarp m) void
        +terminarSalto(MotorWarp m) void
        +iniciarEnfriamiento(MotorWarp m) void
        +estarDisponible(MotorWarp m) void
        +getNombreEstado() String
        +estaDisponible() boolean
    }
    note for EstadoMotorBase "STATE.<br/>Implementación por defecto = rechazar().<br/>Cada estado concreto redefine<br/>SOLO las transiciones que acepta."

    class Disponible {
        +prepararSalto(MotorWarp m) void
        +getNombreEstado() String
        +estaDisponible() boolean
    }
    class PreparandoSalto {
        +entrarEnWarp(MotorWarp m) void
        +getNombreEstado() String
    }
    class EnWarp {
        +iniciarEnfriamiento(MotorWarp m) void
        +terminarSalto(MotorWarp m) void
        +getNombreEstado() String
    }
    class Enfriamiento {
        +estarDisponible(MotorWarp m) void
        +getNombreEstado() String
    }

    Nave *-- "1" MotorWarp : motorWarp
    MotorWarp *-- "1" EstadoMotorBase : estadoActual
    Disponible --|> EstadoMotorBase
    PreparandoSalto --|> EstadoMotorBase
    EnWarp --|> EstadoMotorBase
    Enfriamiento --|> EstadoMotorBase

    Disponible ..> PreparandoSalto : setEstado
    PreparandoSalto ..> EnWarp : setEstado
    EnWarp ..> Enfriamiento : setEstado
    EnWarp ..> Disponible : setEstado
    Enfriamiento ..> Disponible : setEstado
```

## Diagrama de estados (máquina de transiciones)

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Disponible : new MotorWarp()

    Disponible --> PreparandoSalto : prepararSalto()
    PreparandoSalto --> EnWarp : entrarEnWarp()
    EnWarp --> Enfriamiento : iniciarEnfriamiento()
    Enfriamiento --> Disponible : estarDisponible()
    EnWarp --> Disponible : terminarSalto()

    note right of Disponible
        Único estado donde
        estaDisponible() == true
    end note

    note right of EnWarp
        terminarSalto() es un atajo:
        existe mientras no se modele
        el paso del tiempo
    end note
```

Cualquier combinación que no aparezca en el diagrama es una **transición
inválida**: `EstadoMotorBase.rechazar(...)` lanza `IllegalStateException` con el
mensaje `"Transicion invalida: no se puede <accion> en estado <estado>"`, el
estado del motor **no cambia** y los recursos **tampoco**.

### Tabla de transiciones

Filas = estado actual, columnas = acción. ✔ = transiciona, ✘ = `IllegalStateException`.

| Estado \ Acción | `prepararSalto` | `entrarEnWarp` | `iniciarEnfriamiento` | `estarDisponible` | `terminarSalto` |
|---|---|---|---|---|---|
| **Disponible** | ✔ → PreparandoSalto | ✘ | ✘ | ✘ | ✘ |
| **PreparandoSalto** | ✘ | ✔ → EnWarp | ✘ | ✘ | ✘ |
| **EnWarp** | ✘ | ✘ | ✔ → Enfriamiento | ✘ | ✔ → Disponible |
| **Enfriamiento** | ✘ | ✘ | ✘ | ✔ → Disponible | ✘ |

## Secuencia: transición válida

```mermaid
sequenceDiagram
    autonumber
    actor Cliente
    participant A as AsistenteDeComando
    participant N as Nave
    participant M as MotorWarp
    participant D as Disponible
    participant P as PreparandoSalto

    Cliente->>A: prepararSalto()
    A->>N: prepararSalto()
    N->>M: prepararSalto()
    M->>D: prepararSalto(this)
    D->>M: setEstado(new PreparandoSalto())
    Note over M,P: estadoActual = PreparandoSalto
    M-->>A: (sin excepción)
    A->>A: registrar("Preparando salto...")
    A-->>Cliente: true
```

## Secuencia: transición inválida

```mermaid
sequenceDiagram
    autonumber
    actor Cliente
    participant A as AsistenteDeComando
    participant N as Nave
    participant M as MotorWarp
    participant D as Disponible

    Cliente->>A: saltar()
    A->>N: entrarEnWarp()
    N->>M: entrarEnWarp()
    M->>D: entrarEnWarp(this)
    Note over D: Disponible NO redefine entrarEnWarp,<br/>hereda la versión que rechaza
    D->>D: rechazar("entrar en warp")
    D--xM: IllegalStateException
    M--xA: IllegalStateException
    A->>A: registrar(e.getMessage())
    A-->>Cliente: false
    Note over N: El estado del motor y los<br/>recursos quedaron intactos
```

## Contratos

### `MotorWarp`

- **INV:** `estadoActual != null`.
- `MotorWarp()` — **POST:** el motor queda en `Disponible`.
- `setEstado(nuevoEstado)` — **PRE:** `nuevoEstado != null`. **POST:** actualiza
  el estado y mantiene el invariante. *Solo lo invocan los estados.*
- `prepararSalto()` / `entrarEnWarp()` / `iniciarEnfriamiento()` /
  `estarDisponible()` / `terminarSalto()` — **POST:** cambia de estado y mantiene
  el invariante, o lanza `IllegalStateException` sin cambiar nada.
- `estaDisponible()` — **POST:** consulta; `true` solo si el estado actual es
  `Disponible`.

### `EstadoMotorBase`

- Todas las transiciones tienen implementación por defecto: `rechazar(accion)`.
- `getNombreEstado()` es **abstracto**: cada estado concreto debe nombrarse.
- `estaDisponible()` devuelve `false` por defecto; solo `Disponible` lo redefine
  a `true`.
