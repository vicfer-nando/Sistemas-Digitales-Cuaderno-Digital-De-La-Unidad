# 03 · Capacidad de la cola y sobrecarga

[Índice semanal](README.md) · [Anterior](02-Productor-y-Consumidor.md) · [Siguiente](04-Semaforos-e-Interrupciones.md)

Un sensor produce una lectura cada 20 ms, es decir, **50 muestras/s**. La pantalla consume una cada 100 ms, equivalente a **10 muestras/s**. Si cada actualización retira solo un elemento, la cola acumula unos 40 mensajes por segundo.

Una cola vacía de ocho posiciones podría llenarse en aproximadamente $8/40=0{,}2$ s. El instante exacto depende de la fase de ambas tareas.

| Necesidad | Estrategia | Consecuencia |
|---|---|---|
| Conservar todas las lecturas | Aumentar la capacidad de procesamiento o reducir la frecuencia de entrada. | El consumo sostenido debe alcanzar la producción. |
| Absorber una pausa breve | Reservar posiciones para las llegadas durante la pausa. | Solo cubre retrasos temporales. |
| Mostrar el valor actual | Usar `xQueueOverwrite` en una cola de longitud uno. | Una lectura pendiente puede ser reemplazada. |

## Diferencia entre visualizar y registrar

Un pico breve podría desaparecer antes de que el LCD lo muestre. Si importa detectar ese pico, la tarea de control debe examinarlo antes de sobrescribir el valor reservado para la pantalla.

---

**Referencias técnicas** · [FreeRTOS · Queue Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch05.md) · [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html)
