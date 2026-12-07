# Fundamentos de comunicación digital

[Índice de la semana](README.md) · [Siguiente: sincronización](02-Comunicacion-Sincrona-y-Asincrona.md)

## Información y niveles lógicos

Un **bit** representa uno de dos valores: 0 o 1. Un **byte contiene 8 bits**, por lo que admite $2^8=256$ combinaciones. La interpretación depende de la codificación: en ASCII, la letra `A` corresponde a 65, representado como `01000001`.

En las interfaces estudiadas, los bits se representan mediante **niveles de voltaje** respecto de GND. Los dispositivos conectados necesitan una **tierra común** para interpretar esos niveles con la misma referencia.

> **Precisión eléctrica:** el voltaje se mide en voltios (V) y la corriente en amperios (A). Los GPIO del ESP32 trabajan habitualmente a 3,3 V y **no deben recibir directamente señales de 5 V**; adaptar niveles cuando corresponda [6].

## Formas de transmitir

| Comunicación | Transferencia | Cableado |
|---|---|---|
| **Serial** | Bits sucesivos por cada línea de datos | Menos señales |
| **Paralela** | Varios bits simultáneos | Una línea por bit, más control |

La cantidad de líneas, por sí sola, no determina la velocidad final.

## Reglas y participantes

- **Protocolo:** reglas de conexión, temporización y formato.
- **Trama:** unidad organizada de datos y control que permite interpretar la transmisión.
- **Transmisor y receptor:** envían y reciben información, respectivamente.
- **Búfer:** memoria temporal para bytes pendientes de transmisión o lectura; si se llena sin atenderlo, pueden perderse datos.

**Base de clase:** [14], fundamentos y búfer. **Verificación:** [6] y [16]. Véase [Fuentes](../Fuentes.md).
