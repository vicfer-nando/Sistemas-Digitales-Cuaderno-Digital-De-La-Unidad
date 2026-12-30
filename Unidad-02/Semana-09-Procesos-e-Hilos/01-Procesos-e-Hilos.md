# 01 · Procesos e hilos

[Índice semanal](README.md) · [Siguiente](02-Contexto-y-Memoria.md)

Un **programa** es un conjunto de instrucciones. Al ejecutarlo, el sistema operativo administra una instancia con sus recursos, denominada **proceso**. Un **hilo** (*thread*) es un flujo de ejecución dentro de ese proceso.

| Recurso | Procesos distintos | Hilos de un proceso |
|---|---|---|
| Espacio de direcciones | Normalmente separado | Compartido |
| Variables globales | Independientes por defecto | Comunes |
| Pila de ejecución | Una por hilo | Cada hilo conserva la suya |
| Registros y contador de programa | Propios de cada contexto de ejecución | Propios de cada hilo |

## Aplicación en un microcontrolador

En un computador, dos procesos pueden intercambiar mediciones mediante un canal de comunicación. En un firmware con un espacio de memoria común, dos tareas pueden acceder a la misma estructura directamente.

En ese caso, una tarea del RTOS se parece a un hilo. Crear otra tarea no garantiza una región de memoria aislada. El aislamiento disponible depende del microcontrolador, del sistema operativo y de su configuración.

---

**Referencia técnica** · [Arpaci-Dusseau y Arpaci-Dusseau · Concurrency: An Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf) · [Linux · Hilos POSIX](https://man7.org/linux/man-pages/man7/pthreads.7.html)
