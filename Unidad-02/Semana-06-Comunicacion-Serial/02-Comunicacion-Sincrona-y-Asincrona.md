# Comunicación síncrona y asíncrona

[Índice de la semana](README.md) · [Tema anterior: fundamentos](01-Fundamentos-Comunicacion-Digital.md) · [Siguiente: UART](03-Protocolo-UART.md)

## Función del reloj

Una señal de **reloj** proporciona referencias temporales para cambiar y muestrear los bits. Emisor y receptor deben coincidir en cuándo un dato es válido.

| Tipo | Sincronización | Ejemplos |
|---|---|---|
| **Síncrona** | Línea de reloj compartida; lectura según los flancos acordados | I2C y SPI |
| **Asíncrona** | Sin línea de reloj compartida; velocidad y formato previamente acordados | UART |

UART utiliza **relojes locales**: detecta el inicio de cada trama y calcula los instantes de muestreo. Una diferencia excesiva de velocidad puede hacer que el receptor lea fuera del intervalo correcto y obtenga datos erróneos.

## Baud rate y tiempo de bit

El **baud rate** expresa símbolos por segundo. En **UART binaria**, cada símbolo representa un bit; por ello, los baudios coinciden numéricamente con los bits por segundo transmitidos, incluidos los de control.

$$
T_{bit}=\frac{1}{R_b}
$$

A **9600 baudios**:

$$
T_{bit}=\frac{1}{9600}\;\text{s}\approx104{,}17\;\mu\text{s}
$$

> **Unidades:** los bytes por segundo dependen también del formato de trama. No se obtienen directamente del número de baudios; el ejemplo 8N1 se desarrolla en el siguiente tema.

**Base de clase:** [14], reloj y cálculo temporal; [15], diap. 10–11. **Verificación:** [16], [18] y [20]. Véase [Fuentes](../Fuentes.md).
