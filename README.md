# Cuaderno digital de Sistemas Digitales

**Universidad Nacional de Loja · Carrera de Computación**

Este cuaderno reúne y organiza los apuntes de **Sistemas Digitales** como material de consulta, estudio y seguimiento académico. Los contenidos se presentan por unidades, semanas y temas para facilitar una lectura progresiva.

| Información académica | Detalle |
|---|---|
| Asignatura | Sistemas Digitales |
| Estudiante | Victor Fernando Roa Carrión |
| Período académico | Septiembre 2026 – Marzo 2027 |

## Presentación del contenido

Los apuntes relacionan los fundamentos de los microcontroladores con la programación y el uso de periféricos del ESP32. Incluyen conceptos esenciales, fórmulas y ejemplos de código, acompañados de fuentes para contrastar y ampliar lo estudiado.

---

## Organización académica por unidades

La tabla refleja la distribución de las carpetas. La Unidad 2 del sílabo comprende las semanas 07–11. Su carpeta conserva también las semanas 05 y 06.

| Unidad | Semanas | Contenidos | Navegación |
|---|---|---|---|
| **Unidad 1** | 01–04 | Fundamentos de microcontroladores, CPU y memoria; arquitectura y programación del ESP32; temporizadores e interrupciones. | [Consultar Unidad 1](Unidad-01/README.md) |
| **Unidad 2** | 05–11 | Procesamiento digital de señales, adquisición de temperatura con LM35, filtrado, histéresis y visualización en LCD mediante I2C, interfaces UART, I2C y SPI, sistemas de tiempo real, planificación, procesos, hilos y sincronización con FreeRTOS. | [Consultar Unidad 2](Unidad-02/README.md) |

## Estructura del repositorio

La estructura principal distingue la portada del cuaderno, los índices de unidad y las carpetas semanales:

```text
.
├── README.md
├── Unidad-01/
│   ├── README.md
│   ├── FUENTES.md
│   ├── Semana-01-Fundamentos/
│   ├── Semana-02-ESP32/
│   ├── Semana-03-Temporizadores/
│   └── Semana-04-Interrupciones/
└── Unidad-02/
    ├── README.md
    ├── Fuentes.md
    ├── Semana-05-Procesamiento-Digital-Senales-LCD/
    ├── Semana-06-Comunicacion-Serial/
    ├── Semana-07-Interfaces-Seriales-en-ESP32/
    ├── Semana-08-RTOS-y-Planificacion-de-Tareas/
    ├── Semana-09-Procesos-e-Hilos/
    ├── Semana-10-Introduccion-a-FreeRTOS/
    └── Semana-11-Comunicacion-y-Sincronizacion-en-FreeRTOS/
```

Cada semana dispone de un **README como índice** y de **archivos Markdown numerados por tema**. Los nombres descriptivos permiten localizar los apuntes y seguir su orden de estudio.

## Cómo consultar el cuaderno

1. **Elegir una unidad** en la tabla de navegación y revisar su presentación.
2. **Abrir el índice semanal** para acceder a los temas y ejemplos.
3. **Consultar las referencias** en [FUENTES.md de Unidad 1](Unidad-01/FUENTES.md) o [Fuentes.md de Unidad 2](Unidad-02/Fuentes.md), según las citas de los apuntes.

Antes de utilizar un ejemplo de código, revisar la variante del microcontrolador, la versión de la biblioteca y el contexto indicados en el tema.
