# 04 · Períodos, plazos y latencia

[Índice semanal](README.md) · [Anterior](03-Estados-y-Cambio-de-Contexto.md) · [Siguiente](05-Politicas-de-Planificacion.md)

Una tarea periódica puede activarse puntualmente y empezar a ejecutarse más tarde. La diferencia aparece cuando el núcleo atiende primero otra tarea.

| Símbolo | Magnitud | Ejemplo |
|:---:|---|---:|
| $T$ | Período entre activaciones | 10 ms |
| $C$ | Tiempo efectivo de CPU de esta instancia | 2 ms |
| $D$ | Plazo relativo desde la activación | 6 ms |
| $R$ | Tiempo desde la activación hasta el final | 5 ms |

## Cálculo de una respuesta

La tarea se activa en el instante 20 ms, empieza en 23 ms y termina en 25 ms, sin interrupciones durante su ejecución.

- **Latencia de inicio:** $23-20=3$ ms.
- **Respuesta:** $R=25-20=5$ ms.
- **Vencimiento absoluto:** $20+6=26$ ms.
- **Margen:** $D-R=1$ ms.

La instancia cumple su plazo porque termina antes de 26 ms. Para las siguientes activaciones se debe considerar la variación temporal (*jitter*). Si la siguiente empieza 1 ms después de activarse, las dos latencias de inicio difieren en 2 ms.

---

**Referencia técnica** · [FreeRTOS · RTOS Fundamentals](https://education.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals) · [Zephyr · Scheduling](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html)
