# 05 · Mutex e inversión de prioridad

[Índice semanal](README.md) · [Anterior](04-Semaforos-e-Interrupciones.md) · [Siguiente](06-Integracion-del-Monitor.md)

Un **mutex** protege un recurso compartido. La tarea que lo adquiere debe liberarlo al terminar. Si un sensor y una pantalla usan el mismo bus I2C, la protección debe abarcar la transacción completa que necesita mantenerse indivisible.

## Inversión de prioridad en un núcleo

| Paso | Situación |
|:---:|---|
| 1 | Pantalla, de prioridad baja, adquiere el mutex del bus. |
| 2 | Sensor, de prioridad alta, solicita el bus y queda bloqueado. |
| 3 | Registro, de prioridad media, queda listo y podría desplazar a pantalla. |
| 4 | Con herencia de prioridad, pantalla recibe temporalmente la prioridad de sensor y puede terminar la transacción antes que registro. |

Al liberar el único mutex que mantiene, pantalla recupera su prioridad original. La herencia reduce la interferencia de tareas intermedias, pero el sensor aún espera el tiempo restante de la transferencia.

Conviene preparar el texto del LCD antes de tomar el mutex y liberarlo al terminar el envío. Si se requieren dos recursos, adquirirlos siempre en el mismo orden ayuda a prevenir la espera circular. Un mutex no se usa desde una ISR.

---

**Referencias técnicas** · [FreeRTOS · Resource Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch08.md) · [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html)
