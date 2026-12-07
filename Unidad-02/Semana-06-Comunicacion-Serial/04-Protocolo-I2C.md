# Protocolo I2C

[Índice de la semana](README.md) · [Tema anterior: UART](03-Protocolo-UART.md) · [Siguiente: SPI](05-Protocolo-SPI.md)

## Bus y direccionamiento

**I2C** es un bus serial síncrono: comparte **SDA** (datos bidireccionales) y **SCL** (reloj), además de GND. El **Controller** inicia el intercambio y genera el reloj; el **Target** responde a su dirección.

Con **7 bits** existen $2^7=128$ combinaciones teóricas, de 0x00 a 0x7F; algunas están reservadas. No son 128 direcciones utilizables.

## Secuencia básica

| Elemento | Función |
|---|---|
| **START** | SDA pasa de alto a bajo mientras SCL está alto |
| **Dirección + R/W** | Identifica el Target; 0 indica escritura y 1 lectura |
| **ACK/NACK** | Tras cada byte, el receptor confirma con 0 o no confirma con 1, en el noveno pulso |
| **STOP** | SDA pasa de bajo a alto mientras SCL está alto |

El controlador receptor termina una lectura con **NACK**; este no siempre indica un error.

## Conexión y aplicaciones

Las líneas son **open-drain**: fuerzan el bajo o se liberan; las **resistencias pull-up** producen el alto. Arduino-ESP32 genérico clásico usa **GPIO21/SDA y GPIO22/SCL**, reasignables. Son habituales **100 y 400 kHz** [11], [18].

> **Cableado:** usar niveles compatibles con 3,3 V. Dos Targets con igual dirección requieren cambiarla o separar sus buses mediante un multiplexor.

**Aplicaciones:** sensores, RTC y LCD/OLED. **Ventaja:** pocos pines para varios dispositivos. **Limitaciones:** conflictos de dirección, capacitancia del cableado y menor velocidad habitual que SPI.

**Base de clase:** [14]; [15], diap. 16–19. **Verificación:** [11], [18] y [19]. Véase [Fuentes](../Fuentes.md).
