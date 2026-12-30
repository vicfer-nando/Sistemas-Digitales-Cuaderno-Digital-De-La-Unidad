# Semana 8 · Sistemas operativos de tiempo real y planificación de tareas

[Índice de la unidad](../README.md) · [Semana anterior](../Semana-07-Interfaces-Seriales-en-ESP32/README.md) · [Fuentes](#fuentes) · [Semana siguiente](../Semana-09-Procesos-e-Hilos/README.md)

En un controlador de temperatura, medir, activar una alarma y actualizar la pantalla tienen exigencias de tiempo distintas. Un sistema operativo de tiempo real (RTOS) permite organizar el trabajo según los eventos y los plazos de cada tarea.

## Objetivos de aprendizaje

- Distinguir período, tiempo de ejecución, respuesta y plazo.
- Reconocer las transiciones entre estados de una tarea.
- Reconstruir un cronograma y comprobar el cumplimiento de plazos.

## Apuntes de la semana

| N.º | Tema | Contenidos principales |
|:---:|---|---|
| 01 | [Sistemas de tiempo real](01-Sistemas-de-Tiempo-Real.md) | Plazos, determinismo y consecuencias de un retraso. |
| 02 | [Del bucle principal a las tareas](02-Del-Bucle-a-las-Tareas.md) | Ejecución secuencial, esperas y activación por eventos. |
| 03 | [Estados y cambio de contexto](03-Estados-y-Cambio-de-Contexto.md) | Disponibilidad de CPU, espera y reanudación. |
| 04 | [Períodos, plazos y latencia](04-Periodos-Plazos-y-Latencia.md) | Tiempo de CPU, espera, respuesta y margen. |
| 05 | [Políticas de planificación](05-Politicas-de-Planificacion.md) | Cooperación, expropiación y reparto de CPU. |
| 06 | [Cronograma de tareas periódicas](06-Cronograma-de-Tareas.md) | Carga de CPU y comprobación de vencimientos. |

## Fuentes

- [FreeRTOS · RTOS Fundamentals](https://education.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals)
- [Zephyr · Scheduling](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html)
- [Zephyr · Threads](https://docs.zephyrproject.org/latest/kernel/services/threads/index.html)
