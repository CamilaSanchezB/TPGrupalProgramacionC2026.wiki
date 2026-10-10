# Escenarios de prueba

`presentacion.Main` ejecuta cuatro escenarios más un test de haberes, en este
orden:

```java
public static void main(String[] args) {
    escenarioA();               // las 3 misiones, camino feliz
    escenarioB();               // misión rechazada por falta de recursos
    escenarioC();               // secuencias válidas e inválidas del motor warp
    escenarioD();               // cargas de recursos rechazadas
    testLiquidacionHaberes();   // recibos con cargos y orígenes decorados
}
```

Cada escenario arma su propia `Bitacora` y su propia nave, así que son
independientes entre sí.

## Escenario A — las tres misiones

**Qué prueba:** el [Template Method](Patron-Template-Method-Mision.md) completo
sobre una `NaveCombate` (80 de combustible, 100 de energía), una misión por
iteración.

| Iteración | Misión | Requisitos | Resultado esperado |
|---|---|---|---|
| 1 | `MisionIntercepcion` | (4, 5, 4) | `EXITOSA`, etapa `CERRADA` |
| 2 | `MisionRecoleccion` | (4, 5, 4) | `EXITOSA`, etapa `CERRADA` |
| 3 | `MisionRetorno` | (4, 0, 4) | `EXITOSA` (desgaste final 4 < 80) |

Verifica además: recursos finales, todos los campos del `InformeMision` y la
bitácora completa.

```mermaid
flowchart LR
    F["NaveFactory<br/>crearNave(&quot;combate&quot;)"] --> A["AsistenteDeComando"]
    A --> M["mision.realizar()"]
    M --> R["getResultado() == EXITOSA<br/>getEtapa() == CERRADA"]
    M --> I["getInforme() != null"]
    M --> B["mostrarReporteBitacora()"]
```

## Escenario B — misión rechazada por recursos

**Qué prueba:** que una misión rechazada **no modifique la nave** y que el motivo
quede asentado.

1. Crea una `NaveExploradora` (60 de combustible, 80 de energía).
2. La vacía: `miNave.consumir(getCombustible(), getEnergia(), 0)`.
3. Lanza una `MisionIntercepcion`, que necesita (4, 5, 4).

Resultado esperado:

| Comprobación | Valor esperado |
|---|---|
| `mision.getResultado()` | `RECHAZADA` |
| `mision.getEtapa()` | `CERRADA` (salta `PREPARADA`…`EVALUADA`) |
| `informe.getObservaciones()` | `Recursos Insuficientes` |
| Recursos finales | combustible 0, energía 0, desgaste 0 — **sin cambios** |
| Bitácora | contiene `Mision rechazada: Recursos Insuficientes` |

Confirma que `preparar()` **no consume nada**: la verificación es previa al
consumo.

## Escenario C — motor warp

**Qué prueba:** el [patrón State](Patron-State-MotorWarp.md) sobre una
`NaveCombate`.

### Secuencia válida 1 — con enfriamiento

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Disponible
    Disponible --> PreparandoSalto : prepararSalto()
    PreparandoSalto --> EnWarp : saltar()
    EnWarp --> Enfriamiento : iniciarEnfriamiento()
    Enfriamiento --> Disponible : estarDisponible()
```

Las cuatro llamadas devuelven `true`.

### Secuencia válida 2 — sin enfriamiento (atajo)

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Disponible
    Disponible --> PreparandoSalto : prepararSalto()
    PreparandoSalto --> EnWarp : saltar()
    EnWarp --> Disponible : terminarSalto()
```

### Secuencia inválida

Se intenta `saltar()` con el motor en `Disponible`, sin haber preparado:

| Comprobación | Valor esperado |
|---|---|
| `asistente.saltar()` | `false` |
| Estado del motor | sigue en `Disponible` |
| Bitácora | contiene `Transicion invalida: no se puede entrar en warp en estado Disponible` |

Verifica las tres garantías del patrón: la acción se rechaza, el estado no
cambia y queda constancia.

## Escenario D — cargas de recursos rechazadas

**Qué prueba:** la validación de `AsistenteDeComando` y el invariante
"todo o nada", sobre una `NaveCarguero` (combustible 100 = tope).

| Paso | Acción | Resultado esperado |
|---|---|---|
| 1 | Mostrar estado inicial | combustible 100, energía 60, desgaste 0 |
| 2 | `cargarCombustible(50)` | `OperacionRechazadaException` — excedería `CAPACIDAD_MAXIMA` |
| 3 | `cargarCombustible(-10)` | `OperacionRechazadaException` — la carga debe ser positiva |
| 4 | Verificar invariante | combustible **sigue en 100** |
| 5 | Revisar bitácora | contiene los dos rechazos con su motivo |

Es el escenario que demuestra que el estado anterior se conserva ante una
operación rechazada.

## Test de liquidación de haberes

**Qué prueba:** la combinación de [Decorator](Patron-Decorator-Tripulantes.md) y
[liquidación](Liquidacion-de-Haberes.md).

1. `NaveCombate` con la tripulación mínima a bordo.
2. Toma el capitán con `getTripulantesPorCargo("CAPITAN")` — la búsqueda ignora
   mayúsculas.
3. Le pone 10 años de antigüedad y el nombre `Test capitan`.
4. Lo envuelve: `new Vulcano(capitan)`.
5. Lo reemplaza en la colección: `editarTripulante("Test capitan", capitan)` —
   funciona porque `Decorator.getNombre()` delega en el envuelto.
6. Agrega `new Terricola(new Consejero("Test consejero", 5, 10))`.
7. `liquidador.imprimirLiquidacion(miNave)`.

Verifica que el capitán decorado cobre 2030 PG (2000 del cargo con antigüedad
+ 30 del subsidio vulcano) y que el consejero terrícola muestre sus cuatro
conceptos por separado.

## Cobertura por subsistema

| Subsistema / patrón | A | B | C | D | Haberes |
|---|---|---|---|---|---|
| Factory | ✔ | ✔ | ✔ | ✔ | ✔ |
| State (motor warp) | ✔ | | ✔ | | |
| Template Method (misiones) | ✔ | ✔ | | | |
| Decorator (orígenes) | | | | | ✔ |
| Recursos y límites | ✔ | ✔ | | ✔ | |
| Rechazos y bitácora | | ✔ | ✔ | ✔ | |
| Informe de misión | ✔ | ✔ | | | |
| Liquidación | | | | | ✔ |
