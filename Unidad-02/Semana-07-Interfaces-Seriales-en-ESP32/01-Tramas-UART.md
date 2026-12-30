# 01 · Tramas UART y tiempo de transmisión

[Índice semanal](README.md) · [Siguiente](02-Puerto-Serie-y-Bufer.md)

La letra **A** corresponde a `0x41`. En papel se escribe `01000001`, del bit más significativo al menos significativo. En una UART convencional el primer dato que sale es D0.

| Parte de la trama 8N1 | Valor en el cable | Duración |
|---|---|---:|
| Inicio | 0 | 1 bit |
| Datos, de D0 a D7 | `1 0 0 0 0 0 1 0` | 8 bits |
| Parada | 1 | 1 bit |

La línea está en alto durante el reposo. El receptor detecta el flanco de bajada, comprueba el inicio y toma la primera muestra de datos aproximadamente **1,5 tiempos de bit** después del flanco. Luego muestrea cada bit cerca de su centro.

## Duración de «Hola»

A 9600 baudios, cada bit ocupa unos **104,17 µs**. Sin pausas entre tramas, el tiempo de envío es $t=10N/9600$ segundos para $N$ bytes.

| Instrucción | Bytes enviados | Tiempo |
|---|---:|---:|
| `Serial.print("Hola")` | 4 | 4,17 ms |
| `Serial.println("Hola")` | 6 | 6,25 ms |

El retorno de carro y el salto de línea añaden dos tramas completas.

---

**Referencia técnica** · [Espressif · Serial (UART)](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/serial.html)
