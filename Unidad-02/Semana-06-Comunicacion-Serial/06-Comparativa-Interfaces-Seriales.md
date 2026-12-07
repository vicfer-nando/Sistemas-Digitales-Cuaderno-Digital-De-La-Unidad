# Comparativa de interfaces seriales

[Índice de la semana](README.md) · [Tema anterior: SPI](05-Protocolo-SPI.md)

## Características principales

Las líneas indicadas **no incluyen GND ni alimentación**.

| Criterio | UART | I2C | SPI |
|---|---|---|---|
| **Tipo** | Asíncrona, full-duplex | Síncrona, half-duplex | Síncrona, full-duplex |
| **Señales** | TX y RX | SDA y SCL | MOSI, MISO, SCK y CS |
| **Reloj compartido** | No | Sí, SCL | Sí, SCK |
| **Dispositivos** | Dos por enlace básico | Varios; limitados por direcciones y carga del bus | Varios; normalmente un CS por periférico |
| **Velocidad orientativa** | 9600 o 115200 baudios | Reloj de 100 o 400 kHz | Reloj de varios MHz; p. ej., 1 MHz |
| **Selección** | Sin dirección nativa | Dirección de 7 bits | Chip Select independiente |
| **Ventajas** | Sencillez y transmisión simultánea | Ahorro de pines | Alta tasa y transferencia simultánea |
| **Limitaciones** | Sin bus multidispositivo nativo; sincronización local | Pull-ups, direcciones repetidas y capacitancia | Más pines; sin ACK nativo |
| **Aplicaciones** | Depuración, GPS, microcontroladores | Sensores, RTC, LCD/OLED | Memorias, microSD, TFT, sensores rápidos |

> **Velocidades:** baudios, frecuencia de reloj y bytes útiles por segundo son magnitudes distintas. Las cifras dependen del hardware y del formato; no son tasas útiles garantizadas.

**Base de clase:** [15], diap. 22. **Verificación:** [16], [18]–[21]. Véase [Fuentes](../Fuentes.md).

## Cuándo elegir cada interfaz

- **UART:** enlace sencillo entre dos equipos o consola de depuración.
- **I2C:** varios sensores de bajo caudal y pocos GPIO disponibles.
- **SPI:** pantallas, almacenamiento o sensores que requieren mayor transferencia de datos.
