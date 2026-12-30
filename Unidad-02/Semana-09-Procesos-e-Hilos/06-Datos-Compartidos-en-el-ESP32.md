# 06 · Datos compartidos en el ESP32

[Índice semanal](README.md) · [Anterior](05-Condiciones-de-Carrera.md)

La pantalla muestra una temperatura junto con la hora de medición. Si lee ambos campos por separado, puede combinar una temperatura antigua con una marca de tiempo nueva.

## Copia de una muestra completa

El siguiente pseudocódigo separa el acceso a memoria de las operaciones lentas.

```text
Hilo de adquisición
    nueva = medirTemperaturaYHora()
    adquirir(mutex)
    compartida = nueva
    liberar(mutex)

Hilo de pantalla
    adquirir(mutex)
    local = compartida
    liberar(mutex)
    mostrar(local)
```

La primera muestra debe estar disponible antes de que la pantalla intente leerla. La copia local contiene los valores de ambos campos y permite liberar el mutex antes de escribir en el LCD.

| Diseño | Tiempo durante el cual adquisición podría esperar al lector |
|---|---|
| Mantener el mutex al dibujar | Copia y transferencia completa al LCD. |
| Liberarlo después de copiar | Solo la copia, salvo interrupciones o desplazamientos del hilo. |

Si llegan varias muestras entre refrescos, la pantalla presenta la última disponible. Este diseño sirve para visualizar el valor actual. Un registro histórico requiere conservar también las muestras intermedias.

---

**Referencia técnica** · [Zephyr · Mutexes](https://docs.zephyrproject.org/latest/kernel/services/synchronization/mutexes.html) · [Espressif · Planificación multinúcleo](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html)
