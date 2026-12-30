# 02 · Puerto serie y búfer de recepción

[Índice semanal](README.md) · [Anterior](01-Tramas-UART.md) · [Siguiente](03-Transacciones-I2C.md)

En una placa con puente USB–UART, el puente convierte el tráfico USB del computador en señales de la UART del microcontrolador. Para enlazar dos UART de 3,3 V se cruza **TX con RX** en ambos sentidos y se comparte GND.

## Eco de un byte

```cpp
void setup() {
  Serial.begin(115200, SERIAL_8N1);
}

void loop() {
  if (Serial.available() > 0) {
    int dato = Serial.read();
    if (dato >= 0) Serial.write((uint8_t)dato);
  }
}
```

Con el monitor a **115200 baudios** y sin terminador, enviar `A` devuelve `A`. La función `write` devuelve el byte original. En cambio, `print(dato)` imprimiría el número decimal `65`.

## Margen de lectura

A 115200 baudios en 8N1 llegan hasta 11 520 bytes/s. Si quedan 128 posiciones libres en el búfer, se llenan en unos **11,1 ms** con tráfico continuo. Una pausa larga del programa puede provocar pérdidas aunque ambos puertos tengan la misma velocidad.

---

**Referencia técnica** · [Espressif · Serial (UART)](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/serial.html)
