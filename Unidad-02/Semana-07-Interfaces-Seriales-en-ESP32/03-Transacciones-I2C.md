# 03 · Transacciones I2C

[Índice semanal](README.md) · [Anterior](02-Puerto-Serie-y-Bufer.md) · [Siguiente](04-Lectura-con-Wire.md)

En el ESP32 DevKit clásico, SDA y SCL suelen usar GPIO21 y GPIO22. En reposo, las resistencias *pull-up* mantienen ambas líneas en alto. Un dispositivo transmite un cero llevando la línea a tierra y la libera para transmitir un uno.

## Lectura de un registro

Supongamos un sensor con dirección de 7 bits `0x48` y un registro de un byte en `0x01`.

| Paso | Secuencia en el bus | Función |
|---|---|---|
| 1 | START, `0x90`, ACK | Dirección desplazada con R/W = 0. |
| 2 | `0x01`, ACK | Selección del registro. |
| 3 | START repetido, `0x91`, ACK | Misma dirección con R/W = 1. |
| 4 | Dato, NACK, STOP | El controlador recibe el último byte y cierra la lectura. |

Cada byte ocupa ocho pulsos de datos y uno de confirmación. A 100 kHz, los **36 pulsos** ocupan 360 µs, sin incluir las condiciones de inicio, parada ni posibles esperas.

El NACK final lo genera el controlador para terminar la lectura. Un NACK al enviar la dirección indica que ningún dispositivo la confirmó.

---

**Referencia técnica** · [NXP · Especificación del bus I2C](https://www.nxp.com/docs/en/user-guide/UM10204.pdf) · [Espressif · I2C](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2c.html)
