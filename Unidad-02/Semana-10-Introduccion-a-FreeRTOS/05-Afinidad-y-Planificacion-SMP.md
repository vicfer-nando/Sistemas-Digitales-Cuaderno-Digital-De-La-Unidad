# 05 · Afinidad y planificación multinúcleo

[Índice semanal](README.md) · [Anterior](04-Muestreo-Periodico.md) · [Siguiente](06-Analisis-de-Respuesta.md)

En el ESP32 clásico de dos núcleos, el planificador de ESP-IDF considera la prioridad, la afinidad y si la tarea ya se ejecuta en otro núcleo. Una misma tarea solo ocupa un núcleo en cada instante.

| Tarea lista | Prioridad | Núcleos permitidos |
|---|:---:|---|
| A · Control | 4 | 0 |
| B · Adquisición | 3 | 0 |
| C · Registro | 2 | 0 o 1 |

Si A ocupa el núcleo 0, el núcleo 1 puede ejecutar C. B tiene mayor prioridad que C, pero su afinidad la obliga a esperar a que quede disponible el núcleo 0.

## Decisión de diseño

`xTaskCreatePinnedToCore` permite indicar la afinidad. Con `tskNO_AFFINITY` una tarea puede ejecutarse en cualquiera de los núcleos disponibles. Fijarla a uno reduce las opciones del planificador.

Entre tareas de la misma prioridad, ESP-IDF aplica una rotación de mejor esfuerzo. La afinidad puede impedir un reparto idéntico de CPU. Además, dos tareas situadas en núcleos distintos todavía necesitan coordinar el uso de un mismo bus.

---

**Referencias técnicas** · [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html)
