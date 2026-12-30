# 05 · Condiciones de carrera

[Índice semanal](README.md) · [Anterior](04-Planificacion-de-Hilos.md) · [Siguiente](06-Datos-Compartidos-en-el-ESP32.md)

Un contador registra las muestras recibidas por dos hilos. Incrementarlo requiere leer el valor, calcular el siguiente y guardarlo. Si estas operaciones se intercalan, puede perderse una actualización.

| Paso | Hilo A | Hilo B | Contador |
|:---:|---|---|---:|
| 1 | Lee 12 | — | 12 |
| 2 | — | Lee 12 | 12 |
| 3 | Calcula y guarda 13 | — | 13 |
| 4 | — | Calcula y guarda 13 | 13 |

El resultado esperado era **14**. Esta secuencia ilustra el problema lógico. En C++, una carrera sobre una variable ordinaria también implica comportamiento indefinido.

## Sección crítica

Para un contador independiente puede utilizarse un incremento atómico. Si la operación actualiza varios campos relacionados, un **mutex** permite que solo un hilo a la vez acceda a la sección protegida.

Todos los lectores y escritores deben seguir el mismo mecanismo. Declarar el contador como `volatile` no convierte el incremento en una operación atómica.

---

**Referencia técnica** · [Arpaci-Dusseau y Arpaci-Dusseau · Concurrency: An Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf) · [Zephyr · Mutexes](https://docs.zephyrproject.org/latest/kernel/services/synchronization/mutexes.html)
