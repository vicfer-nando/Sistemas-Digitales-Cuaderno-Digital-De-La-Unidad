# 03 · Concurrencia y paralelismo

[Índice semanal](README.md) · [Anterior](02-Contexto-y-Memoria.md) · [Siguiente](04-Planificacion-de-Hilos.md)

Dos tareas son **concurrentes** cuando progresan durante un mismo intervalo. El **paralelismo** aparece cuando ejecutan instrucciones simultáneamente en recursos de procesamiento distintos.

| Intervalo | Un núcleo | Dos núcleos disponibles |
|---|---|---|
| 0–2 ms | Adquisición | Adquisición y pantalla |
| 2–4 ms | Pantalla | Ambas han terminado |

El ejemplo supone dos trabajos independientes de 2 ms, disponibles desde el inicio y sin costes adicionales. Si la pantalla necesita la muestra que adquisición aún está calculando, esa dependencia obliga a esperar incluso con dos núcleos.

## Afinidad

En un ESP32 de doble núcleo, una tarea puede estar limitada a un núcleo o ser elegible para cualquiera de los dos. Si ambas están fijadas al mismo núcleo, se alternan allí aunque el otro esté libre.

Una variable compartida necesita protección incluso en un único núcleo. El planificador puede interrumpir a un hilo entre la lectura de un dato y la escritura de su nuevo valor.

---

**Referencia técnica** · [Espressif · Planificación multinúcleo](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html) · [Arpaci-Dusseau y Arpaci-Dusseau · Concurrency: An Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf)
