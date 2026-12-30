# Semana 10 · Introducción a FreeRTOS y planificación en el ESP32

[Índice de la unidad](../README.md) · [Semana anterior](../Semana-09-Procesos-e-Hilos/README.md) · [Fuentes](#fuentes) · [Semana siguiente](../Semana-11-Comunicacion-y-Sincronizacion-en-FreeRTOS/README.md)

En un monitor de temperatura, la adquisición necesita un ritmo estable y la pantalla puede esperar. FreeRTOS permite asignar a cada tarea su período, prioridad y condición de espera.

## Objetivos de aprendizaje

- Interpretar los parámetros de creación de una tarea.
- Calcular el efecto de los retardos sobre el muestreo.
- Evaluar prioridades y afinidad con un cronograma de ejecución.

## Apuntes de la semana

| N.º | Tema | Contenidos principales |
|:---:|---|---|
| 01 | [El núcleo de FreeRTOS](01-Nucleo-de-FreeRTOS.md) | Tareas, planificador, interrupciones y tiempo del sistema. |
| 02 | [Creación de tareas en el ESP32](02-Creacion-de-Tareas.md) | Función, pila, parámetros, prioridad y resultado de creación. |
| 03 | [Prioridades y desalojo](03-Prioridades-y-Desalojo.md) | Tareas listas, bloqueo y riesgo de inanición. |
| 04 | [Muestreo periódico sin deriva acumulada](04-Muestreo-Periodico.md) | Retardo relativo, referencia temporal y vencimientos. |
| 05 | [Afinidad y planificación multinúcleo](05-Afinidad-y-Planificacion-SMP.md) | Elegibilidad, reparto de CPU y límites del paralelismo. |
| 06 | [Tiempo de respuesta y prioridad](06-Analisis-de-Respuesta.md) | Carga, interferencia, plazo y elección de prioridad. |

## Fuentes

- [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html)
- [FreeRTOS · Task Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch04.md)
