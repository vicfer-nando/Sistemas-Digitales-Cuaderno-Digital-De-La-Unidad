# Fuentes · Unidad 2

[Índice de la unidad](README.md)

Las citas numéricas de los apuntes remiten a esta lista. Los PDF del docente son la base principal; las anotaciones complementan la clase y la documentación técnica permite precisar errores o simplificaciones. La Semana 5 se organiza en Unidad 2 conforme al cuaderno actual, aunque las portadas de los PDF conservan el rótulo «Unidad 1».

## Material de clase

[1] L. Sinche Cueva, *Introducción al procesamiento digital de señales*, Sistemas Digitales, Semana 5, Carrera de Computación, Universidad Nacional de Loja, 2026, 40 pp. Material docente en PDF: `S5_Procesamiento_Senales_ESP32.pdf`, proporcionado por el usuario.

[2] L. Sinche Cueva, *Manejo de pantallas LCD 16x2*, Sistemas Digitales, Semana 5, Carrera de Computación, Universidad Nacional de Loja, 2026, 31 pp. Material docente en PDF: `S5_Pantallas_LCD_ESP32.pdf`, proporcionado por el usuario.

[3] *Anotaciones personales de clase: Semana 5, Unidad 2*, s. f. Archivo `Anotaciones.txt`, proporcionado por el autor del cuaderno. Transcripción y notas de procesamiento de señales, muestreo, ADC, filtrado, LCD e I2C; material no publicado.

Los localizadores de [1] y [2] corresponden al número de página del PDF, comenzando por la portada. En [3] se identifican los apartados por tema, pues el archivo no está paginado. Los originales fueron consultados localmente; no se les atribuye una URL pública.

## Documentación técnica

Las fuentes en línea siguientes se verificaron el **29 de noviembre de 2026**. Se conserva su numeración para relacionarlas con los ocho temas.

[4] Espressif Systems, “ADC”, *Arduino-ESP32, documentación de la API*. [En línea]. Disponible: [API de conversión analógico-digital](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/adc.html). Consulta: 29 nov. 2026. Secciones de resolución, atenuación, lectura cruda y milivoltios calibrados; tabla correspondiente al ESP32 clásico.

[5] Espressif Systems, “Analog to Digital Converter (ADC) Calibration Driver”, *ESP-IDF Programming Guide*, ESP32. [En línea]. Disponible: [Calibración del ADC](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/adc/adc_calibration.html). Consulta: 29 nov. 2026. Referencia interna, datos eFuse y reducción de ruido.

