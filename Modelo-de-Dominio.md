# Modelo de dominio

Diagrama de clases completo, con atributos y operaciones públicas relevantes.
Para los diagramas focalizados de cada patrón ver las páginas
[State](Patron-State-MotorWarp.md), [Template Method](Patron-Template-Method-Mision.md),
[Decorator](Patron-Decorator-Tripulantes.md) y [Factory](Patron-Factory-Naves.md).

## Diagrama general

```mermaid
classDiagram
    direction TB

    class Nave {
        <<abstract>>
        -MotorWarp motorWarp
        -Recursos recursos
        -TripulantesCollection tripulantes
        +asignarTripulante(Tripulante t) void
        +editarTripulante(String nombre, Tripulante editado) void
        +existeTripulante(String nombre) boolean
        +getTripulantes() List
        +getTripulantesPorCargo(String cargo) List
        +estaDisponible() boolean
        +prepararSalto() void
        +entrarEnWarp() void
        +iniciarEnfriamiento() void
        +estarDisponible() void
        +terminarSalto() void
        +getCombustible() int
        +getEnergia() int
        +getDesgaste() int
        +requiereMantenimiento() boolean
        +puedeConsumir(int c, int e, int d) boolean
        +consumir(int c, int e, int d) void
        +cargarCombustible(int cant) void
        +cargarEnergia(int cant) void
        +realizarMantenimiento() void
    }

    class NaveExploradora
    class NaveCarguero
    class NaveCombate
    class NaveFactory {
        +crearNave(String tipo) Nave
    }

    class Recursos {
        -int combustible
        -int energia
        -int desgaste
        +puedeConsumir(int c, int e, int d) boolean
        +consumir(int c, int e, int d) void
        +puedeCargarCombustible(int cant) boolean
        +cargarCombustible(int cant) void
        +puedeCargarEnergia(int cant) boolean
        +cargarEnergia(int cant) void
        +requiereMantenimiento() boolean
        +realizarMantenimiento() void
    }

    class MotorWarp {
        -EstadoMotorBase estadoActual
        +setEstado(EstadoMotorBase nuevo) void
        +getEstadoActual() EstadoMotorBase
        +prepararSalto() void
        +entrarEnWarp() void
        +iniciarEnfriamiento() void
        +estarDisponible() void
        +terminarSalto() void
        +estaDisponible() boolean
    }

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
    class Disponible
    class PreparandoSalto
    class EnWarp
    class Enfriamiento

    class TripulantesCollection {
        -List tripulantes
        +agregar(Tripulante t) void
        +editar(String nombre, Tripulante editado) void
        +existeTripulante(String nombre) boolean
        +getTripulantes() List
        +getTripulantesPorCargo(String cargo) List
        +cantidad() int
    }

    class Tripulante {
        <<abstract>>
        #String nombre
        #String cargo
        #String origen
        #double remuneracion
        #double porcentajeAntiguedad
        #int antiguedad
        +calcularSueldo() double
        +getListaConceptos() ArrayList
        +getConceptos() String
        +reiniciarPeriodo() void
    }
    class Capitan
    class Teniente
    class Alferez
    class Consejero {
        -int cantidadConsejos
        -double importePorConsejo
        +getCantidadConsejos() int
        +setCantidadConsejos(int n) void
    }
    class Decorator {
        <<abstract>>
        #Tripulante tripulante
    }
    class Terricola
    class Marciano
    class Vulcano

    class ConceptoHaber {
        -String descripcion
        -double importe
        +getDescripcion() String
        +getImporte() double
    }

    class AsistenteDeComando {
        -Nave nave
        -Bitacora bitacora
        +estaDisponible() boolean
        +puedeConsumir(int c, int e, int d) boolean
        +consumir(int c, int e, int d) void
        +cargarCombustible(int cant) void
        +cargarEnergia(int cant) void
        +realizarMantenimiento() void
        +prepararSalto() boolean
        +saltar() boolean
        +terminarSalto() boolean
        +iniciarEnfriamiento() boolean
        +estarDisponible() boolean
        +registrar(String evento) void
        +mostrarReporteBitacora() void
        +getBitacora() Bitacora
    }

    class LiquidadorHaberes {
        +liquidar(Tripulante t) String
        +calcularTotal(List ts) double
        +imprimirLiquidacion(Tripulante t) void
        +imprimirLiquidacion(List ts) void
        +imprimirLiquidacion(Nave n) void
    }

    class Bitacora {
        -ArrayList eventos
        +registrar(String descripcion) void
        +getEventos() ArrayList
    }
    class RegitroBitacora {
        -LocalDateTime tiempoActual
        -String descripcion
    }

    class Mision {
        <<abstract>>
        -String nombre
        -AsistenteDeComando asistenteDeComando
        -Requisitos requisitos
        -EtapaMision etapa
        -ResultadoMision resultado
        -Recursos recursosIniciales
        -InformeMision informe
        +realizar() void
        #cumplirObjetivo() void
        #cumplioObjetivo() boolean
        #registrarAccion(String a) void
        #naveOperativa() boolean
        +getInforme() InformeMision
        +getResultado() ResultadoMision
        +getEtapa() EtapaMision
    }
    class MisionIntercepcion
    class MisionRecoleccion
    class MisionRetorno

    class Requisitos {
        -int combustible
        -int energia
        -int desgaste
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
    }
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
    class OperacionRechazadaException {
        <<RuntimeException>>
    }

    NaveExploradora --|> Nave
    NaveCarguero --|> Nave
    NaveCombate --|> Nave
    NaveFactory ..> NaveExploradora : crea
    NaveFactory ..> NaveCarguero : crea
    NaveFactory ..> NaveCombate : crea

    Nave *-- "1" MotorWarp
    Nave *-- "1" Recursos
    Nave *-- "1" TripulantesCollection
    MotorWarp *-- "1" EstadoMotorBase : estadoActual
    Disponible --|> EstadoMotorBase
    PreparandoSalto --|> EstadoMotorBase
    EnWarp --|> EstadoMotorBase
    Enfriamiento --|> EstadoMotorBase

    TripulantesCollection o-- "*" Tripulante
    Capitan --|> Tripulante
    Teniente --|> Tripulante
    Alferez --|> Tripulante
    Consejero --|> Tripulante
    Decorator --|> Tripulante
    Decorator o-- "1" Tripulante : envuelve
    Terricola --|> Decorator
    Marciano --|> Decorator
    Vulcano --|> Decorator
    Tripulante ..> ConceptoHaber : produce

    AsistenteDeComando o-- "1" Nave
    AsistenteDeComando o-- "1" Bitacora
    AsistenteDeComando ..> OperacionRechazadaException : lanza
    Bitacora *-- "*" RegitroBitacora
    LiquidadorHaberes ..> Tripulante : liquida
    LiquidadorHaberes ..> Nave : liquida tripulacion

    MisionIntercepcion --|> Mision
    MisionRecoleccion --|> Mision
    MisionRetorno --|> Mision
    Mision o-- "1" AsistenteDeComando
    Mision *-- "1" Requisitos
    Mision *-- "0..1" InformeMision
    Mision *-- "0..1" Recursos : recursosIniciales
    Mision ..> EtapaMision
    Mision ..> ResultadoMision
    InformeMision o-- "1" Bitacora
```

