# Semana 5 · Procesamiento digital de señales y pantallas LCD

[Índice de la unidad](../README.md) · [Semana anterior](../../Unidad-01/Semana-04-Interrupciones/README.md) · [Fuentes](../Fuentes.md)

La meta es adquirir la temperatura con un LM35, procesar las muestras y presentar el resultado en una LCD 16x2. Los ejemplos se refieren al **ESP32 clásico con módulo WROOM y Arduino-ESP32 3.x**; los pines y rangos no se trasladan automáticamente a otras variantes.

## Apuntes de la semana

1. [Procesamiento digital de señales](01-Procesamiento-Digital-de-Senales.md): señales, ventajas y cadena de digitalización.
2. [Muestreo, Nyquist y aliasing](02-Muestreo-Nyquist-y-Aliasing.md): período, frecuencia y condiciones de adquisición.
3. [Cuantización y ADC del ESP32](03-Cuantizacion-y-ADC-del-ESP32.md): resolución, LSB, canales, atenuación y calibración.
4. [Sensor LM35 y adquisición de temperatura](04-Sensor-LM35-y-Adquisicion-de-Temperatura.md): conversión de unidades, conexiones y lectura periódica.
5. [Filtrado digital y promedio móvil](05-Filtrado-Digital-y-Promedio-Movil.md): ventana de muestras, búfer circular, retardo y nociones de FIR, IIR y FFT.
6. [Histéresis y toma de decisiones](06-Histeresis-y-Toma-de-Decisiones.md): umbrales y conservación del estado.
7. [Pantallas LCD 16x2 y controlador HD44780](07-Pantallas-LCD-16x2-y-Controlador-HD44780.md): memorias, señales de control y conexión paralela.
8. [Comunicación I2C y programación LCD](08-Comunicacion-I2C-y-Programacion-LCD.md): PCF8574, escáner, biblioteca, actualización y caracteres personalizados.

## Autoevaluación

- ¿Qué diferencia hay entre resolución del ADC, exactitud y frecuencia de muestreo?
- ¿Por qué una media móvil y la histéresis cumplen funciones diferentes?
- ¿Cómo se comprueba la dirección I2C y por qué deben revisarse sus niveles eléctricos?

## Repaso de la semana

- Adquirir una señal exige elegir tanto el intervalo temporal como el rango de entrada.
- El procesamiento combina conversión de unidades, filtrado y una decisión con estado.
- La presentación de datos debe respetar la organización de la LCD y el ritmo de adquisición.
- Los fragmentos señalados se integran en su contexto; los sketches independientes no se concatenan.
- Las citas [1]–[13] se resuelven en las fuentes de la unidad y distinguen material docente de verificación técnica.
