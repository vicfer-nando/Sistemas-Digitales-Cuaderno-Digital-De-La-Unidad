# Sistemas Digitales · Unidad 2

**Procesamiento de señales, comunicación serial y sistemas de tiempo real con ESP32**

[Portada del cuaderno](../README.md) · [Índice de la Semana 05](Semana-05-Procesamiento-Digital-Senales-LCD/README.md) · [Índice de la Semana 06](Semana-06-Comunicacion-Serial/README.md) · [Índice de la Semana 07](Semana-07-Interfaces-Seriales-en-ESP32/README.md) · [Índice de la Semana 08](Semana-08-RTOS-y-Planificacion-de-Tareas/README.md) · [Índice de la Semana 09](Semana-09-Procesos-e-Hilos/README.md) · [Fuentes bibliográficas](Fuentes.md)

## Presentación de la unidad

Esta unidad estudia cómo una magnitud física se convierte en información que un microcontrolador puede procesar y mostrar. El recorrido comprende la adquisición de señales analógicas, su tratamiento digital, la presentación de resultados en una pantalla alfanumérica y la comunicación con dispositivos mediante interfaces seriales.

Los contenidos de la **Semana 05** utilizan como aplicación el monitoreo de temperatura con **LM35, ESP32 clásico y LCD 16x2**. La **Semana 06** desarrolla los fundamentos de comunicación digital y las interfaces **UART, I2C y SPI**.

La **Semana 07** aplica estas interfaces al intercambio de datos. Las **semanas 08 y 09** estudian cómo planificar las tareas de adquisición, control y visualización, y cómo compartir una medición entre hilos.

---

## Semana 05 · Procesamiento digital de señales y pantallas LCD

Los apuntes explican cómo elegir el muestreo y la resolución del ADC, convertir la lectura a temperatura, reducir fluctuaciones y tomar decisiones mediante histéresis. La semana se completa con el controlador HD44780, la interfaz I2C y la programación de la pantalla.

**Organización:** ocho temas numerados, con fórmulas, ejemplos pertinentes y referencias bibliográficas. Los ejemplos se sitúan en el contexto de **Arduino-ESP32 3.x**.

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

### Índice semanal

El [README de la Semana 05](Semana-05-Procesamiento-Digital-Senales-LCD/README.md) reúne la navegación por los temas de la semana.

---

## Semana 06 · Comunicación serial: UART, I2C y SPI

Los apuntes estudian la representación de información, los niveles lógicos y la sincronización, y explican cómo intercambiar datos mediante UART, I2C y SPI en el **ESP32 clásico**.

**Organización:** seis temas numerados, con tablas, fórmulas, un ejemplo breve de UART y referencias a documentación oficial.

### Temario y acceso directo

| N.º | Tema | Contenidos principales |
|---|---|---|
| **01** | [Fundamentos de comunicación digital](Semana-06-Comunicacion-Serial/01-Fundamentos-Comunicacion-Digital.md) | Bits, bytes, niveles lógicos, tierra común, protocolo, trama y búfer. |
| **02** | [Comunicación síncrona y asíncrona](Semana-06-Comunicacion-Serial/02-Comunicacion-Sincrona-y-Asincrona.md) | Reloj, sincronización, baudios y tiempo de bit. |
| **03** | [Protocolo UART](Semana-06-Comunicacion-Serial/03-Protocolo-UART.md) | Conexiones TX/RX, trama 8N1, UART del ESP32 y ejemplo a 9600 baudios. |
| **04** | [Protocolo I2C](Semana-06-Comunicacion-Serial/04-Protocolo-I2C.md) | SDA/SCL, direcciones de 7 bits, ACK/NACK y resistencias pull-up. |
| **05** | [Protocolo SPI](Semana-06-Comunicacion-Serial/05-Protocolo-SPI.md) | MOSI/MISO, SCK, Chip Select, aplicaciones y límites. |
| **06** | [Comparativa de interfaces seriales](Semana-06-Comunicacion-Serial/06-Comparativa-Interfaces-Seriales.md) | Diferencias de conexión, velocidad, selección y uso. |

### Índice semanal

El [README de la Semana 06](Semana-06-Comunicacion-Serial/README.md) reúne los objetivos de aprendizaje y la navegación temática.

---

## Semana 07 · Interfaces seriales en el ESP32

Una letra en el monitor serie, una lectura de sensor y un píxel en pantalla recorren caminos distintos. Los ejemplos siguen los bits desde el programa hasta los pines de un ESP32 clásico con Arduino.

### Temario y acceso directo

