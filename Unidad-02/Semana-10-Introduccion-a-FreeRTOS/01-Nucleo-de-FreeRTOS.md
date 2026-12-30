# 01 · El núcleo de FreeRTOS

[Índice semanal](README.md) · [Siguiente](02-Creacion-de-Tareas.md)

Una **tarea** conserva su pila y el punto donde dejó de ejecutarse. El núcleo de FreeRTOS administra esas tareas y elige cuál ocupa cada procesador disponible. En Arduino-ESP32 el planificador ya está activo cuando empieza `setup()`.

| Componente | Función en un monitor de temperatura |
|---|---|
| Tarea de adquisición | Obtiene una muestra y espera el siguiente período. |
| Planificador | Selecciona la tarea lista de mayor prioridad que puede usar el núcleo. |
| Interrupción de reloj | Permite actualizar la cuenta de tiempo del sistema. |
| Tarea inactiva (*idle*) | Se ejecuta cuando no hay otro trabajo elegible de mayor prioridad. |

## Resolución del reloj

El *tick* es la unidad de tiempo que utilizan las esperas del núcleo. Con una frecuencia configurada de 100 Hz, un tick equivale a 10 ms. En esa configuración, `pdMS_TO_TICKS(50)` representa cinco ticks.

Una espera de cinco ticks vence en una frontera del reloj. El instante en que la tarea vuelve a ejecutar instrucciones también depende de la carga del procesador.

---

**Referencias técnicas** · [FreeRTOS · Task Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch04.md) · [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html)
