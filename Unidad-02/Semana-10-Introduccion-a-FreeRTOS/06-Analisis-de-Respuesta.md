# 06 · Tiempo de respuesta y prioridad

[Índice semanal](README.md) · [Anterior](05-Afinidad-y-Planificacion-SMP.md)

Un sensor y una pantalla comparten núcleo. La pantalla necesita 12 ms de CPU cada 50 ms. El sensor necesita 2 ms cada 10 ms y debe completar cada lectura en 4 ms. Ambas tareas se activan en el instante cero.

## Sensor con prioridad superior

| Intervalo | Ejecución | Trabajo pendiente de pantalla |
|---|---|---:|
| 0–2 ms | Sensor | 12 ms |
| 2–10 ms | Pantalla | 4 ms |
| 10–12 ms | Sensor | 4 ms |
| 12–16 ms | Pantalla | 0 ms |

El sensor responde en 2 ms y la pantalla en 16 ms. Al invertir las prioridades, la primera lectura terminaría en el instante 14 ms. El sensor incumpliría su plazo por 10 ms.

La utilización de CPU en ambos casos es $U=2/10+12/50=0{,}44$. La diferencia está en el orden de ejecución. Este cálculo ideal excluye interrupciones externas, esperas de periféricos y cambios de contexto. En una placa se contrastaría registrando activación, inicio y fin de cada tarea.

---

**Referencias técnicas** · [FreeRTOS · Task Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch04.md) · [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html)
