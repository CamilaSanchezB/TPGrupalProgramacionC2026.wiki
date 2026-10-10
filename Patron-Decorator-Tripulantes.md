# Patrón Decorator — Origen del tripulante

**Paquete:** `datos.tripulantes`

## Problema que resuelve

Un tripulante tiene un **cargo** (Capitán, Teniente, Alférez, Consejero) y un
**origen** (Terrícola, Marciano, Vulcano). El origen agrega un subsidio al
haber. Si se modelara por herencia habría que escribir 4 × 3 = **12 clases**
(`CapitanVulcano`, `TenienteMarciano`, …) y toda combinación nueva multiplicaría
el problema.

Con **Decorator** el origen es un envoltorio: 4 cargos + 3 orígenes = **7
clases**, y cualquier combinación se arma en tiempo de ejecución.

```java
Tripulante capitan = new Vulcano(new Capitan("Spock", 10));
// sueldo = (1000 + 1000 * 0.10 * 10) + 30 = 2030
```

## Roles del patrón

| Rol en Decorator | Clase del proyecto |
|---|---|
| Component | `Tripulante` (abstracta) |
| ConcreteComponent | `Capitan`, `Teniente`, `Alferez`, `Consejero` |
| Decorator (abstracto) | `Decorator` |
| ConcreteDecorator | `Terricola`, `Marciano`, `Vulcano` |
| Cliente | `LiquidadorHaberes`, `TripulantesCollection` |

## Diagrama de clases del patrón

```mermaid
classDiagram
    direction TB

    class Tripulante {
        <<abstract>>
        #String nombre
        #String cargo
        #String origen
        #double remuneracion
        #double porcentajeAntiguedad
        #int antiguedad
        +getNombre() String
        +setNombre(String n) void
        +getCargo() String
        +getOrigen() String
        +getAntiguedad() int
        +setAntiguedad(int a) void
        +calcularSueldo() double
        +getListaConceptos() ArrayList
        +getConceptos() String
        +reiniciarPeriodo() void
    }
    note for Tripulante "COMPONENT.<br/>calcularSueldo() es abstracto.<br/>SIN_CARGO / SIN_ORIGEN son los<br/>valores centinela iniciales."

    class Capitan {
        +calcularSueldo() double
    }
    note for Capitan "1000 · 10% por año"
    class Teniente {
        +calcularSueldo() double
    }
    note for Teniente "400 · 3% por año"
    class Alferez {
        +calcularSueldo() double
    }
    note for Alferez "200 · 2% por año"
    class Consejero {
        -int cantidadConsejos
        -double importePorConsejo
        +getCantidadConsejos() int
        +setCantidadConsejos(int n) void
        +calcularSueldo() double
        +getListaConceptos() ArrayList
        +reiniciarPeriodo() void
    }
    note for Consejero "600 · 5% por año + 2 por consejo.<br/>Redefine reiniciarPeriodo():<br/>cantidadConsejos = 0"

    class Decorator {
        <<abstract>>
        #Tripulante tripulante
        +getNombre() String
        +setNombre(String n) void
        +getCargo() String
        +getAntiguedad() int
        +setAntiguedad(int a) void
        +reiniciarPeriodo() void
    }
    note for Decorator "DECORATOR.<br/>INV: tripulante != null<br/>Delega la identidad en el envuelto.<br/>PRE del constructor: el envuelto<br/>no puede tener origen asignado."

    class Terricola {
        +calcularSueldo() double
        +getListaConceptos() ArrayList
    }
    note for Terricola "+20"
    class Marciano {
        +calcularSueldo() double
        +getListaConceptos() ArrayList
    }
    note for Marciano "+18"
    class Vulcano {
        +calcularSueldo() double
        +getListaConceptos() ArrayList
    }
    note for Vulcano "+30"

    class ConceptoHaber {
        -String descripcion
        -double importe
        +getDescripcion() String
        +getImporte() double
        +toString() String
    }
    note for ConceptoHaber "Mantiene identificable el aporte<br/>de cada ítem de la liquidación.<br/>INV: importe >= 0 y finito"

    Capitan --|> Tripulante
    Teniente --|> Tripulante
    Alferez --|> Tripulante
    Consejero --|> Tripulante
    Decorator --|> Tripulante
    Decorator o-- "1" Tripulante : tripulante
    Terricola --|> Decorator
    Marciano --|> Decorator
    Vulcano --|> Decorator
    Tripulante ..> ConceptoHaber : produce
```

El punto clave del diagrama: `Decorator` **es un** `Tripulante` (herencia) y a la
vez **tiene un** `Tripulante` (composición). Eso permite envolver sin que el
cliente note la diferencia.

## Estructura en memoria de un tripulante decorado

