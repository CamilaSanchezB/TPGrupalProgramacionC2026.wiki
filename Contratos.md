# Contratos (PRE / POST / INV)

Los contratos del proyecto se documentan en Javadoc y se **verifican con
`assert`**, por lo que hay que ejecutar con la opción `-ea`
(ver [Compilar y ejecutar](Compilar-y-Ejecutar.md)).

## Convención del proyecto

| Marca | Significado |
|---|---|
| **PRE** | Lo que debe cumplir quien llama. Si no se cumple, el método **no garantiza nada**. |
| **POST** | Lo que garantiza el método si se cumplió la PRE. |
| **INV** | Lo que vale siempre en un objeto, antes y después de cada operación pública. |

### Consultar antes de ordenar

El proyecto sigue un estilo uniforme: **cada orden tiene su consulta previa** y
la consulta es la PRE de la orden.

| Consulta (no modifica) | Orden correspondiente |
|---|---|
| `puedeConsumir(c, e, d)` | `consumir(c, e, d)` |
| `puedeCargarCombustible(cant)` | `cargarCombustible(cant)` |
| `puedeCargarEnergia(cant)` | `cargarEnergia(cant)` |
| `estaDisponible()` | `prepararSalto()` |
| `requiereMantenimiento()` | `realizarMantenimiento()` |
| `existeTripulante(nombre)` | `editarTripulante(nombre, editado)` |

### Dos niveles de defensa

```mermaid
flowchart LR
    C["Cliente"] --> A["AsistenteDeComando<br/><b>valida y lanza</b><br/>OperacionRechazadaException"]
    A --> N["Nave / Recursos<br/><b>assert</b><br/>(contrato interno)"]
    style A fill:#dbeafe,stroke:#1d4ed8,color:#1f2937
    style N fill:#fef3c7,stroke:#b45309,color:#1f2937
```

- `AsistenteDeComando` es la **frontera**: valida con `if`, deja constancia en la
  bitácora y lanza `OperacionRechazadaException`. Funciona con o sin `-ea`.
- `Recursos`, `Nave`, `TripulantesCollection`, `Mision` validan con `assert`:
  son contratos internos que documentan que quien llama ya debió consultar.

## `Recursos`

- **INV:** `0 <= combustible <= 100`, `0 <= energia <= 100`, `0 <= desgaste <= 100`.

| Método | PRE | POST |
|---|---|---|
| `Recursos(c, e, d)` | los tres valores en `[0, 100]` | el objeto queda con esos valores |
| `cargarCombustible(c)` | `c > 0` y `combustible + c <= 100` | el combustible aumenta dentro de los límites |
| `cargarEnergia(e)` | `e > 0` y `energia + e <= 100` | la energía aumenta dentro de los límites |
| `consumir(c, e, d)` | `c, e, d >= 0` y `puedeConsumir(c, e, d)` | baja combustible y energía, sube desgaste (todo o nada) |
| `realizarMantenimiento()` | — | `desgaste == 0` |
| `puedeConsumir(c, e, d)` | — | consulta: `true` si los tres valores son `>= 0`, los pedidos no superan los actuales y `desgaste + d <= 100` |
| `puedeCargarCombustible(cant)` | — | consulta: `cant > 0` y la carga no supera `CAPACIDAD_MAXIMA` |
| `puedeCargarEnergia(cant)` | — | consulta: `cant > 0` y la carga no supera `CAPACIDAD_MAXIMA` |
| `requiereMantenimiento()` | — | consulta: `desgaste >= 80` |

## `Requisitos`

- **INV:** `combustible >= 0`, `energia >= 0`, `desgaste >= 0`.
- **INV:** es **inmutable**: sus valores no cambian después de creado (campos `final`).
- Constructor — **PRE:** ningún costo negativo. Si se viola, lanza
  `IllegalArgumentException` (validación real, no `assert`).

## `Nave`

- **INV:** `motorWarp`, `recursos` y `tripulantes` nunca son `null` (se asignan
  una sola vez, en el constructor).
- **INV:** `tripulantes` no contiene elementos `null` (lo garantiza `TripulantesCollection`).
- **INV:** los recursos respetan los invariantes de `Recursos` en todo momento.
- **INV:** el motor siempre está en exactamente uno de sus cuatro estados.
- **INV:** el estado interno solo se modifica a través de los métodos públicos de
  la nave; la tripulación se expone como **vista de solo lectura**.

| Método | PRE | POST |
|---|---|---|
| `Nave(c, e, d)` | los tres en `[0, 100]` | recursos con esos valores, motor en `Disponible`, tripulación mínima a bordo |
| `asignarTripulante(t)` | `t != null` | `t` queda al final; los anteriores no se alteran |
| `editarTripulante(nombre, editado)` | `nombre != null` y no vacío, `editado != null`, `existeTripulante(nombre)` | el primer tripulante con ese nombre queda reemplazado **en la misma posición** |
| `existeTripulante(nombre)` | `nombre != null` | consulta |
| `getTripulantes()` | — | vista de solo lectura en orden de asignación; agregar o quitar lanza `UnsupportedOperationException` |
| `getTripulantesPorCargo(cargo)` | `cargo != null` | **lista nueva** con los de ese cargo, en orden de asignación |

Las órdenes de recursos y de motor delegan en `Recursos` y `MotorWarp` y heredan
sus contratos.

## `MotorWarp` y los estados

