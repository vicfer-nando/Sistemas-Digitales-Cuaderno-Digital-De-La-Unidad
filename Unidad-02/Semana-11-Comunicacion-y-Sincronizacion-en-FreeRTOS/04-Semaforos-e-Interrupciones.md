# 04 · Semáforos e interrupciones

[Índice semanal](README.md) · [Anterior](03-Capacidad-y-Sobrecarga.md) · [Siguiente](05-Mutex-e-Inversion-de-Prioridad.md)

Una interrupción puede avisar que terminó una conversión sin efectuar todo el procesamiento dentro de la rutina de servicio (ISR). Una tarea bloqueada espera ese aviso y procesa la lectura cuando el planificador le asigna CPU.

| Mecanismo | Qué conserva | Aplicación |
|---|---|---|
| Semáforo binario | Un aviso pendiente como máximo. | Indicar que existe trabajo pendiente. |
| Semáforo de conteo | Número de eventos hasta un máximo. | Contar pulsos pendientes de procesar. |
| Cola | Un dato por elemento disponible. | Conservar el valor asociado a cada evento. |

## Secuencia de atención

1. La tarea espera con `xSemaphoreTake` sobre un semáforo inicialmente vacío.
2. La ISR reconoce el evento del periférico y utiliza `xSemaphoreGiveFromISR`.
3. Si se desbloquea una tarea de mayor prioridad, la ISR solicita el cambio de contexto mediante el mecanismo del puerto.
4. La tarea recupera el dato y realiza el procesamiento.

Dos avisos consecutivos pueden fusionarse en un semáforo binario. Un semáforo de conteo conserva la cantidad, pero no recupera muestras que el periférico ya sobrescribió.

---

**Referencias técnicas** · [FreeRTOS · Interrupt Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch07.md) · [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html)
