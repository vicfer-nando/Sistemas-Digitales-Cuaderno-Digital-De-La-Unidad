# Semana 7 · Interfaces seriales en el ESP32

[Índice de la unidad](../README.md) · [Semana anterior](../Semana-06-Comunicacion-Serial/README.md) · [Fuentes](#fuentes) · [Semana siguiente](../Semana-08-RTOS-y-Planificacion-de-Tareas/README.md)

Una letra en el monitor serie, una lectura de sensor y un píxel en pantalla recorren caminos distintos. Los ejemplos siguen los bits desde el programa hasta los pines de un ESP32 clásico con Arduino.

## Objetivos de aprendizaje

- Calcular la duración de una transmisión UART.
- Interpretar direcciones, confirmaciones y lecturas en I2C.
- Configurar el reloj de SPI y estimar el tiempo de transferencia.

## Apuntes de la semana

| N.º | Tema | Contenidos principales |
|:---:|---|---|
| 01 | [Tramas UART y tiempo de transmisión](01-Tramas-UART.md) | Orden de bits, muestreo y duración de un mensaje. |
| 02 | [Puerto serie y búfer de recepción](02-Puerto-Serie-y-Bufer.md) | Conexiones, eco de bytes y capacidad de recepción. |
| 03 | [Transacciones I2C](03-Transacciones-I2C.md) | Dirección, bit de lectura, ACK y reinicio repetido. |
| 04 | [Lectura de un sensor con Wire](04-Lectura-con-Wire.md) | Selección de registro y control de errores. |
| 05 | [Modos y transferencias SPI](05-Modos-y-Transferencias-SPI.md) | Polaridad, fase, selección y lectura simultánea. |
| 06 | [Selección de la interfaz](06-Seleccion-de-Interfaz.md) | Presupuesto de pines y ancho de banda. |

## Fuentes

- [Espressif · Serial (UART)](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/serial.html)
- [NXP · Especificación del bus I2C](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
- [Espressif · I2C](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2c.html)
- [Espressif · SPI](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/spi.html)
- [Microchip · Modos SPI del ATmega328/P](https://docs.arduino.cc/resources/datasheets/Atmel-42735-8-bit-AVR-Microcontroller-ATmega328-328P_Datasheet.pdf#page=220)
