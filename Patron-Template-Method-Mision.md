# Patrón Template Method — Misiones

**Paquete:** `datos.Mision`

## Problema que resuelve

Las tres misiones del TP comparten el mismo ciclo: verificar que la nave pueda,
consumir recursos, hacer lo propio, evaluar el resultado y cerrar con informe.
Lo único distinto es **qué hace cada misión** y **cuándo considera que cumplió**.
Con **Template Method**, `Mision.realizar()` fija el orden de los pasos y las
subclases completan solo los dos huecos.

## Roles del patrón

| Rol en Template Method | Clase / método del proyecto |
|---|---|
| AbstractClass | `Mision` |
| Template method (`final`) | `Mision.realizar()` |
| Pasos invariantes (privados) | `preparar()`, `ejecutarAccion()`, `evaluar()`, `cerrar()` |
| Primitive operations (hooks) | `cumplirObjetivo()`, `cumplioObjetivo()` |
| Hooks auxiliares para las hijas | `registrarAccion(String)`, `naveOperativa()` |
| ConcreteClass | `MisionIntercepcion`, `MisionRecoleccion`, `MisionRetorno` |

## Diagrama de clases del patrón

```mermaid
classDiagram
    direction TB

    class Mision {
        <<abstract>>
        -String nombre
        -AsistenteDeComando asistenteDeComando
        -Requisitos requisitos
        -EtapaMision etapa
        -ResultadoMision resultado
        -Recursos recursosIniciales
        -String observaciones
        -InformeMision informe
        +realizar() void
        -preparar() boolean
        -ejecutarAccion() void
        -evaluar() void
        -cerrar() void
        -rechazar(String motivo) boolean
        #cumplirObjetivo() void
        #cumplioObjetivo() boolean
        #registrarAccion(String accion) void
        #naveOperativa() boolean
        +getInforme() InformeMision
        +getResultado() ResultadoMision
        +getEtapa() EtapaMision
    }
    note for Mision "ABSTRACT CLASS.<br/>realizar() es FINAL: las hijas no<br/>pueden alterar el orden del ciclo.<br/>Los 4 pasos son PRIVADOS: no se<br/>pueden invocar ni redefinir."

    class MisionIntercepcion {
        -boolean asistenciaCompletada
        #cumplirObjetivo() void
        #cumplioObjetivo() boolean
    }
    note for MisionIntercepcion "M-01 — Requisitos(4, 5, 4)<br/>Éxito: asistenciaCompletada"

    class MisionRecoleccion {
        -boolean elementoObtenido
        #cumplirObjetivo() void
        #cumplioObjetivo() boolean
    }
    note for MisionRecoleccion "M-02 — Requisitos(4, 5, 4)<br/>Éxito: elementoObtenido"

    class MisionRetorno {
        #cumplirObjetivo() void
        #cumplioObjetivo() boolean
    }
    note for MisionRetorno "M-03 — Requisitos(4, 0, 4)<br/>Sin estado propio.<br/>Éxito: naveOperativa()"

    class Requisitos {
        -int combustible
        -int energia
        -int desgaste
        +getCombustible() int
        +getEnergia() int
        +getDesgaste() int
    }
    note for Requisitos "Inmutable (campos final).<br/>INV: los tres valores >= 0"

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
    }
    note for InformeMision "Solo getters, sin setters."

    class AsistenteDeComando
    class EtapaMision {
        <<enumeration>>
        CREADA
        PREPARADA
        EJECUTADA
        EVALUADA
        CERRADA
    }
    class ResultadoMision {
        <<enumeration>>
        EXITOSA
        RECHAZADA
        FALLIDA
    }

    MisionIntercepcion --|> Mision
    MisionRecoleccion --|> Mision
    MisionRetorno --|> Mision
    Mision *-- "1" Requisitos : requisitos
    Mision *-- "0..1" InformeMision : informe
    Mision o-- "1" AsistenteDeComando : asistenteDeComando
    Mision ..> EtapaMision : etapa
    Mision ..> ResultadoMision : resultado
```

## El esqueleto del algoritmo

```java
public final void realizar() {
    if (preparar()) {
        ejecutarAccion();   // consume requisitos -> llama cumplirObjetivo()
        evaluar();          // llama cumplioObjetivo()
    }
    cerrar();               // siempre: genera el informe
}
```

```mermaid
flowchart TB
    Start(["realizar()"]) --> Prep["preparar()<br/><i>paso fijo</i>"]
    Prep --> Q{"¿quedó<br/>preparada?"}
    Q -- "no (RECHAZADA)" --> Cerrar
    Q -- "sí" --> Ejec["ejecutarAccion()<br/><i>paso fijo: consume requisitos</i>"]
    Ejec --> Hook1["cumplirObjetivo()<br/><b>HOOK abstracto</b>"]
    Hook1 --> Eval["evaluar()<br/><i>paso fijo</i>"]
    Eval --> Hook2["cumplioObjetivo()<br/><b>HOOK abstracto</b>"]
    Hook2 --> Cerrar["cerrar()<br/><i>paso fijo: salto + informe</i>"]
    Cerrar --> End(["etapa = CERRADA<br/>informe != null"])

    style Hook1 fill:#fde68a,stroke:#b45309,color:#1f2937
    style Hook2 fill:#fde68a,stroke:#b45309,color:#1f2937
```

## Ciclo de vida de la etapa

```mermaid
stateDiagram-v2
    direction LR
    [*] --> CREADA : constructor
    CREADA --> PREPARADA : preparar() == true
    PREPARADA --> EJECUTADA : ejecutarAccion()
    EJECUTADA --> EVALUADA : evaluar()
    EVALUADA --> CERRADA : cerrar()
    CREADA --> CERRADA : rechazada (cerrar())
    CERRADA --> [*]
```

