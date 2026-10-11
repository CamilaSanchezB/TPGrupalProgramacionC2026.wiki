<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Liquidación de haberes</h1>
<p><strong>Clases:</strong> <code>negocio.LiquidadorHaberes</code>, <code>datos.tripulantes.*</code></p>
<p><code>LiquidadorHaberes</code> arma el recibo de cada tripulante (datos, conceptos y
sueldo) y el total a pagar de una tripulación. Es el cliente principal del
<a href="https://claude.ai/chat/Patron-Decorator-Tripulantes">patrón Decorator</a>.</p>
<h2>Cómo se forma un haber</h2>
<pre><code class="language-mermaid">flowchart LR
    Base["Remuneración por cargo&lt;br/&gt;(1000 / 600 / 400 / 200)"] --&gt; Suma(("+"))
    Ant["Adicional por antigüedad&lt;br/&gt;remuneracion × % × años"] --&gt; Suma
    Var["Conceptos variables del cargo&lt;br/&gt;(Consejero: 2 × consejos)"] --&gt; Suma
    Dec["Subsidio por origen&lt;br/&gt;(Decorator: +30 / +20 / +18)"] --&gt; Suma
    Suma --&gt; Total["Sueldo del período (PG)"]

    style Dec fill:#ede9fe,stroke:#6d28d9,color:#1f2937
</code></pre>
<p>Cada aporte queda como un <code>ConceptoHaber</code> identificable, por eso el recibo
muestra el detalle línea por línea en lugar de un único total opaco.</p>
<h2>Diagrama de colaboración</h2>
<pre><code class="language-mermaid">classDiagram
    direction LR

    class LiquidadorHaberes {
        +liquidar(Tripulante t) String
        +calcularTotal(List ts) double
        +imprimirLiquidacion(Tripulante t) void
        +imprimirLiquidacion(List ts) void
        +imprimirLiquidacion(Nave n) void
    }
    note for LiquidadorHaberes "Tres sobrecargas de&lt;br/&gt;imprimirLiquidacion: uno,&lt;br/&gt;una lista, o toda la nave.&lt;br/&gt;calcularTotal NO reinicia&lt;br/&gt;el período."

    class Nave {
        &lt;&lt;abstract&gt;&gt;
        +getTripulantes() List
    }
    class TripulantesCollection
    class Tripulante {
        &lt;&lt;abstract&gt;&gt;
        +getCargo() String
        +getNombre() String
        +getOrigen() String
        +getAntiguedad() int
        +getConceptos() String
        +calcularSueldo() double
        +reiniciarPeriodo() void
    }
    class ConceptoHaber

    LiquidadorHaberes ..&gt; Nave : imprimirLiquidacion(nave)
    LiquidadorHaberes ..&gt; Tripulante : liquida
    Nave *-- TripulantesCollection
    TripulantesCollection o-- "*" Tripulante
    Tripulante ..&gt; ConceptoHaber : produce
</code></pre>
<h2>Secuencia de <code>imprimirLiquidacion(Nave)</code></h2>
<pre><code class="language-mermaid">sequenceDiagram
    autonumber
    actor Main
    participant L as LiquidadorHaberes
    participant N as Nave
    participant T as Tripulante (c/u)

    Main-&gt;&gt;L: imprimirLiquidacion(miNave)
    L-&gt;&gt;N: getTripulantes()
    N--&gt;&gt;L: vista de solo lectura

    loop por cada tripulante
        L-&gt;&gt;T: calcularSueldo()
        T--&gt;&gt;L: sueldo
        Note over L: total += sueldo
        L-&gt;&gt;L: imprimirLiquidacion(tripulante)
        L-&gt;&gt;T: getCargo() / getNombre() / getOrigen() / getAntiguedad()
        L-&gt;&gt;T: getConceptos()
        T--&gt;&gt;L: detalle línea por línea
        L-&gt;&gt;T: calcularSueldo()
        T--&gt;&gt;L: sueldo
        L-&gt;&gt;T: reiniciarPeriodo()
        Note over T: cierra el período&lt;br/&gt;(Consejero: consejos = 0)
    end

    Note over L: imprime "Total a pagar: ... PG"
