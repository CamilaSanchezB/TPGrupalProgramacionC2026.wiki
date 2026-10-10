# Liquidación de haberes

**Clases:** `negocio.LiquidadorHaberes`, `datos.tripulantes.*`

`LiquidadorHaberes` arma el recibo de cada tripulante (datos, conceptos y
sueldo) y el total a pagar de una tripulación. Es el cliente principal del
[patrón Decorator](Patron-Decorator-Tripulantes.md).

## Cómo se forma un haber

```mermaid
flowchart LR
    Base["Remuneración por cargo<br/>(1000 / 600 / 400 / 200)"] --> Suma(("+"))
    Ant["Adicional por antigüedad<br/>remuneracion × % × años"] --> Suma
    Var["Conceptos variables del cargo<br/>(Consejero: 2 × consejos)"] --> Suma
    Dec["Subsidio por origen<br/>(Decorator: +30 / +20 / +18)"] --> Suma
    Suma --> Total["Sueldo del período (PG)"]

    style Dec fill:#ede9fe,stroke:#6d28d9,color:#1f2937
```

Cada aporte queda como un `ConceptoHaber` identificable, por eso el recibo
muestra el detalle línea por línea en lugar de un único total opaco.

## Diagrama de colaboración

```mermaid
classDiagram
    direction LR

    class LiquidadorHaberes {
        +liquidar(Tripulante t) String
        +calcularTotal(List ts) double
        +imprimirLiquidacion(Tripulante t) void
        +imprimirLiquidacion(List ts) void
        +imprimirLiquidacion(Nave n) void
    }
    note for LiquidadorHaberes "Tres sobrecargas de<br/>imprimirLiquidacion: uno,<br/>una lista, o toda la nave.<br/>calcularTotal NO reinicia<br/>el período."

    class Nave {
        <<abstract>>
        +getTripulantes() List
    }
    class TripulantesCollection
    class Tripulante {
        <<abstract>>
        +getCargo() String
        +getNombre() String
        +getOrigen() String
        +getAntiguedad() int
        +getConceptos() String
        +calcularSueldo() double
        +reiniciarPeriodo() void
    }
    class ConceptoHaber

    LiquidadorHaberes ..> Nave : imprimirLiquidacion(nave)
    LiquidadorHaberes ..> Tripulante : liquida
    Nave *-- TripulantesCollection
    TripulantesCollection o-- "*" Tripulante
    Tripulante ..> ConceptoHaber : produce
```

## Secuencia de `imprimirLiquidacion(Nave)`

```mermaid
sequenceDiagram
    autonumber
    actor Main
    participant L as LiquidadorHaberes
    participant N as Nave
    participant T as Tripulante (c/u)

    Main->>L: imprimirLiquidacion(miNave)
    L->>N: getTripulantes()
    N-->>L: vista de solo lectura

    loop por cada tripulante
        L->>T: calcularSueldo()
        T-->>L: sueldo
        Note over L: total += sueldo
        L->>L: imprimirLiquidacion(tripulante)
        L->>T: getCargo() / getNombre() / getOrigen() / getAntiguedad()
        L->>T: getConceptos()
        T-->>L: detalle línea por línea
        L->>T: calcularSueldo()
        T-->>L: sueldo
        L->>T: reiniciarPeriodo()
        Note over T: cierra el período<br/>(Consejero: consejos = 0)
    end

    Note over L: imprime "Total a pagar: ... PG"
```

### Detalle importante del orden

`liquidar(t)` arma el texto completo del recibo **antes** de llamar a
`reiniciarPeriodo()`. Si se reiniciara primero, el recibo mostraría 0 consejos y
un sueldo sin el adicional variable.

```java
String recibo = ... tripulante.getConceptos()
              + "Su sueldo es: " + tripulante.calcularSueldo() + " PG\n";
tripulante.reiniciarPeriodo();   // recién ahora se cierra el período
return recibo;
```

## Liquidar vs. consultar

| Quiero… | Método | ¿Modifica el estado? |
|---|---|---|
| El total a pagar, sin cerrar el período | `calcularTotal(lista)` | No |
| El recibo de un tripulante | `liquidar(t)` | **Sí**: cierra su período |
| Imprimir uno | `imprimirLiquidacion(t)` | **Sí** |
| Imprimir una lista | `imprimirLiquidacion(lista)` | **Sí**, para cada uno |
| Imprimir toda la nave | `imprimirLiquidacion(nave)` | **Sí**, para cada uno |

## Ejemplo de salida

Escenario de `Main.testLiquidacionHaberes()`: nave de combate (tripulación
mínima), el capitán pasa a tener 10 años de antigüedad y se decora como
`Vulcano`; se suma un `Terricola(Consejero)` con 5 años y 10 consejos.

```text
=== LIQUIDACION DE HABERES ===
Capitan Test capitan (Vulcano, 10 anios)
Remuneracion por cargo (Capitan): 1000.0 PG
Adicional por antiguedad (10 anios): 1000.0 PG
Subsidio por origen (Vulcano): 30.0 PG
Su sueldo es: 2030.0 PG

Alferez ALFEREZ (Sin origen asignado, 0 anios)
Remuneracion por cargo (Alferez): 200.0 PG
Su sueldo es: 200.0 PG

...

Consejero Test consejero (Terricola, 5 anios)
Remuneracion por cargo (Consejero): 600.0 PG
Adicional por antiguedad (5 anios): 150.0 PG
Adicional por consejos (10): 20.0 PG
Subsidio por origen (Terricola): 20.0 PG
Su sueldo es: 790.0 PG

Total a pagar: ... PG
```

Un tripulante sin decorar muestra `Sin origen asignado`: ese es el valor
centinela `Tripulante.SIN_ORIGEN`, y es justamente la condición que verifica el
constructor de `Decorator` para impedir dos orígenes sobre el mismo tripulante.

## Conceptos variables y cierre de período

Solo `Consejero` tiene hoy un concepto variable. El mecanismo es extensible:

1. El cargo guarda el acumulado del período (`cantidadConsejos`).
2. Redefine `getListaConceptos()` para agregar su línea **solo si** el acumulado
   es mayor que 0.
3. Redefine `reiniciarPeriodo()` para volverlo a 0.
4. `Decorator.reiniciarPeriodo()` delega en el envuelto, así que decorar no
   rompe el cierre de período.

```mermaid
sequenceDiagram
    autonumber
    participant L as LiquidadorHaberes
    participant T as Terricola
    participant C as Consejero

    L->>T: reiniciarPeriodo()
    T->>C: tripulante.reiniciarPeriodo()
    C->>C: cantidadConsejos = 0
```

Ver también los [contratos de `LiquidadorHaberes`](Contratos.md#liquidadorhaberes).
