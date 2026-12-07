# Semana 6 · Comunicación serial: UART, I2C y SPI

[Índice de la unidad](../README.md) · [Semana anterior](../Semana-05-Procesamiento-Digital-Senales-LCD/README.md) · [Fuentes](../Fuentes.md)

La semana relaciona los fundamentos de comunicación digital con las interfaces **UART, I2C y SPI**. Los pines y el ejemplo de código se sitúan en el **ESP32 clásico con módulo WROOM y Arduino-ESP32**; comprobar siempre la placa y los periféricos disponibles.

## Objetivos de aprendizaje

- Interpretar bits, bytes, niveles lógicos y formatos de transmisión.
- Diferenciar sincronización mediante reloj compartido y temporización local.
- Reconocer conexiones, selección de dispositivos y límites de UART, I2C y SPI.
- Calcular el tiempo de bit y la tasa útil teórica de UART 8N1.

## Apuntes de la semana

| N.º | Tema | Contenidos principales |
|---|---|---|
| **01** | [Fundamentos de comunicación digital](01-Fundamentos-Comunicacion-Digital.md) | Bits, bytes, niveles, tierra común, protocolo, trama y búfer. |
| **02** | [Comunicación síncrona y asíncrona](02-Comunicacion-Sincrona-y-Asincrona.md) | Reloj, sincronización, baudios y tiempo de bit. |
| **03** | [Protocolo UART](03-Protocolo-UART.md) | TX/RX, trama 8N1, periféricos del ESP32 y ejemplo a 9600 baudios. |
| **04** | [Protocolo I2C](04-Protocolo-I2C.md) | SDA/SCL, direcciones, ACK/NACK, open-drain y pull-ups. |
| **05** | [Protocolo SPI](05-Protocolo-SPI.md) | MOSI/MISO, reloj, Chip Select y aplicaciones. |
| **06** | [Comparativa de interfaces seriales](06-Comparativa-Interfaces-Seriales.md) | Conexiones, velocidades, ventajas, límites y elección del protocolo. |

## Autoevaluación

- ¿Por qué UART necesita velocidades compatibles aunque no comparta reloj?
- ¿Por qué 9600 baudios en 8N1 permiten como máximo 960 bytes útiles por segundo?
- ¿Cómo se selecciona un dispositivo en I2C y en SPI?

## Repaso de la semana

- Revisar GND común y compatibilidad eléctrica antes de conectar dispositivos.
- Diferenciar velocidad de señalización, bits de control y datos útiles.
- Consultar las citas [6], [11] y [14]–[21] en las [fuentes bibliográficas de la unidad](../Fuentes.md).