| N.º | Tema | Contenidos principales |
|:---:|---|---|
| 01 | [Tramas UART y tiempo de transmisión](Semana-07-Interfaces-Seriales-en-ESP32/01-Tramas-UART.md) | Orden de bits, muestreo y duración de un mensaje. |
| 02 | [Puerto serie y búfer de recepción](Semana-07-Interfaces-Seriales-en-ESP32/02-Puerto-Serie-y-Bufer.md) | Conexiones, eco de bytes y capacidad de recepción. |
| 03 | [Transacciones I2C](Semana-07-Interfaces-Seriales-en-ESP32/03-Transacciones-I2C.md) | Dirección, bit de lectura, ACK y reinicio repetido. |
| 04 | [Lectura de un sensor con Wire](Semana-07-Interfaces-Seriales-en-ESP32/04-Lectura-con-Wire.md) | Selección de registro y control de errores. |
| 05 | [Modos y transferencias SPI](Semana-07-Interfaces-Seriales-en-ESP32/05-Modos-y-Transferencias-SPI.md) | Polaridad, fase, selección y lectura simultánea. |
| 06 | [Selección de la interfaz](Semana-07-Interfaces-Seriales-en-ESP32/06-Seleccion-de-Interfaz.md) | Presupuesto de pines y ancho de banda. |

[Índice de la Semana 07](Semana-07-Interfaces-Seriales-en-ESP32/README.md)

---

## Semana 08 · Sistemas operativos de tiempo real y planificación de tareas

En un controlador de temperatura, medir, activar una alarma y actualizar la pantalla tienen exigencias de tiempo distintas. Un sistema operativo de tiempo real (RTOS) permite organizar el trabajo según los eventos y los plazos de cada tarea.

### Temario y acceso directo

| N.º | Tema | Contenidos principales |
|:---:|---|---|
| 01 | [Sistemas de tiempo real](Semana-08-RTOS-y-Planificacion-de-Tareas/01-Sistemas-de-Tiempo-Real.md) | Plazos, determinismo y consecuencias de un retraso. |
| 02 | [Del bucle principal a las tareas](Semana-08-RTOS-y-Planificacion-de-Tareas/02-Del-Bucle-a-las-Tareas.md) | Ejecución secuencial, esperas y activación por eventos. |
| 03 | [Estados y cambio de contexto](Semana-08-RTOS-y-Planificacion-de-Tareas/03-Estados-y-Cambio-de-Contexto.md) | Disponibilidad de CPU, espera y reanudación. |
| 04 | [Períodos, plazos y latencia](Semana-08-RTOS-y-Planificacion-de-Tareas/04-Periodos-Plazos-y-Latencia.md) | Tiempo de CPU, espera, respuesta y margen. |
| 05 | [Políticas de planificación](Semana-08-RTOS-y-Planificacion-de-Tareas/05-Politicas-de-Planificacion.md) | Cooperación, expropiación y reparto de CPU. |
| 06 | [Cronograma de tareas periódicas](Semana-08-RTOS-y-Planificacion-de-Tareas/06-Cronograma-de-Tareas.md) | Carga de CPU y comprobación de vencimientos. |

[Índice de la Semana 08](Semana-08-RTOS-y-Planificacion-de-Tareas/README.md)

---

## Semana 09 · Procesos e hilos en sistemas embebidos

La adquisición y la pantalla pueden avanzar al mismo tiempo y utilizar una misma medición. La organización de la memoria y las decisiones del planificador determinan qué datos observa cada hilo.

### Temario y acceso directo

| N.º | Tema | Contenidos principales |
|:---:|---|---|
| 01 | [Procesos e hilos](Semana-09-Procesos-e-Hilos/01-Procesos-e-Hilos.md) | Espacio de direcciones, recursos y flujo de ejecución. |
| 02 | [Contexto y memoria de un hilo](Semana-09-Procesos-e-Hilos/02-Contexto-y-Memoria.md) | Pila, variables locales y objetos compartidos. |
| 03 | [Concurrencia y paralelismo](Semana-09-Procesos-e-Hilos/03-Concurrencia-y-Paralelismo.md) | Intercalado, núcleos y afinidad en el ESP32. |
| 04 | [Planificación de hilos](Semana-09-Procesos-e-Hilos/04-Planificacion-de-Hilos.md) | Turnos, bloqueo por entrada y salida y reanudación. |
| 05 | [Condiciones de carrera](Semana-09-Procesos-e-Hilos/05-Condiciones-de-Carrera.md) | Actualización perdida y acceso exclusivo. |
| 06 | [Datos compartidos en el ESP32](Semana-09-Procesos-e-Hilos/06-Datos-Compartidos-en-el-ESP32.md) | Lectura coherente, exclusión mutua y tiempo de bloqueo. |

[Índice de la Semana 09](Semana-09-Procesos-e-Hilos/README.md)

---

## Fuentes bibliográficas

La documentación técnica y las referencias bibliográficas de los temas desarrollados se encuentran disponibles en [Fuentes.md](Fuentes.md).