[6] Espressif Systems, *ESP32 Series Datasheet*, v. 5.3. [En línea]. Disponible: [Hoja de datos del ESP32](https://documentation.espressif.com/esp32_datasheet_en.pdf). Consulta: 29 nov. 2026. Secciones 2, 4.9 y 5: pines, ADC y características eléctricas.

[7] Texas Instruments, *LM35 Precision Centigrade Temperature Sensors*, SNIS159H, rev. H, dic. 2017. [En línea]. Disponible: [Hoja de datos del LM35](https://www.ti.com/lit/ds/symlink/lm35.pdf). Consulta: 29 nov. 2026. Alimentación, sensibilidad, conexión básica, variantes y sección 8.1.1 sobre cargas capacitivas.

[8] Hitachi, *HD44780U (LCD-II): Dot Matrix Liquid Crystal Display Controller/Driver*, ADE-207-272(Z), rev. 0.0, sep. 1999. [En línea]. Disponible: [Hoja de datos original, copia alojada por MIT](https://web.mit.edu/6.115/www/document/44780.pdf). Consulta: 29 nov. 2026. Memorias, interfaz de 4/8 bits, instrucciones y características eléctricas.

[9] Texas Instruments, *PCF8574 Remote 8-Bit I/O Expander for I2C Bus*, SCPS068K, rev. K, sep. 2024. [En línea]. Disponible: [Hoja de datos del PCF8574](https://www.ti.com/lit/ds/symlink/pcf8574.pdf). Consulta: 29 nov. 2026. Direccionamiento, bus de 100 kHz y niveles de entrada.

[10] Texas Instruments, *PCF8574A Remote 8-Bit I/O Expander for I2C Bus*, SCPS069H, rev. H, sep. 2024. [En línea]. Disponible: [Hoja de datos del PCF8574A](https://www.ti.com/lit/ds/symlink/pcf8574a.pdf). Consulta: 29 nov. 2026. Direccionamiento de la variante A.

[11] Espressif Systems, “I2C”, *Arduino-ESP32, documentación de la API*. [En línea]. Disponible: [API del bus I2C](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2c.html). Consulta: 29 nov. 2026. Pines del ESP32 genérico, inicialización, reloj y transmisiones con Wire.

[12] F. de Brabander y colaboradores, *LiquidCrystal_I2C*, distribución johnrickman, versión declarada 1.1.4. [Código fuente en línea]. Disponible: [Proyecto](https://github.com/johnrickman/LiquidCrystal_I2C), [cabecera de la API](https://github.com/johnrickman/LiquidCrystal_I2C/blob/master/LiquidCrystal_I2C.h) y [metadatos de la biblioteca](https://github.com/johnrickman/LiquidCrystal_I2C/blob/master/library.properties). Consulta: 29 nov. 2026. Referencia para constructor, inicialización, posición, escritura y caracteres personalizados; la compatibilidad debe comprobarse con la instalación utilizada.

[13] S. W. Smith, *The Scientist and Engineer's Guide to Digital Signal Processing*, 2.ª ed. California Technical Publishing, 1999, caps. 3, 12, 14, 15 y 19. [En línea]. Disponible: [Edición y capítulos alojados por Analog Devices](https://www.analog.com/en/resources/technical-books/scientist_engineers_guide.html), [ADC y DAC](https://www.analog.com/media/en/technical-documentation/dsp-book/dsp_book_Ch3.pdf), [FFT](https://www.analog.com/media/en/technical-documentation/dsp-book/dsp_book_Ch12.pdf), [filtros digitales](https://www.analog.com/media/en/technical-documentation/dsp-book/dsp_book_Ch14.pdf), [media móvil](https://www.analog.com/media/en/technical-documentation/dsp-book/dsp_book_Ch15.pdf) y [filtros recursivos](https://www.analog.com/media/en/technical-documentation/dsp-book/dsp_book_Ch19.pdf). Consulta: 29 nov. 2026.

## Relación con los apuntes

| Tema de la Semana 5 | Base docente | Verificación o complemento |
|---|---|---|
| 01 · Señales y digitalización | [1], pp. 3–7; [3] | [13], cap. 3 |
| 02 · Muestreo y aliasing | [1], pp. 8–15; [3] | [13], cap. 3 |
| 03 · Cuantización y ADC | [1], pp. 16–30; [3] | [4]–[6]; [13], cap. 3 |
| 04 · LM35 y adquisición | [1], pp. 30–36; [3] | [4], [5], [7] |
| 05 · Filtrado y media móvil | [1], pp. 37–39; [3] | [13], caps. 12, 14, 15 y 19 |
| 06 · Histéresis | [1], p. 40; [3] | Ejemplo de control del material docente |
| 07 · LCD y HD44780 | [2], pp. 4–17 y 23–24; [3] | [8] |
| 08 · I2C y programación | [2], pp. 18–31; [3] | [6], [8]–[12] |

[Índice de la Semana 5](Semana-05-Procesamiento-Digital-Senales-LCD/README.md)

## Fuentes incorporadas para la Semana 06

Las referencias [1]–[13] y la relación de temas de la Semana 5 se conservan sin cambios. Para la Semana 06 se consultaron también [6] (pines y características eléctricas) y [11] (pines I2C), verificadas nuevamente el **6 de diciembre de 2026**. La numeración continúa a continuación.

### Material académico

[14] *Portafolio Sistemas*, s. f. Archivo `Portafolio Sistemas.docx`, proporcionado por el usuario; material no publicado. Se consultaron las anotaciones y transcripciones sobre bits, bytes, niveles eléctricos, tierra común, protocolo, trama, búfer, sincronización, UART, I2C y SPI. Los pasajes se localizan por tema dentro del apartado «Semana 6», sin atribuirles una paginación fija ni una URL pública.

[15] *Explicación de interfaces seriales: UART, I2C y SPI*, s. f. Subtítulo de la presentación académica en PPTX proporcionada por el usuario, 23 diapositivas; material no publicado, sin autor identificable ni URL pública. Se utilizaron exclusivamente las diapositivas 10–22: UART (10–15), I2C (16–19), SPI (20–21) y comparativa (22). La numeración cuenta desde la portada y el título citado corresponde al subtítulo visible en ella.

### Documentación técnica

[16] Espressif Systems, “Universal Asynchronous Receiver/Transmitter (UART)”, *ESP-IDF Programming Guide*, ESP32. [En línea]. Disponible: [Periférico UART](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/uart.html). Consulta: 6 dic. 2026. Introducción, parámetros de comunicación, búferes y asignación de pines mediante IO_MUX o GPIO Matrix.

[17] Espressif Systems, “Serial (UART)”, *Arduino ESP32, documentación de la biblioteca*. [En línea]. Disponible: [API HardwareSerial](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/serial.html). Consulta: 6 dic. 2026. Disponibilidad según SoC y firma de `begin(baud, config, rxPin, txPin)` para el ejemplo UART 8N1.

[18] Espressif Systems, “Inter-Integrated Circuit (I2C)”, *ESP-IDF Programming Guide*, ESP32. [En línea]. Disponible: [Periférico I2C](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/i2c.html). Consulta: 6 dic. 2026. Introducción: comunicación síncrona, líneas open-drain, resistencias pull-up y modos de 100 y 400 kHz.

[19] NXP Semiconductors, *I2C-bus specification and user manual*, UM10204, rev. 7.0, 1 oct. 2021. [En línea]. Disponible: [Especificación del bus I2C](https://www.nxp.com/docs/en/user-guide/UM10204.pdf). Consulta: 6 dic. 2026. Secciones 3.1.4–3.1.6, 3.1.10 y 3.1.12: START/STOP, bytes, ACK/NACK, dirección, R/W y direcciones reservadas; terminología Controller/Target.

[20] Espressif Systems, “SPI Master Driver”, *ESP-IDF Programming Guide*, ESP32. [En línea]. Disponible: [Interfaz SPI del controlador](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/spi_master.html). Consulta: 6 dic. 2026. Terminología de MOSI, MISO, SCLK y CS; bus compartido y transferencias full-duplex.

[21] Espressif Systems, “SPI”, *Arduino-ESP32, documentación de la API*. [En línea]. Disponible: [API y ejemplo de buses SPI](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/spi.html). Consulta: 6 dic. 2026. Ejemplo de configuración del reloj a 1 MHz y selección mediante SS/CS.

### Relación con los apuntes de la Semana 06

| Tema | Base de clase | Verificación o complemento |
|---|---|---|
| 01 · Fundamentos de comunicación digital | [14], fundamentos y búfer | [6], características eléctricas; [16], búferes |
| 02 · Comunicación síncrona y asíncrona | [14], reloj y cálculo temporal; [15], diap. 10–11 | [16], [18], [20]; cálculo propio de tiempo de bit |
| 03 · UART | [14], UART; [15], diap. 10–15 | [6], [16], [17]; cálculo propio para 8N1 |
| 04 · I2C | [14], I2C; [15], diap. 16–19 | [11], [18], [19] |
| 05 · SPI | [14], SPI; [15], diap. 20–21 | [20], [21] |
| 06 · Comparativa | [15], diap. 22 | [16], [18]–[21] |

[Índice de la Semana 06](Semana-06-Comunicacion-Serial/README.md)
