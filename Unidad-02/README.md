# Sistemas Digitales · Unidad 2

**Adquisición, procesamiento y visualización de señales con ESP32**

[Portada del cuaderno](../README.md) · [Índice de la Semana 05](Semana-05-Procesamiento-Digital-Senales-LCD/README.md) · [Fuentes bibliográficas](Fuentes.md)

## Presentación de la unidad

Esta unidad estudia cómo una magnitud física se convierte en información que un microcontrolador puede procesar y mostrar. El recorrido comprende la adquisición de señales analógicas, su tratamiento digital y la presentación de resultados en una pantalla alfanumérica.

Los contenidos desarrollados corresponden a la **Semana 05** y utilizan como aplicación el monitoreo de temperatura con **LM35, ESP32 clásico y LCD 16x2**.

---

## Semana 05 · Procesamiento digital de señales y pantallas LCD

Los apuntes explican cómo elegir el muestreo y la resolución del ADC, convertir la lectura a temperatura, reducir fluctuaciones y tomar decisiones mediante histéresis. La semana se completa con el controlador HD44780, la interfaz I2C y la programación de la pantalla.

**Organización:** ocho temas numerados, con fórmulas, ejemplos pertinentes y referencias al material de clase. Los ejemplos se sitúan en el contexto de **Arduino-ESP32 3.x**.

### Temario y acceso directo

| N.º | Tema | Contenidos principales |
|---|---|---|
| **01** | [Procesamiento digital de señales](Semana-05-Procesamiento-Digital-Senales-LCD/01-Procesamiento-Digital-de-Senales.md) | Señales analógicas y digitales, ventajas del DSP y cadena de digitalización. |
| **02** | [Muestreo, Nyquist y aliasing](Semana-05-Procesamiento-Digital-Senales-LCD/02-Muestreo-Nyquist-y-Aliasing.md) | Período y frecuencia de muestreo, condición de Nyquist y aliasing. |
| **03** | [Cuantización y ADC del ESP32](Semana-05-Procesamiento-Digital-Senales-LCD/03-Cuantizacion-y-ADC-del-ESP32.md) | Resolución, niveles, LSB, ADC1 y ADC2, atenuación y calibración. |
| **04** | [Sensor LM35 y adquisición de temperatura](Semana-05-Procesamiento-Digital-Senales-LCD/04-Sensor-LM35-y-Adquisicion-de-Temperatura.md) | Sensibilidad del sensor, conexiones, conversión de unidades y lectura periódica. |
| **05** | [Filtrado digital y promedio móvil](Semana-05-Procesamiento-Digital-Senales-LCD/05-Filtrado-Digital-y-Promedio-Movil.md) | Ruido, ventana de muestras, búfer circular, retardo y nociones de FIR, IIR y FFT. |
| **06** | [Histéresis y toma de decisiones](Semana-05-Procesamiento-Digital-Senales-LCD/06-Histeresis-y-Toma-de-Decisiones.md) | Umbrales de activación y desactivación, estado persistente y aplicación al control. |
| **07** | [Pantallas LCD 16x2 y controlador HD44780](Semana-05-Procesamiento-Digital-Senales-LCD/07-Pantallas-LCD-16x2-y-Controlador-HD44780.md) | Organización de la pantalla, memorias, señales de control y modo paralelo de 4 bits. |
| **08** | [Comunicación I2C y programación LCD](Semana-05-Procesamiento-Digital-Senales-LCD/08-Comunicacion-I2C-y-Programacion-LCD.md) | PCF8574, SDA y SCL, escáner I2C, biblioteca LCD, actualización y caracteres personalizados. |

### Índice y repaso semanal

El [README de la Semana 05](Semana-05-Procesamiento-Digital-Senales-LCD/README.md) reúne la ruta de estudio, las preguntas de autoevaluación y el repaso de los conceptos principales.

---

## Materiales y fuentes bibliográficas

Los dos PDF del docente y las anotaciones personales constituyen la base de los apuntes. Las fuentes técnicas complementarias permiten contrastar las características de los componentes y las interfaces utilizadas.

- **Referencias:** consultar [Fuentes.md](Fuentes.md), con bibliografía numerada y su relación con cada tema.
- **Lectura del código:** distinguir los sketches independientes de los fragmentos que requieren integración y revisar las condiciones de hardware indicadas.
