# 05 · Políticas de planificación

[Índice semanal](README.md) · [Anterior](04-Periodos-Plazos-y-Latencia.md) · [Siguiente](06-Cronograma-de-Tareas.md)

El **planificador** elige una tarea entre las que están listas. La política establece cuándo puede cambiar esa elección y cómo se resuelven los empates.

| Mecanismo | Decisión | Efecto |
|---|---|---|
| Cooperativo | La tarea actual cede el núcleo, se bloquea o termina. | Una operación extensa retrasa a las demás. |
| Apropiativo o expropiativo | Una tarea de mayor prioridad puede desplazar a la actual. | Una alarma urgente puede interrumpir el refresco. |
| Turnos rotatorios (*round robin*) | Las tareas elegibles de igual prioridad se alternan por intervalos. | Se reparte el tiempo entre tareas que siguen listas. |

## Prioridad y disponibilidad

Una alarma de alta prioridad que espera una medición permanece bloqueada. La pantalla puede ejecutarse mientras tanto. Cuando llega el dato, una política apropiativa permite atender primero la alarma.

Si la alarma consulta sin pausa una variable y nunca se bloquea, puede impedir que la tarea de menor prioridad que produce el dato llegue a ejecutarse. Esta falta prolongada de acceso a CPU se conoce como **inanición**.

---

**Referencia técnica** · [Zephyr · Scheduling](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html) · [FreeRTOS · RTOS Fundamentals](https://education.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals)