```mermaid
flowchart LR
    subgraph obj["new Vulcano(new Capitan(&quot;Spock&quot;, 10))"]
        direction LR
        V["Vulcano<br/>origen = &quot;Vulcano&quot;<br/>+30"] -->|tripulante| C["Capitan<br/>nombre = &quot;Spock&quot;<br/>cargo = &quot;Capitan&quot;<br/>remuneracion = 1000<br/>porcentajeAntiguedad = 0.10<br/>antiguedad = 10"]
    end
    Cliente["LiquidadorHaberes"] -->|ve un Tripulante| V
```

## Secuencia: cálculo del sueldo de un tripulante decorado

```mermaid
sequenceDiagram
    autonumber
    participant L as LiquidadorHaberes
    participant V as Vulcano
    participant C as Capitan

    L->>V: calcularSueldo()
    V->>C: tripulante.calcularSueldo()
    C-->>V: 1000 + 1000*0.10*10 = 2000
    V-->>L: 2000 + 30 = 2030

    L->>V: getListaConceptos()
    V->>C: tripulante.getListaConceptos()
    C-->>V: ["Remuneracion por cargo (Capitan): 1000",<br/>"Adicional por antiguedad (10 anios): 1000"]
    V->>V: add("Subsidio por origen (Vulcano)", 30)
    V-->>L: lista con 3 conceptos
```

El recibo resultante:

```text
Capitan Spock (Vulcano, 10 anios)
Remuneracion por cargo (Capitan): 1000.0 PG
Adicional por antiguedad (10 anios): 1000.0 PG
Subsidio por origen (Vulcano): 30.0 PG
Su sueldo es: 2030.0 PG
```

## Secuencia: decorar un tripulante ya asignado a la nave

Tomado de `Main.testLiquidacionHaberes()`:

```mermaid
sequenceDiagram
    autonumber
    actor Main
    participant N as Nave
    participant TC as TripulantesCollection
    participant V as Vulcano
    participant C as Capitan

    Main->>N: getTripulantesPorCargo("CAPITAN")
    N->>TC: getTripulantesPorCargo("CAPITAN")
    TC-->>Main: [Capitan]
    Main->>C: setAntiguedad(10)
    Main->>C: setNombre("Test capitan")
    Main->>V: new Vulcano(capitan)
    Note over V: assert SIN_ORIGEN.equals(<br/>tripulante.getOrigen())
    Main->>N: editarTripulante("Test capitan", capitan)
    N->>TC: editar("Test capitan", vulcanoDecorado)
    Note over TC: El ListIterator reemplaza<br/>el elemento EN SU MISMA POSICIÓN
```

Como `Decorator.getNombre()` delega en el envuelto, el decorado sigue
respondiendo al mismo nombre y `editar(...)` lo encuentra.

## Contratos

### `Tripulante` (Component)

- **INV:** `nombre != null` y no vacío; `antiguedad >= 0`; `remuneracion >= 0`;
  `porcentajeAntiguedad >= 0` y finito; `cargo != null`; `origen != null`.
- `calcularSueldo()` — **abstracto**. **POST:** devuelve el sueldo (`>= 0`); no
  modifica nada.
- `getListaConceptos()` — **POST:** devuelve una **lista nueva** con la
  remuneración por cargo y, si `antiguedad > 0`, el adicional por antigüedad.
- `getConceptos()` — **POST:** el detalle de `getListaConceptos()`, un concepto
  por línea.
- `reiniciarPeriodo()` — **POST:** los conceptos variables del período vuelven a
  su valor inicial. Por defecto no hace nada.
- Constructor `protected Tripulante()` — reservado a los decoradores: no reciben
  los datos del tripulante, los delegan en el objeto que encapsulan.

### `Decorator`

- **INV:** `tripulante != null`; `origen != SIN_ORIGEN` (lo asigna cada decorador
  concreto).
- Constructor — **PRE:** `tripulante != null` **y** el tripulante **no** debe
  tener un origen ya asignado (`SIN_ORIGEN.equals(tripulante.getOrigen())`).
  **POST:** el decorador encapsula a `tripulante`.
- Delega en el envuelto: `getNombre`, `setNombre`, `getCargo`, `getAntiguedad`,
  `setAntiguedad`, `reiniciarPeriodo`.

### Decoradores concretos

| Clase | `calcularSueldo()` | Concepto que agrega |
|---|---|---|
| `Terricola` | envuelto + 20 | `Subsidio por origen (Terricola): 20` |
| `Marciano` | envuelto + 18 | `Subsidio por origen (Marciano): 18` |
| `Vulcano` | envuelto + 30 | `Subsidio por origen (Vulcano): 30` |

### `ConceptoHaber`

- **INV:** `descripcion != null` y no vacía; `importe >= 0` y finito.
