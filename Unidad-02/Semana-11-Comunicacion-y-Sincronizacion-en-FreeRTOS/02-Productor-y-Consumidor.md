# 02 · Productor y consumidor

[Índice semanal](README.md) · [Anterior](01-Colas-y-Mensajes.md) · [Siguiente](03-Capacidad-y-Sobrecarga.md)

El productor trabaja al ritmo del sensor. El consumidor se bloquea hasta que recibe una medición o vence su tiempo de espera. Los siguientes fragmentos comparten la cola `lecturas` y la estructura `Muestra` del tema anterior.

## Productor

```cpp
Muestra m = {static_cast<uint32_t>(millis()), leerDecimas()};
if (xQueueSend(lecturas, &m, 0) != pdPASS) {
  ++descartadas;
}
```

El tercer argumento vale cero. Si la cola está llena, la tarea registra la pérdida y continúa. `leerDecimas()` representa la adquisición y `descartadas` es un contador del productor.

## Consumidor

```cpp
Muestra recibida;
if (xQueueReceive(lecturas, &recibida, pdMS_TO_TICKS(250)) == pdPASS) {
  actualizarControl(recibida.temperaturaDecimas);
} else {
  indicarFaltaDeDatos();
}
```

Las dos funciones de control pertenecen a la aplicación. La espera de 250 ms termina antes si entra una muestra. Con un período de adquisición de 100 ms, el vencimiento permite detectar una interrupción del flujo. Para distinguir un dato antiguo de uno reciente se utiliza además la marca de tiempo.

---

**Referencias técnicas** · [FreeRTOS · Queue Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch05.md) · [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html)
