# Semana 9 · Procesos e hilos en sistemas embebidos

[Índice de la unidad](../README.md) · [Semana anterior](../Semana-08-RTOS-y-Planificacion-de-Tareas/README.md) · [Fuentes](#fuentes)

La adquisición y la pantalla pueden avanzar al mismo tiempo y utilizar una misma medición. La organización de la memoria y las decisiones del planificador determinan qué datos observa cada hilo.

## Objetivos de aprendizaje

- Diferenciar los recursos de un proceso y de un hilo.
- Interpretar la ejecución concurrente en uno o dos núcleos.
- Detectar carreras de datos y delimitar una sección crítica.

## Apuntes de la semana

| N.º | Tema | Contenidos principales |
|:---:|---|---|
| 01 | [Procesos e hilos](01-Procesos-e-Hilos.md) | Espacio de direcciones, recursos y flujo de ejecución. |
| 02 | [Contexto y memoria de un hilo](02-Contexto-y-Memoria.md) | Pila, variables locales y objetos compartidos. |
| 03 | [Concurrencia y paralelismo](03-Concurrencia-y-Paralelismo.md) | Intercalado, núcleos y afinidad en el ESP32. |
| 04 | [Planificación de hilos](04-Planificacion-de-Hilos.md) | Turnos, bloqueo por entrada y salida y reanudación. |
| 05 | [Condiciones de carrera](05-Condiciones-de-Carrera.md) | Actualización perdida y acceso exclusivo. |
| 06 | [Datos compartidos en el ESP32](06-Datos-Compartidos-en-el-ESP32.md) | Lectura coherente, exclusión mutua y tiempo de bloqueo. |

## Fuentes

- [Arpaci-Dusseau y Arpaci-Dusseau · Concurrency: An Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf)
- [Linux · Hilos POSIX](https://man7.org/linux/man-pages/man7/pthreads.7.html)
- [Zephyr · Threads](https://docs.zephyrproject.org/latest/kernel/services/threads/index.html)
- [Espressif · Planificación multinúcleo](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html)
- [Zephyr · Scheduling](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html)
- [Zephyr · Mutexes](https://docs.zephyrproject.org/latest/kernel/services/synchronization/mutexes.html)
