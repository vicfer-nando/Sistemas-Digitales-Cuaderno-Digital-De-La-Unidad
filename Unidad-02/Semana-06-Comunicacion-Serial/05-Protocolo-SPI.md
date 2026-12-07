# Protocolo SPI

[Índice de la semana](README.md) · [Tema anterior: I2C](04-Protocolo-I2C.md) · [Siguiente: comparativa](06-Comparativa-Interfaces-Seriales.md)

## Funcionamiento y señales

**SPI** (*Serial Peripheral Interface*) es una interfaz serial **síncrona**. El controlador genera el reloj y selecciona el periférico. Su conexión convencional permite **full-duplex**: transmitir y recibir simultáneamente por líneas separadas.

| Señal | Dirección o función |
|---|---|
| **MOSI** | Datos del controlador al periférico |
| **MISO** | Datos del periférico al controlador |
| **SCK/SCLK** | Reloj generado por el controlador |
| **CS** (*Chip Select*) | Selección del periférico, habitualmente activa en bajo |

## Selección de dispositivos

Varios periféricos comparten MOSI, MISO y SCK; normalmente cada uno dispone de **un CS independiente**. Para acceder a una memoria, el controlador activa su CS y mantiene los demás inactivos. También se necesita **tierra común**.

SPI no direcciona dispositivos como I2C. Los comandos y datos dependen del periférico; ambos extremos deben coincidir en frecuencia, modo de reloj y orden de bits.

## Aplicaciones, ventajas y límites

- **Aplicaciones:** memorias flash, tarjetas microSD en modo SPI, pantallas TFT y sensores rápidos.
- **Ventajas:** transferencias de varios MHz y envío/recepción simultáneos cuando el dispositivo lo permite.
- **Limitaciones:** más GPIO al aumentar los CS, cableado corto y ausencia de ACK nativo.

> **Velocidad:** la frecuencia admisible depende del periférico y del montaje; una frecuencia de reloj alta no garantiza igual tasa de datos útiles.

**Base de clase:** [14]; [15], diap. 20–21. **Verificación:** [20] y [21]. Véase [Fuentes](../Fuentes.md).
