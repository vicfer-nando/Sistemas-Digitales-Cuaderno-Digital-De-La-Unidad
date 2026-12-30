# 02 · Creación de tareas en el ESP32

[Índice semanal](README.md) · [Anterior](01-Nucleo-de-FreeRTOS.md) · [Siguiente](03-Prioridades-y-Desalojo.md)

En ESP-IDF, `xTaskCreate` reserva los recursos de una tarea y la deja lista para ejecutarse. El ejemplo independiente usa Arduino-ESP32 y envía un mensaje aproximadamente cada segundo.

```cpp
#include <Arduino.h>

void informar(void *) {
  for (;;) {
    Serial.println("Monitor activo");
    vTaskDelay(pdMS_TO_TICKS(1000));
  }
}

void setup() {
  Serial.begin(115200);
  BaseType_t estado = xTaskCreate(informar, "Monitor", 3072,
                                  nullptr, 2, nullptr);
  if (estado != pdPASS) Serial.println("Sin memoria para Monitor");
}

void loop() {
  vTaskDelay(pdMS_TO_TICKS(1000));
}
```

| Argumento | Interpretación |
|---|---|
| `informar`, `"Monitor"` | Función de entrada y nombre para diagnóstico. |
| `3072` | Tamaño de pila en **bytes** en ESP-IDF. FreeRTOS estándar lo expresa en palabras. |
| Primer `nullptr` | La tarea no recibe datos iniciales. |
| `2` | Prioridad inicial. |
| Último `nullptr` | Se omite guardar el identificador de la tarea. |

La tarea puede empezar antes de que termine `setup()`. Por eso el puerto serie se inicializa antes de crearla. El tamaño de pila del ejemplo debe contrastarse con el consumo real de la aplicación.

---

**Referencias técnicas** · [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html) · [FreeRTOS · Task Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch04.md)
