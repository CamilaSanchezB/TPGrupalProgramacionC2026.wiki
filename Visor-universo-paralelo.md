## Visor del universo paralelo (concurrencia)

Simulación de un problema tipo productor-consumidor que se observa en tiempo real:
naves **generadoras** producen baterías y las depositan en una **plataforma de
carga** de capacidad limitada, y naves **consumidoras** las retiran. Solo una
nave puede operar sobre la plataforma a la vez.

### Cómo usarlo
1. Iniciar una misión: se abre la pantalla del tablero.
2. Apretar **"Abrir universo paralelo"** (barra superior del tablero).
3. En el visor, usar **"Agregar nave generadora"** y **"Agregar nave consumidora"**
   para sumar naves mientras la simulación corre.
4. Seguir los eventos en el log y las baterías en el panel central.

El visor es totalmente independiente de la misión, se puede abrir y cerrar en cualquier
momento sin afectar al juego principal.

### Cómo está resuelto
- **Productor-Consumidor con monitores de Java**: `synchronized`, `wait()` y
  `notifyAll()`, con las condiciones de guarda en bucles `while`.
- Cada nave es un hilo propio (`Runnable`), creado en tiempo de ejecución.
- La sincronización está encapsulada en `PlataformaDeCarga` (el monitor).
- **Observer**: el modelo avisa los eventos mediante la interfaz
  `ObservadorVisor`, que implementa la vista. La vista actualiza la pantalla con
  `SwingUtilities.invokeLater`, porque Swing no es thread-safe.
- **MVC**: `ControladorVisor` conecta los botones de la vista con el modelo
  (`UniversoParalelo`).

### Decisiones de diseño
- Capacidad de la plataforma esta fiajte en 5 baterías, se puede cambiar en UniversoParalelo.
- Los hilos repiten su ciclo de forma indefinida, hasta que se cierra el visor.
- Cada nave consume o produce una batería por ciclo, con tiempos aleatorios.
- Hay una pausa dentro del monitor para simular el uso exclusivo de la
  plataforma y que cada batería sea visible en pantalla.
- Los hilos son daemon y se detienen con `interrupt()` al cerrar el visor.