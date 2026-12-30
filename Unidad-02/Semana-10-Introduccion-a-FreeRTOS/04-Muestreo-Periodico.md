# 04 · Muestreo periódico sin deriva acumulada

[Índice semanal](README.md) · [Anterior](03-Prioridades-y-Desalojo.md) · [Siguiente](05-Afinidad-y-Planificacion-SMP.md)

Una adquisición que tarda 8 ms y luego espera 100 ms empieza la siguiente vuelta unos 108 ms después. El tiempo de trabajo se acumula en cada ciclo.

| Inicio previsto | Con retardo relativo de 100 ms | Con referencia periódica |
|---:|---:|---:|
| 0 ms | 0 ms | 0 ms |
| 100 ms | 108 ms | 100 ms |
| 200 ms | 216 ms | 200 ms |
| 300 ms | 324 ms | 300 ms |

El cálculo supone ejecución inmediata al despertar y tiempos representables en ticks.

## Referencia de 100 ms

Fragmento para una tarea de ESP-IDF con `xTaskDelayUntil` habilitada. La función `adquirir()` representa la lectura del sensor.

```cpp
TickType_t referencia = xTaskGetTickCount();
const TickType_t periodo = pdMS_TO_TICKS(100);
unsigned sinEspera = 0;
for (;;) {
  adquirir();
  if (xTaskDelayUntil(&referencia, periodo) == pdFALSE) {
    ++sinEspera;
  }
}
```

La función avanza la referencia por períodos. Si ya llegó el instante programado, retorna sin bloquearse. El contador registra esas vueltas. Para comprobar un plazo concreto también hace falta medir cuándo terminó la adquisición.

---

**Referencias técnicas** · [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html) · [FreeRTOS · Task Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch04.md)
