# 03 · Estados y cambio de contexto

[Índice semanal](README.md) · [Anterior](02-Del-Bucle-a-las-Tareas.md) · [Siguiente](04-Periodos-Plazos-y-Latencia.md)

En un único núcleo solo se ejecuta una tarea a la vez. Las demás pueden tener trabajo pendiente o estar a la espera de un evento.

| Estado conceptual | Situación | Transición habitual |
|---|---|---|
| Lista | Puede ejecutar instrucciones. | El planificador la selecciona. |
| En ejecución | Ocupa el núcleo. | Termina su turno, espera o es desplazada. |
| Bloqueada | Espera un dato o un instante. | Llega el dato o vence la espera. |
| Suspendida | Fue retirada explícitamente de la planificación. | Otra operación la reanuda. |

## Una lectura pendiente

La tarea de adquisición inicia una conversión y espera su finalización. Mientras tanto, la pantalla utiliza el núcleo. Al llegar el dato, adquisición vuelve a estar **lista**. El instante en que ejecuta depende de su prioridad y de la política del sistema.

Durante el **cambio de contexto**, el núcleo del sistema operativo guarda el punto de ejecución y los registros necesarios para continuar la tarea saliente. Después recupera el contexto de la tarea seleccionada. Este intercambio consume tiempo incluso si ambas tareas pertenecen al mismo programa.

---

**Referencia técnica** · [Zephyr · Threads](https://docs.zephyrproject.org/latest/kernel/services/threads/index.html) · [Zephyr · Scheduling](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html)
