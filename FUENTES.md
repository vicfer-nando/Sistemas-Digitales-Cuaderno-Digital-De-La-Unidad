
# Fuentes y recursos de consulta

[Volver al índice general](README.md)

## Documentación técnica

Recursos complementarios para el estudio de la Unidad 1 de Sistemas Digitales: Microcontroladores para sistemas embebidos.

### Microcontroladores y arquitectura AVR

| Clave | Documento | Contenido |
|---|---|---|
| D1 | [ATmega328P Datasheet — Microchip](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf) | Arquitectura, memorias, registros e instrucciones del microcontrolador AVR. |

### Arquitectura y programación del ESP32

| Clave | Documento | Contenido |
|---|---|---|
| D2 | [ESP32 Series Datasheet](https://documentation.espressif.com/esp32_datasheet_en.html) | Características generales, procesador, memoria y alimentación. |
| D3 | [GPIO y RTC GPIO](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/gpio.html) | Configuración y características de los pines GPIO. |
| D4 | [ESP32 Technical Reference Manual](https://documentation.espressif.com/ESP32_Technical_Reference_Manual_en.pdf) | Arquitectura interna, registros y periféricos. |
| D6 | [Arduino-ESP32: GPIO API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/gpio.html) | Configuración de entradas, salidas y pulsadores. |
| D9 | [Application Startup Flow](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/startup.html) | Proceso de arranque del ESP32. |
| D10 | [Arduino-ESP32: main.cpp](https://github.com/espressif/arduino-esp32/blob/3.3.0/cores/esp32/main.cpp) | Funcionamiento de setup() y loop(). |

### Temporizadores de hardware

| Clave | Documento | Contenido |
|---|---|---|
| D5 | [Arduino-ESP32: Timer API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/timer.html) | Configuración y funcionamiento de temporizadores. |
| D11 | [ESP-IDF: GPTimer](https://docs.espressif.com/projects/esp-idf/en/v5.1.4/esp32/api-reference/peripherals/gptimer.html) | Resolución, alarmas, conteo y autorrecarga. |
| D12 | [Implementación de temporizadores en Arduino-ESP32](https://github.com/espressif/arduino-esp32/blob/3.3.0/cores/esp32/esp32-hal-timer.c) | Implementación de las funciones de temporización. |
| D13 | [Migración de Arduino-ESP32 2.x a 3.x](https://docs.espressif.com/projects/arduino-esp32/en/latest/migration_guides/2.x_to_3.0.html) | Cambios en las funciones y configuración de temporizadores. |

### Interrupciones y manejo de eventos

| Clave | Documento | Contenido |
|---|---|---|
| D7 | [Interrupt Allocation — ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/intr_alloc.html) | Interrupciones, rutinas ISR y memoria IRAM. |
| D8 | [FreeRTOS: Critical Sections](https://docs.espressif.com/projects/esp-idf/en/v5.1.4/esp32/api-reference/system/freertos_idf.html#critical-sections) | Protección de variables compartidas y secciones críticas. |

## Material de estudio

Las anotaciones identificadas mediante las claves R, K e I corresponden a materiales de apoyo utilizados durante la preparación del cuaderno. Se mantienen como identificadores internos de organización del contenido.

## Contenidos de la unidad

| Semana | Tema principal | Apuntes |
|---|---|---|
| 1 | Fundamentos de microcontroladores | [Semana 1](Semana_01_Fundamentos/README.md) |
| 2 | Arquitectura y programación del ESP32 | [Semana 2](Semana_02_ESP32/README.md) |
| 3 | Temporizadores de hardware | [Semana 3](Semana_03_Temporizadores/README.md) |
| 4 | Interrupciones externas | [Semana 4](Semana_04_Interrupciones/README.md) |

## Consideraciones técnicas

Los ejemplos de programación AVR corresponden al microcontrolador ATmega328P.

Los ejemplos de ESP32 corresponden principalmente al ESP32 clásico y utilizan Arduino-ESP32 3.x. Las características de los periféricos y las funciones disponibles pueden variar según el modelo y la versión del entorno de desarrollo.

Los diagramas y ejercicios incluidos en el cuaderno tienen una finalidad didáctica. Los resultados de los ejercicios matemáticos corresponden a cálculos teóricos.

---

[Regresar al índice general](README.md)
