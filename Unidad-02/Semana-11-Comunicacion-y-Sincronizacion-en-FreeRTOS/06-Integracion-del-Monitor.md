# 06 · Integración de un monitor de temperatura

[Índice semanal](README.md) · [Anterior](05-Mutex-e-Inversion-de-Prioridad.md)

El ESP32 adquiere una muestra del LM35 cada 100 ms. La tarea de control decide el estado de la alarma y envía al LCD un resumen cada vez que procesa una lectura. La pantalla se refresca cada 500 ms.

| Etapa | Entrada | Salida |
|---|---|---|
| Adquisición | Voltaje calibrado en mV | Cola FIFO con temperatura y tiempo. |
| Control | Una muestra de la FIFO | Estado del actuador y copia para la pantalla. |
| Pantalla | Cola de longitud uno | Temperatura y estado en el LCD. |

## Recorrido de una muestra

Con una sensibilidad de 10 mV/°C, una salida de **285 mV** equivale a **28,5 °C**. La alarma se activa al alcanzar 28 °C, conserva su estado a 27 °C y se apaga al bajar a 26 °C o menos.

Si pantalla y control retiraran elementos de la misma FIFO, cada lectura llegaría a un solo consumidor. Por eso control publica una copia independiente mediante `xQueueOverwrite`. El LCD puede omitir cuatro actualizaciones intermedias sin que el control pierda esas lecturas.

Para evaluar el diseño se comparan el tiempo entre muestra y actuación, la antigüedad del dato mostrado y el número de envíos fallidos.

---

**Referencias técnicas** · [Texas Instruments · LM35](https://www.ti.com/lit/ds/symlink/lm35.pdf) · [FreeRTOS · Queue Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch05.md) · [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html) · [FreeRTOS · Resource Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch08.md)
