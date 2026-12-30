# 06 · Cronograma de tareas periódicas

[Índice semanal](README.md) · [Anterior](05-Politicas-de-Planificacion.md)

Dos tareas comienzan en el instante cero sobre un solo núcleo. La adquisición tiene prioridad alta. Se supone planificación apropiativa, sin bloqueos ni coste de cambio de contexto, y plazos iguales a los períodos.

| Tarea | CPU por instancia | Período | Utilización |
|---|---:|---:|---:|
| A · Adquisición | 1 ms | 5 ms | 20 % |
| B · Pantalla | 6 ms | 10 ms | 60 % |

## Primeros 10 ms

| Intervalo | CPU | Motivo |
|---|---|---|
| 0–1 | A | Ambas están listas y A tiene prioridad. |
| 1–5 | B | Ejecuta 4 de sus 6 ms. |
| 5–6 | A | Se activa la segunda instancia de A. |
| 6–8 | B | Completa los 2 ms pendientes. |
| 8–10 | Libre | Ambas esperan su próxima activación. |

La ocupación es $U=1/5+6/10=0{,}8$. B necesita **6 ms de CPU**, pero su respuesta es de **8 ms**. Cumple el plazo de 10 ms con 2 ms de margen.

Si el plazo de B bajara a 7 ms, la utilización seguiría en 80 % y B llegaría tarde. La carga por sí sola no demuestra que se cumplan los plazos.

---

**Referencia técnica** · [FreeRTOS · RTOS Fundamentals](https://education.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals) · [Zephyr · Scheduling](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html)
