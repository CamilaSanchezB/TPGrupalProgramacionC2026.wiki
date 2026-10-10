# Arquitectura

El proyecto se organiza en **tres paquetes, uno por capa**, bajo
`src/main/java/`:

```text
src/main/java/
├── presentacion/              # Main de consola (E1); Swing se agrega en E2
│   └── Main.java              # escenarios A, B, C, D + test de haberes
├── negocio/                   # servicios y reglas de coordinación
│   ├── AsistenteDeComando.java
│   └── LiquidadorHaberes.java
└── datos/                     # modelo de dominio y persistencia (JDBC en E2)
    ├── Recursos.java
    ├── Requisitos.java
    ├── OperacionRechazadaException.java
    ├── nave/                  # Nave + subclases + NaveFactory
    ├── tripulantes/           # Tripulante, cargos, Decorator por origen, colección
    ├── ClasesMotorWarp/       # MotorWarp + estados (State)
    ├── ClasesBitacora/        # Bitacora + RegitroBitacora
    └── Mision/                # Mision (Template Method) + subclases + informe
```

## Responsabilidad de cada capa

| Capa | Qué hace | Qué **no** hace |
|---|---|---|
| `presentacion` | Arma los escenarios, muestra resultados por consola. | No implementa reglas del dominio ni modifica recursos directamente. |
| `negocio` | Coordina: `AsistenteDeComando` es el único canal hacia la nave; `LiquidadorHaberes` arma los recibos. | No guarda estado del dominio (lo delega en `datos`). |
| `datos` | Modelo de dominio completo: nave, recursos, tripulación, motor, misiones, bitácora. En E2 concentra JDBC y DAO. | No imprime ni decide la interacción con el usuario. |

## Dirección de las llamadas

```mermaid
flowchart LR
    P["presentacion"] --> N["negocio"] --> D["datos"]
```

La dirección de las llamadas es `presentacion -> negocio -> datos`.

## Dónde vive cada patrón

Los patrones **no tienen paquete propio**: se implementan en las clases que
resuelven el comportamiento.

| Patrón | Paquete |
|---|---|
| State | `datos.ClasesMotorWarp` |
| Template Method | `datos.Mision` |
| Decorator | `datos.tripulantes` |
| Factory | `datos.nave` |

## Diagrama de paquetes

```mermaid
flowchart TB
    subgraph presentacion
        Main
    end
    subgraph negocio
        AsistenteDeComando
        LiquidadorHaberes
    end
    subgraph datos
        Recursos
        Requisitos
        OperacionRechazadaException
        subgraph nave
            Nave
            NaveFactory
        end
        subgraph tripulantes
            Tripulante
            Decorator
            TripulantesCollection
        end
        subgraph ClasesMotorWarp
            MotorWarp
            EstadoMotorBase
        end
        subgraph ClasesBitacora
            Bitacora
        end
        subgraph Mision_pkg["Mision"]
            Mision
            InformeMision
        end
    end

    Main --> AsistenteDeComando
    Main --> LiquidadorHaberes
    Main --> NaveFactory
    AsistenteDeComando --> Nave
    AsistenteDeComando --> Bitacora
    LiquidadorHaberes --> Tripulante
    NaveFactory --> Nave
    Nave --> Recursos
    Nave --> MotorWarp
    Nave --> TripulantesCollection
    MotorWarp --> EstadoMotorBase
    Mision --> Requisitos
    Mision --> InformeMision
    Mision --> AsistenteDeComando
    Decorator --> Tripulante
```

## Entorno técnico

- **Java**: release 8 (`maven.compiler.release`).
- **Build**: Maven (`pom.xml`, `groupId ar.edu.unmdp`, `artifactId star-trek-java`).
- **Encoding**: UTF-8.
- **Aserciones**: los contratos se verifican con `assert`, por lo que hay que
  ejecutar con `-ea`. Ver [Compilar y ejecutar](Compilar-y-Ejecutar.md).