Ver [Patrón State](Patron-State-MotorWarp.md#contratos) para la tabla completa de
transiciones.

- **INV:** `estadoActual != null`.
- Una transición inválida lanza `IllegalStateException`, **no cambia el estado**
  y **no toca los recursos**.

## `TripulantesCollection`

- **INV:** `tripulantes != null` (se asigna una sola vez, en el constructor).
- **INV:** no contiene elementos `null`.
- **INV:** la lista solo se modifica a través de `agregar` y `editar`; hacia
  afuera se expone como vista de solo lectura o como copia.

| Método | PRE | POST |
|---|---|---|
| `agregar(t)` | `t != null` | `t` queda al final; los anteriores no se alteran |
| `editar(nombre, editado)` | `nombre != null` y no vacío, `editado != null` | si lo encuentra, lo reemplaza en la misma posición; el resto no se altera |
| `existeTripulante(nombre)` | `nombre != null` | consulta |
| `getTripulantes()` | — | vista inmodificable, en orden de asignación |
| `getTripulantesPorCargo(cargo)` | `cargo != null` | lista nueva, comparando el cargo **sin distinguir mayúsculas** |
| `cantidad()` | — | consulta: `>= 0` |

## `Tripulante` y decoradores

Ver [Patrón Decorator](Patron-Decorator-Tripulantes.md#contratos) para el detalle.

- **INV:** `nombre != null` y no vacío; `antiguedad >= 0`; `remuneracion >= 0`;
  `porcentajeAntiguedad >= 0` y finito; `cargo != null`; `origen != null`.
- `Decorator` — **INV:** `tripulante != null`; **PRE del constructor:** el
  envuelto no tiene origen asignado.

## `ConceptoHaber`

- **INV:** `descripcion != null` y no vacía; `importe >= 0` y finito.

## `AsistenteDeComando`

- **INV:** `nave != null` y `bitacora != null` (se asignan una sola vez, en el
  constructor).
- **Regla general:** consulta antes de operar. Si una consulta da `false`,
  registra el rechazo y lanza `OperacionRechazadaException` **sin modificar la
  nave**.

| Método | PRE | POST |
|---|---|---|
| `AsistenteDeComando(nave, bitacora)` | ambos `!= null` | el asistente queda asociado a esa nave y esa bitácora |
| `consumir(c, e, d)` | `puedeConsumir(c, e, d)`; si no, `OperacionRechazadaException` | la nave consumió los recursos y quedó registrado |
| `cargarCombustible(cant)` | carga positiva que no supera la capacidad máxima | el combustible aumenta y queda registrado |
| `cargarEnergia(cant)` | carga positiva que no supera la capacidad máxima | la energía aumenta y queda registrado |
| `realizarMantenimiento()` | — | `desgaste == 0` y queda registrado |
| `prepararSalto()` / `saltar()` / `terminarSalto()` / `iniciarEnfriamiento()` / `estarDisponible()` | — | `true` si la transición se hizo; si fue inválida, registra el motivo y devuelve `false` sin efecto sobre la nave |
| `registrar(evento)` | `evento != null` y no vacío | el evento queda al final de la bitácora |

## `Mision`

Ver [Patrón Template Method](Patron-Template-Method-Mision.md#contratos) para los
contratos de cada paso y hook.

## `LiquidadorHaberes`

| Método | PRE | POST |
|---|---|---|
| `liquidar(t)` | `t != null` | devuelve el recibo (cargo, nombre, origen, antigüedad, conceptos y sueldo) **calculado antes** de reiniciar el período; el período del tripulante queda reiniciado |
| `calcularTotal(ts)` | `ts != null` y sin elementos `null` | suma de `calcularSueldo()` de todos (0 si está vacía); **no modifica nada** |
| `imprimirLiquidacion(t)` | `t != null` | imprime `liquidar(t)`; el período queda reiniciado |
| `imprimirLiquidacion(ts)` | `ts != null` y sin elementos `null` | imprime el recibo de cada uno, en orden, y el total; el período de cada uno queda reiniciado |
| `imprimirLiquidacion(nave)` | `nave != null` | imprime la liquidación de toda la tripulación de la nave |

**Efecto lateral a tener presente:** liquidar **cierra el período**. Si hay que
consultar el total sin modificar nada, usar `calcularTotal(...)`.

## `InformeMision`

- **INV:** `nombreMision`, `resultado` y `observaciones` nunca son `null`.
- **INV:** `combustibleConsumido >= 0`, `energiaConsumida >= 0`,
  `desgasteGenerado >= 0`.
- **INV:** `0 <= combustibleFinal, energiaFinal, desgasteFinal <= 100`.
- **INV:** es **inmutable**: solo getters, sin setters.
- Constructor — **PRE:** `nombreMision != null` y `resultado != null`; si no,
  `IllegalArgumentException`.

## `Bitacora`

- `registrar(descripcion)` — **PRE:** la descripción no puede ser nula ni vacía.
  **POST:** el evento queda registrado con su descripción y la fecha y hora del
  registro.

## Excepciones del proyecto

| Excepción | Quién la lanza | Cuándo |
|---|---|---|
| `OperacionRechazadaException` (runtime, propia) | `AsistenteDeComando` | Una orden no cumple su consulta previa. El motivo queda en la bitácora. |
| `IllegalStateException` | `EstadoMotorBase.rechazar(...)` | Transición de motor inválida. El asistente la captura y devuelve `false`. |
| `IllegalArgumentException` | `NaveFactory`, `Requisitos`, `InformeMision` | Tipo de nave desconocido, costos negativos, informe sin misión o resultado. |
| `UnsupportedOperationException` | Vista de `getTripulantes()` | Se intenta agregar o quitar sobre la lista de solo lectura. |
| `AssertionError` | `assert` de contratos internos | Se violó una PRE o un INV ejecutando con `-ea`. Indica un error de programación, no una condición esperable. |
