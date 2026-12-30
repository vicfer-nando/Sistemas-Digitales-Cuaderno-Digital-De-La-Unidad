# 05 · Modos y transferencias SPI

[Índice semanal](README.md) · [Anterior](04-Lectura-con-Wire.md) · [Siguiente](06-Seleccion-de-Interfaz.md)

En SPI, el controlador genera SCK y selecciona el periférico mediante **CS**. En una transferencia dúplex completa, cada pulso desplaza un bit por MOSI y otro por MISO.

| Modo | CPOL | CPHA | Reposo de SCK | Flanco de lectura |
|:---:|:---:|:---:|---|---|
| 0 | 0 | 0 | Bajo | Primero, subida |
| 1 | 0 | 1 | Bajo | Segundo, bajada |
| 2 | 1 | 0 | Alto | Primero, bajada |
| 3 | 1 | 1 | Alto | Segundo, subida |

## Lectura después de un comando

Fragmento para un periférico que admite modo 0, 1 MHz y CS activo en bajo. Se supone que `SPI.begin()` ya se ejecutó y que `cs` está configurado como salida en alto.

```cpp
SPI.beginTransaction(SPISettings(1000000, MSBFIRST, SPI_MODE0));
digitalWrite(cs, LOW);
SPI.transfer(comando);
uint8_t respuesta = SPI.transfer(0x00);
digitalWrite(cs, HIGH);
SPI.endTransaction();
```

El segundo envío genera los ocho pulsos que necesita el periférico para devolver su respuesta. En total, 16 pulsos a 1 MHz ocupan **16 µs**. El comando, el modo y los ciclos de espera los define cada dispositivo.

---

**Referencia técnica** · [Espressif · SPI](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/spi.html) · [Microchip · Modos SPI del ATmega328/P](https://docs.arduino.cc/resources/datasheets/Atmel-42735-8-bit-AVR-Microcontroller-ATmega328-328P_Datasheet.pdf#page=220)
