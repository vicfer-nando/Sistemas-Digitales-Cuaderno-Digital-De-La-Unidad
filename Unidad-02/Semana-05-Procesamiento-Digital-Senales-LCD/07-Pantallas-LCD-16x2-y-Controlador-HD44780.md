# Pantallas LCD 16x2 y controlador HD44780

[Índice de la semana](README.md) · [Siguiente: I2C y programación](08-Comunicacion-I2C-y-Programacion-LCD.md)

## Organización de la pantalla

Una **LCD 16x2** muestra 16 columnas y 2 filas: **32 posiciones visibles**. Es una pantalla alfanumérica; sus caracteres suelen usar una matriz de 5×8 puntos. La retroiluminación facilita leer el cristal líquido.

Las coordenadas comienzan en cero: columnas **0–15** y filas **0–1**. `setCursor(15, 1)` selecciona la última posición visible.

El **HD44780**, o un controlador compatible, interpreta comandos y códigos de carácter. El ESP32 indica qué escribir y dónde; el controlador genera los puntos correspondientes.

## Memorias del controlador

| Memoria | Función |
|---|---|
| DDRAM | Guarda códigos de los caracteres que se presentan; capacidad de 80 bytes |
| CGROM | Contiene formas de caracteres grabadas de fábrica |
| CGRAM | Memoria de 64 bytes para hasta 8 caracteres personalizados de 5×8 puntos |

**80 bytes de DDRAM no significan 80 posiciones visibles** en un módulo 16x2. En su organización habitual, las filas visibles corresponden a las direcciones 0x00–0x0F y 0x40–0x4F.

La CGROM admite caracteres alfanuméricos comunes, pero su tabla extendida depende de la variante. No se debe asumir que interpreta texto UTF-8: tildes y símbolos pueden requerir tratamiento específico.

## Conexión paralela del módulo

| Pines habituales | Señales | Función |
|---|---|---|
| 1–2 | VSS, VDD | Masa y alimentación, normalmente 5 V en el módulo de clase |
| 3 | V0 | Ajuste de contraste mediante potenciómetro |
| 4–6 | RS, R/W, E | Selección de registro, lectura/escritura y habilitación |
| 7–14 | D0–D7 | Bus paralelo de datos |
| 15–16 | A, K | Ánodo y cátodo de la retroiluminación |

Comprobar el pinout y la limitación de corriente de la luz en el módulo concreto.

- **RS = 0:** comando, como borrar o posicionar.
- **RS = 1:** dato, como el código de una letra.
- **R/W = 0:** escritura; se conecta a GND en el montaje de solo escritura.
- **R/W = 1:** lectura. No equivale a escribir.
- **E:** el pulso valida la transferencia; en escritura los datos se capturan con su flanco de bajada.

## Modo de 4 bits

Se utilizan **D4–D7**, RS y E: seis GPIO cuando R/W queda a masa. Cada byte se envía en dos mitades: primero el *nibble* alto y después el bajo, con un pulso E por mitad.

Para el carácter A, código 65 = `01000001`, se transfieren `0100` y luego `0001`. La inicialización establece el modo de 4 bits y los tiempos de espera; la biblioteca se encarga de esa secuencia.

> **Niveles lógicos:** el HD44780U original alimentado entre 4,5 y 5,5 V especifica un nivel alto desde 2,2 V, compatible con una salida de 3,3 V. Debe comprobarse el controlador real; si se habilita lectura desde un módulo a 5 V, sus salidas requieren adaptación para el ESP32.

**Base de clase:** [2], pp. 4–17 y 23–24; [3], apartados de LCD y memorias. **Verificación:** [8], secciones de memorias, interfaz y características eléctricas. Véase [Fuentes](../Fuentes.md).
