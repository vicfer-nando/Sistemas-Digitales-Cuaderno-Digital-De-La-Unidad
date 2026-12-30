# 01 · Colas y estructura de los mensajes

[Índice semanal](README.md) · [Siguiente](02-Productor-y-Consumidor.md)

Una **cola** almacena elementos de tamaño fijo. Con envíos al final y lecturas al frente, el primero que entra es el primero que sale (*FIFO*). FreeRTOS copia los bytes del elemento al enviarlo.

```cpp
struct Muestra {
  uint32_t instanteMs;
  int32_t temperaturaDecimas;
};

QueueHandle_t lecturas = xQueueCreate(8, sizeof(Muestra));
```

La creación se realiza una sola vez durante la inicialización. Antes de iniciar las tareas hay que comprobar que `lecturas` sea distinto de `nullptr`.

| Operación | Efecto |
|---|---|
| `xQueueSend` | Copia un elemento al final si hay espacio. |
| `xQueueReceive` | Copia y retira el primer elemento. |
| `xQueuePeek` | Copia el primer elemento sin retirarlo. |

Si `sizeof(Muestra)` es 8 bytes, caben **64 bytes de datos** más la memoria de administración de la cola. El valor 287 representa 28,7 °C sin utilizar decimales en el mensaje.

Cuando el elemento es un puntero, solo se copia la dirección. El objeto al que apunta debe seguir existiendo mientras el receptor lo utilice.

---

**Referencias técnicas** · [FreeRTOS · Queue Management](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch05.md) · [Espressif · FreeRTOS en ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html)
