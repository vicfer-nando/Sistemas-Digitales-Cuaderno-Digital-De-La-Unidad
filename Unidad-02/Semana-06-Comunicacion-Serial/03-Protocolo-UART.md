# Protocolo UART

[Índice de la semana](README.md) · [Tema anterior: sincronización](02-Comunicacion-Sincrona-y-Asincrona.md) · [Siguiente: I2C](04-Protocolo-I2C.md)

## Conexión y trama

**UART** serializa bytes sin reloj compartido. Conectar **TX de A a RX de B**, RX de A a TX de B y **GND común**. Las dos líneas permiten comunicación **full-duplex**.

La trama contiene **inicio (0), datos, paridad opcional y parada (1)**; el reposo es alto. **8N1** significa ocho bits de datos, ninguna paridad y un bit de parada:

$$
N_{trama}=1+8+0+1=10\;\text{bits}
$$

El receptor detecta el flanco de inicio y muestrea cerca del centro de cada bit según la velocidad acordada.

## ESP32 clásico

| Periférico | Referencia de pines y uso |
|---|---|
| **UART0** | TX GPIO1, RX GPIO3; programación y monitor serie habituales |
| **UART1** | GPIO9/10 asociados a flash en módulos habituales; reasignar |
| **UART2** | RX GPIO16, TX GPIO17; opción para periféricos externos |

La **GPIO Matrix** reasigna señales a pines compatibles. TX requiere salida; comprobar pines ocupados y modelo de placa [6], [16].

## Ejemplo a 9600 baudios

**Sketch independiente: Arduino-ESP32, ESP32 clásico WROOM, GPIO16/17 disponibles.**

```cpp
void setup() {
  Serial2.begin(9600, SERIAL_8N1, 16, 17); // RX, TX
  Serial2.write('A');
}
void loop() {}
```

Una trama tarda aproximadamente **1,042 ms**. Sin pausas, la tasa útil máxima teórica es $9600/10=\mathbf{960}$ **bytes/s**.

**Aplicaciones:** depuración, GPS y microcontroladores. **Ventaja:** sencillez. **Limitaciones:** enlace básico punto a punto, ruido y necesidad de velocidades compatibles.

**Base de clase:** [14]; [15], diap. 10–15. **Verificación:** [16] y [17]. Véase [Fuentes](../Fuentes.md).
