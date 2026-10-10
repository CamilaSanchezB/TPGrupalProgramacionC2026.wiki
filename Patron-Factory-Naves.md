# Patrón Factory — Creación de naves

**Paquete:** `datos.nave`

## Problema que resuelve

Cada tipo de nave arranca con una dotación distinta de combustible y energía.
Si el cliente hiciera `new NaveCombate(80, 100, 0)` tendría que conocer esos
números, y un cambio en la configuración obligaría a tocar todos los llamadores.

`NaveFactory` concentra la decisión: el cliente pide un **tipo** y recibe una
`Nave` lista para operar, con su tripulación mínima a bordo.

```java
NaveFactory factory = new NaveFactory();
Nave miNave = factory.crearNave("combate");   // no se sabe ni se necesita la subclase
```

## Roles del patrón

| Rol | Clase del proyecto |
|---|---|
| Product (abstracto) | `Nave` |
| ConcreteProduct | `NaveExploradora`, `NaveCarguero`, `NaveCombate` |
| Factory | `NaveFactory` |
| Cliente | `Main`, y por extensión `AsistenteDeComando` |

Es la variante **Simple Factory**: una única clase con un método de creación
parametrizado, sin jerarquía de fábricas.

## Diagrama de clases del patrón

```mermaid
classDiagram
    direction TB

    class NaveFactory {
        +crearNave(String tipo) Nave
    }
    note for NaveFactory "FACTORY.<br/>Normaliza el tipo con toUpperCase().<br/>Tipo desconocido -> IllegalArgumentException.<br/>Único lugar que conoce los valores<br/>iniciales de cada tipo de nave."

    class Nave {
        <<abstract>>
        -MotorWarp motorWarp
        -Recursos recursos
        -TripulantesCollection tripulantes
        #Nave(int combustibleIni, int energiaIni, int desgaste)
    }
    note for Nave "PRODUCT.<br/>Constructor PROTECTED: nadie fuera<br/>del paquete puede instanciar naves.<br/>Arma motor, recursos y tripulación<br/>mínima (Capitan, Alferez,<br/>Consejero, Teniente)."

    class NaveExploradora {
        #NaveExploradora(int c, int e, int d)
    }
    note for NaveExploradora "Combustible 60 · Energía 80"
    class NaveCarguero {
        #NaveCarguero(int c, int e, int d)
    }
    note for NaveCarguero "Combustible 100 · Energía 60"
    class NaveCombate {
        #NaveCombate(int c, int e, int d)
    }
    note for NaveCombate "Combustible 80 · Energía 100"

    class MotorWarp
    class Recursos
    class TripulantesCollection

    NaveExploradora --|> Nave
    NaveCarguero --|> Nave
    NaveCombate --|> Nave

    NaveFactory ..> NaveExploradora : crea
    NaveFactory ..> NaveCarguero : crea
    NaveFactory ..> NaveCombate : crea
    NaveFactory ..> Nave : devuelve

    Nave *-- "1" MotorWarp
    Nave *-- "1" Recursos
    Nave *-- "1" TripulantesCollection
```

## Tabla de creación

| `tipo` (case-insensitive) | Subclase | Combustible | Energía | Desgaste |
|---|---|---|---|---|
| `"EXPLORADORA"` | `NaveExploradora` | 60 | 80 | 0 |
| `"CARGUERO"` | `NaveCarguero` | 100 | 60 | 0 |
| `"COMBATE"` | `NaveCombate` | 80 | 100 | 0 |
| cualquier otro | — | `IllegalArgumentException("Tipo de nave desconocido")` |

## Flujo de decisión

```mermaid
flowchart TB
    In(["crearNave(tipo)"]) --> Up["tipo = tipo.toUpperCase()"]
    Up --> Sw{"switch (tipo)"}
    Sw -- "EXPLORADORA" --> E["new NaveExploradora(60, 80, 0)"]
    Sw -- "CARGUERO" --> C["new NaveCarguero(100, 60, 0)"]
    Sw -- "COMBATE" --> B["new NaveCombate(80, 100, 0)"]
    Sw -- "default" --> X["throw IllegalArgumentException"]
    E --> Out(["Nave"])
    C --> Out
    B --> Out

    style X fill:#fee2e2,stroke:#b91c1c,color:#1f2937
```

## Secuencia: creación completa de una nave

```mermaid
sequenceDiagram
    autonumber
    actor Main
    participant F as NaveFactory
    participant NC as NaveCombate
    participant N as Nave (super)
    participant M as MotorWarp
    participant R as Recursos
    participant TC as TripulantesCollection

    Main->>F: crearNave("combate")
    F->>F: tipo.toUpperCase() -> "COMBATE"
    F->>NC: new NaveCombate(80, 100, 0)
    NC->>N: super(80, 100, 0)
    N->>M: new MotorWarp()
    Note over M: estadoActual = Disponible
    N->>R: new Recursos(80, 100, 0)
    Note over R: assert valores en [0, 100]
    N->>TC: new TripulantesCollection()
    N->>TC: agregar(new Capitan("CAPITAN"))
    N->>TC: agregar(new Alferez("ALFEREZ"))
    N->>TC: agregar(new Consejero("CONSEJERO"))
    N->>TC: agregar(new Teniente("TENIENTE"))
    NC-->>F: nave
    F-->>Main: Nave
    Note over Main: Main recibe una Nave:<br/>no conoce NaveCombate
```

## Contratos

### `NaveFactory.crearNave(String tipo)`

- **PRE:** `tipo != null` y, ignorando mayúsculas, es uno de `EXPLORADORA`,
  `CARGUERO` o `COMBATE`.
- **POST:** devuelve una `Nave` del tipo pedido, con sus valores iniciales de
  combustible y energía, desgaste 0, motor en `Disponible` y la tripulación
  mínima a bordo.
- **Excepción:** `IllegalArgumentException("Tipo de nave desconocido")` si el
  tipo no se reconoce.

### `Nave(int combustibleIni, int energiaIni, int desgaste)` — `protected`

- **PRE:** `0 <= combustibleIni <= 100`, `0 <= energiaIni <= 100` y
  `0 <= desgaste <= 100` (lo exige `Recursos`).
- **POST:** los recursos quedan con los valores indicados, el motor queda en
  `Disponible` y la tripulación queda con la tripulación mínima requerida
  (`Capitan`, `Alferez`, `Consejero`, `Teniente`, en ese orden).
