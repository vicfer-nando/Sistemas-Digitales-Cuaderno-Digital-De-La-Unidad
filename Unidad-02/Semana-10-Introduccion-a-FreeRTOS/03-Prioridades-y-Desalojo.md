# 03 · Prioridades y desalojo

[Índice semanal](README.md) · [Anterior](02-Creacion-de-Tareas.md) · [Siguiente](04-Muestreo-Periodico.md)

FreeRTOS asigna prioridades desde 0 hasta `configMAX_PRIORITIES - 1`. Un número mayor representa mayor prioridad. Con planificación apropiativa, una tarea recién desbloqueada puede desplazar a otra de menor prioridad.

## Un núcleo y tres tareas

| Tarea | Prioridad | Cuándo necesita CPU |
|---|:---:|---|
| Control | 3 | Al recibir una muestra. |
| Sensor | 2 | Cada 100 ms. |
| LCD | 1 | Al cambiar el valor visible. |

Mientras control espera, el sensor puede leer el ADC. Al entregar la muestra, despierta a control. Si ambas tareas comparten núcleo, control puede interrumpir al sensor incluso antes de que este complete su siguiente instrucción. Cuando control vuelve a bloquearse, el sensor continúa.

## Cesión voluntaria

Una tarea de prioridad 3 que llama continuamente a `taskYIELD()` sigue lista. Si es la única de esa prioridad, el planificador puede volver a elegirla. Para permitir que avance el sensor, control debe esperar de forma bloqueante a que haya datos.

---

**Referencias técnicas** · [FreeRTOS · Task Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch04.md) · [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html)