Una misión **rechazada** salta de `CREADA` directo a `CERRADA`: igual se genera
informe, pero la nave **no fue modificada**.

## Secuencia completa de una misión exitosa

```mermaid
sequenceDiagram
    autonumber
    actor Main
    participant M as MisionIntercepcion
    participant T as Mision (template)
    participant A as AsistenteDeComando
    participant N as Nave
    participant B as Bitacora

    Main->>T: realizar()

    rect rgb(238, 242, 255)
    Note over T: preparar() — no consume nada
    T->>A: estaDisponible()
    A->>N: estaDisponible()
    N-->>A: true
    A-->>T: true
    T->>A: puedeConsumir(4, 5, 4)
    A-->>T: true
    T->>T: recursosIniciales = new Recursos(...)
    T->>A: registrar("Mision preparada")
    A->>B: registrar(...)
    Note over T: etapa = PREPARADA
    end

    rect rgb(240, 253, 244)
    Note over T: ejecutarAccion()
    T->>A: consumir(4, 5, 4)
    A->>N: consumir(4, 5, 4)
    A->>B: registrar("Consumo realizado...")
    T->>A: registrar("Recursos consumidos")
    T->>M: cumplirObjetivo()
    M->>T: registrarAccion("Objetivo alcanzado...")
    M->>M: asistenciaCompletada = true
    Note over T: etapa = EJECUTADA
    end

    rect rgb(255, 251, 235)
    Note over T: evaluar()
    T->>M: cumplioObjetivo()
    M-->>T: true
    Note over T: resultado = EXITOSA<br/>etapa = EVALUADA
    end

    rect rgb(253, 242, 248)
    Note over T: cerrar()
    T->>A: prepararSalto()
    A-->>T: true
    T->>A: saltar()
    A-->>T: true
    T->>A: terminarSalto()
    T->>T: informe = new InformeMision(...)
    Note over T: etapa = CERRADA
    T->>A: registrar("Mision cerrada: ...")
    end

    T-->>Main: (void)
    Main->>T: getInforme()
```

## Secuencia de una misión rechazada

```mermaid
sequenceDiagram
    autonumber
    actor Main
    participant T as Mision
    participant A as AsistenteDeComando
    participant N as Nave
    participant B as Bitacora

    Main->>T: realizar()
    T->>A: estaDisponible()
    A-->>T: true
    T->>A: puedeConsumir(4, 5, 4)
    A->>N: puedeConsumir(4, 5, 4)
    N-->>A: false
    A-->>T: false
    T->>T: rechazar("Recursos Insuficientes")
    Note over T: resultado = RECHAZADA<br/>observaciones = motivo<br/>recursosIniciales sigue en null
    T->>A: registrar("Mision rechazada: ...")
    A->>B: registrar(...)
    Note over T: preparar() devolvió false:<br/>NO se ejecuta ni se evalúa
    T->>T: cerrar() — informe con consumos en 0
    Note over N: La nave quedó intacta
```

## Contratos

### `Mision.realizar()` — el template method

- **PRE:** `etapa == CREADA` (una misión se realiza una sola vez).
- **POST:** `etapa == CERRADA`, `resultado != null` e `informe != null`, también
  cuando la misión es rechazada o falla. Si `resultado == RECHAZADA`, la nave no
  fue modificada.

### Pasos fijos (privados)

| Paso | PRE | POST |
|---|---|---|
| `preparar()` | `etapa == CREADA` | Si `true`: `etapa == PREPARADA`, `recursosIniciales != null`, nave intacta. Si `false`: `resultado == RECHAZADA`, `recursosIniciales == null`, nave intacta y motivo en `observaciones` + bitácora. |
| `ejecutarAccion()` | `etapa == PREPARADA` y la nave puede consumir | Recursos consumidos **una sola vez**, consumo y acción propia registrados, `etapa == EJECUTADA`. |
| `evaluar()` | `etapa == EJECUTADA` | `resultado == EXITOSA` o `FALLIDA` (nunca `RECHAZADA`), evaluación registrada, `etapa == EVALUADA`. |
| `cerrar()` | `resultado != null` | `informe != null` y `etapa == CERRADA`. Si el resultado era `EXITOSA`, la nave saltó y volvió a estar disponible; si el salto no pudo realizarse, `resultado == FALLIDA` con el motivo en `observaciones`. |

### Hooks que implementa cada subclase

| Hook | PRE | POST |
|---|---|---|
| `cumplirObjetivo()` | `etapa == PREPARADA` (se llama desde `ejecutarAccion()`) | La subclase registró su acción con `registrarAccion()`; no modifica la nave directamente. |
| `cumplioObjetivo()` | `etapa == EJECUTADA` | Devuelve `true` si y solo si se cumplió el objetivo; es una consulta. |

### Invariantes de `Mision`

- `nombre`, `asistenteDeComando`, `requisitos` y `observaciones` nunca son `null`.
- `etapa` nunca es `null` y avanza solo en el orden
  `CREADA -> PREPARADA -> EJECUTADA -> EVALUADA -> CERRADA`.
- `recursosIniciales != null` desde que `etapa >= PREPARADA`; si fue rechazada
  queda en `null`.
- `resultado != null` cuando `etapa` es `EVALUADA` o `CERRADA`.
- `informe != null` **si y solo si** `etapa == CERRADA`.
- Una misión `RECHAZADA` no modifica la nave; los requisitos se consumen una sola vez.
