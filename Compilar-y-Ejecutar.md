# Compilar y ejecutar

## Requisitos

| Herramienta | Versión verificada en el entorno de desarrollo |
|---|---|
| JDK | 1.8.0_503 (el `pom.xml` fija `maven.compiler.release` en 8) |
| Maven | 3.9.16 |

Encoding del proyecto: **UTF-8** (`project.build.sourceEncoding`).

## Opción 1 — script incluido (Windows / PowerShell)

```powershell
.\compileExec.ps1
```

Compila y ejecuta `presentacion.Main` en un solo paso. El script corta la
ejecución si la compilación falla (`$ErrorActionPreference = "Stop"` y chequeo de
`$LASTEXITCODE`).

## Opción 2 — Maven a mano

```powershell
mvn compile
mvn exec:java "-Dexec.mainClass=presentacion.Main"
```

`exec:java` **no está declarado en el `pom.xml`**: Maven resuelve el plugin desde
el repositorio al invocarlo. Requiere conexión la primera vez.

## Opción 3 — `java` directo sobre las clases compiladas

Esta es la forma recomendada **cuando hay que verificar los contratos**, porque
permite pasar `-ea` sin rodeos:

```powershell
mvn compile
java -ea -cp target\classes presentacion.Main
```

En Git Bash:

```bash
mvn compile
java -ea -cp target/classes presentacion.Main
```

## Activar las aserciones (importante)

Buena parte de los [contratos](Contratos.md) se verifican con `assert`, y **la JVM
ignora las aserciones por defecto**. Sin `-ea`, las PRE internas de `Recursos`,
`Nave`, `TripulantesCollection`, `Mision` y `Decorator` no se chequean.

| Forma de ejecutar | Cómo activar `-ea` |
|---|---|
| `java -cp target/classes` | agregar `-ea` a la línea de comandos |
| `mvn exec:java` | `exec:java` corre en la JVM de Maven: exportar `MAVEN_OPTS=-ea` antes |
| IntelliJ IDEA | *Run → Edit Configurations → VM options:* `-ea` |

PowerShell:

```powershell
$env:MAVEN_OPTS = "-ea"
mvn exec:java "-Dexec.mainClass=presentacion.Main"
```

Git Bash:

```bash
MAVEN_OPTS=-ea mvn exec:java -Dexec.mainClass=presentacion.Main
```

### Qué cambia con `-ea`

| | Sin `-ea` | Con `-ea` |
|---|---|---|
| Validaciones de `AsistenteDeComando` | Funcionan (son `if` + excepción) | Funcionan |
| `IllegalArgumentException` de `Requisitos`, `NaveFactory`, `InformeMision` | Funcionan | Funcionan |
| PRE/INV internos (`assert`) | **No se chequean** | Lanzan `AssertionError` si se violan |

Un `AssertionError` indica un **error de programación** (alguien llamó una orden
sin consultar antes), no una condición esperable del dominio. Las condiciones
esperables se manejan con `OperacionRechazadaException` e `IllegalStateException`.

## Limpiar

```powershell
mvn clean
```

## Salida esperada

`Main` imprime, en orden: escenario A (las tres misiones con su informe y
bitácora), escenario B (misión rechazada), escenario C (motor warp), escenario D
(cargas rechazadas) y la liquidación de haberes. El detalle de cada uno está en
[Escenarios de prueba](Escenarios-de-Prueba.md).

## Estructura del build

```text
pom.xml                  groupId ar.edu.unmdp · artifactId star-trek-java · 1.0-SNAPSHOT
src/main/java/           fuentes (ver Arquitectura)
target/classes/          .class compilados (datos/, negocio/, presentacion/)
compileExec.ps1          compila + ejecuta
docs/                    UML, arquitectura y esta wiki
```

## Entrega 2 (previsto)

- `presentacion`: vistas y controladores Swing.
- `datos`: DAO y DTO sobre JDBC.

La dirección de dependencias no cambia: `presentacion -> negocio -> datos`.