## Valores del dominio

### Recursos (constantes de `Recursos`)

| Constante | Valor | Significado |
|---|---|---|
| `CAPACIDAD_MAXIMA` | 100 | Techo de combustible y de energía. |
| `DESGASTE_MAXIMO` | 100 | Techo de desgaste. |
| `UMBRAL_MANTENIMIENTO` | 80 | A partir de este desgaste, `requiereMantenimiento()` devuelve `true`. |

### Naves (valores iniciales que asigna `NaveFactory`)

| Tipo | Combustible | Energía | Desgaste |
|---|---|---|---|
| `EXPLORADORA` | 60 | 80 | 0 |
| `CARGUERO` | 100 | 60 | 0 |
| `COMBATE` | 80 | 100 | 0 |

Toda nave nace con la **tripulación mínima**, en este orden: `Capitan`,
`Alferez`, `Consejero`, `Teniente`.

### Cargos (remuneración base y porcentaje por año de antigüedad)

| Cargo | Remuneración | % antigüedad | Extra |
|---|---|---|---|
| `Capitan` | 1000 | 0,10 | — |
| `Consejero` | 600 | 0,05 | 2 PG por consejo |
| `Teniente` | 400 | 0,03 | — |
| `Alferez` | 200 | 0,02 | — |

Fórmula base, igual en los cuatro cargos:

```text
sueldo = remuneracion + remuneracion * porcentajeAntiguedad * antiguedad
```

### Orígenes (subsidio que agrega el decorador)

| Origen | Subsidio |
|---|---|
| `Vulcano` | +30 |
| `Terricola` | +20 |
| `Marciano` | +18 |

### Misiones (requisitos que consumen)

| Misión | Combustible | Energía | Desgaste | Condición de éxito |
|---|---|---|---|---|
| `M-01 Intercepcion y asistencia` | 4 | 5 | 4 | Asistencia completada. |
| `M-02 Recoleccion` | 4 | 5 | 4 | Elemento obtenido. |
| `M-03 Retorno seguro` | 4 | 0 | 4 | Nave operativa (desgaste < 80). |