</code></pre>
<h3>Detalle importante del orden</h3>
<p><code>liquidar(t)</code> arma el texto completo del recibo <strong>antes</strong> de llamar a
<code>reiniciarPeriodo()</code>. Si se reiniciara primero, el recibo mostraría 0 consejos y
un sueldo sin el adicional variable.</p>
<pre><code class="language-java">String recibo = ... tripulante.getConceptos()
              + "Su sueldo es: " + tripulante.calcularSueldo() + " PG\n";
tripulante.reiniciarPeriodo();   // recién ahora se cierra el período
return recibo;
</code></pre>
<h2>Liquidar vs. consultar</h2>

Quiero… | Método | ¿Modifica el estado?
-- | -- | --
El total a pagar, sin cerrar el período | calcularTotal(lista) | No
El recibo de un tripulante | liquidar(t) | Sí: cierra su período
Imprimir uno | imprimirLiquidacion(t) | Sí
Imprimir una lista | imprimirLiquidacion(lista) | Sí, para cada uno
Imprimir toda la nave | imprimirLiquidacion(nave) | Sí, para cada uno


<h2>Ejemplo de salida</h2>
<p>Escenario de <code>Main.testLiquidacionHaberes()</code>: nave de combate (tripulación
mínima), el capitán pasa a tener 10 años de antigüedad y se decora como
<code>Vulcano</code>; se suma un <code>Terricola(Consejero)</code> con 5 años y 10 consejos.</p>
<pre><code class="language-text">=== LIQUIDACION DE HABERES ===
Capitan Test capitan (Vulcano, 10 anios)
Remuneracion por cargo (Capitan): 1000.0 PG
Adicional por antiguedad (10 anios): 2000.0 PG
Subsidio por origen (Vulcano): 30.0 PG
Su sueldo es: 3030.0 PG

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
</code></pre>
<p>Un tripulante sin decorar muestra <code>Sin origen asignado</code>: ese es el valor
centinela <code>Tripulante.SIN_ORIGEN</code>, y es justamente la condición que verifica el
constructor de <code>Decorator</code> para impedir dos orígenes sobre el mismo tripulante.</p>
<h2>Conceptos variables y cierre de período</h2>
<p>Solo <code>Consejero</code> tiene hoy un concepto variable. El mecanismo es extensible:</p>
<ol>
<li>El cargo guarda el acumulado del período (<code>cantidadConsejos</code>).</li>
<li>Redefine <code>getListaConceptos()</code> para agregar su línea <strong>solo si</strong> el acumulado
es mayor que 0.</li>
<li>Redefine <code>reiniciarPeriodo()</code> para volverlo a 0.</li>
<li><code>Decorator.reiniciarPeriodo()</code> delega en el envuelto, así que decorar no
rompe el cierre de período.</li>
</ol>
<pre><code class="language-mermaid">sequenceDiagram
    autonumber
    participant L as LiquidadorHaberes
    participant T as Terricola
    participant C as Consejero

    L-&gt;&gt;T: reiniciarPeriodo()
    T-&gt;&gt;C: tripulante.reiniciarPeriodo()
    C-&gt;&gt;C: cantidadConsejos = 0
</code></pre>
<p>Ver también los <a href="https://claude.ai/chat/Contratos#liquidadorhaberes">contratos de <code>LiquidadorHaberes</code></a>.</p></body></html><!--EndFragment-->
</body>
</html># Liquidación de haberes

**Clases:** `negocio.LiquidadorHaberes`, `datos.tripulantes.*`

`LiquidadorHaberes` arma el recibo de cada tripulante (datos, conceptos y
sueldo) y el total a pagar de una tripulación. Es el cliente principal del
[[patrón Decorator](https://claude.ai/chat/Patron-Decorator-Tripulantes)](Patron-Decorator-Tripulantes).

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
Adicional por antiguedad (10 anios): 2000.0 PG
Subsidio por origen (Vulcano): 30.0 PG
Su sueldo es: 3030.0 PG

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

Ver también los [contratos de `LiquidadorHaberes`](Contratos#liquidadorhaberes).