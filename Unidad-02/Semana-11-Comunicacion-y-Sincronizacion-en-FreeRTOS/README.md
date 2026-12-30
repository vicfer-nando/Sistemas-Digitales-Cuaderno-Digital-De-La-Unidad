# Semana 11 · Comunicación y sincronización entre tareas con FreeRTOS

[Índice de la unidad](../README.md) · [Semana anterior](../Semana-10-Introduccion-a-FreeRTOS/README.md) · [Fuentes](#fuentes)

El sensor produce datos más rápido de lo que la pantalla puede mostrarlos. El diseño del canal de comunicación depende de si interesa conservar cada muestra, conocer el valor más reciente o avisar de un evento.

## Objetivos de aprendizaje

- Dimensionar una cola según el ritmo de producción y consumo.
- Distinguir el envío de datos, la señalización y el acceso exclusivo.
- Integrar adquisición, control y visualización sin bloquear el muestreo por el refresco de pantalla.

## Apuntes de la semana

| N.º | Tema | Contenidos principales |
|:---:|---|---|
| 01 | [Colas y estructura de los mensajes](01-Colas-y-Mensajes.md) | Copia de datos, capacidad y operaciones FIFO. |
| 02 | [Productor y consumidor](02-Productor-y-Consumidor.md) | Envío de muestras, espera de datos y control de errores. |
| 03 | [Capacidad de la cola y sobrecarga](03-Capacidad-y-Sobrecarga.md) | Acumulación de mensajes, pérdidas y último valor. |
| 04 | [Semáforos e interrupciones](04-Semaforos-e-Interrupciones.md) | Eventos binarios, conteo y procesamiento diferido. |
| 05 | [Mutex e inversión de prioridad](05-Mutex-e-Inversion-de-Prioridad.md) | Propiedad de recursos, herencia y prevención de bloqueos. |
| 06 | [Integración de un monitor de temperatura](06-Integracion-del-Monitor.md) | LM35, control con histéresis, colas y LCD por I2C. |

## Fuentes

- [Texas Instruments · LM35](https://www.ti.com/lit/ds/symlink/lm35.pdf)
- [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html)
- [FreeRTOS · Queue Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch05.md)
- [FreeRTOS · Interrupt Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch07.md)
- [FreeRTOS · Resource Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch08.md)
