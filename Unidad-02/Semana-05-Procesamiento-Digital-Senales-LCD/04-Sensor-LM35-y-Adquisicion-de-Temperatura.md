# Sensor LM35 y adquisición de temperatura

[Índice de la semana](README.md) · [Siguiente: filtrado digital](05-Filtrado-Digital-y-Promedio-Movil.md)

## Voltaje proporcional a la temperatura

El **LM35** es un sensor analógico con sensibilidad nominal de **10 mV/°C**:

$$
V_{out}[\mathrm{mV}]=10\,T[{}^\circ\mathrm{C}],
\qquad
T[{}^\circ\mathrm{C}]=\frac{V_{out}[\mathrm{mV}]}{10}.
$$

**Ejemplo del material:** 213 mV corresponden a 21,3 °C. En C++, dividir por `10.0f` conserva la parte decimal; `213 / 10` con enteros produce 21.

La sensibilidad no es la exactitud. El error admisible y el intervalo térmico dependen de la variante del LM35 y del montaje. La conexión básica del fabricante está prevista para temperaturas positivas, desde aproximadamente 2 °C.

## Conexiones de la práctica

| Terminal LM35 | Conexión |
|---|---|
| $+V_S$ | Alimentación regulada de 5 V; VIN solo si la placa ofrece allí ese voltaje |
| $V_{out}$ | GPIO34 del ESP32 clásico |
| GND | Masa común con el ESP32 |

El LM35 requiere al menos **4 V** de alimentación. Alimentarlo desde 3V3 queda fuera de su especificación, aunque su salida de señal sea mucho menor que 5 V. Identificar los terminales en la hoja de datos del encapsulado concreto antes de conectarlo.

Con `ADC_0db`, los 100–950 mV documentados equivalen aproximadamente a **10–95 °C**: cubren el entorno de aula propuesto. Para temperaturas fuera de ese intervalo debe revisarse el rango del ADC y la variante del sensor; no basta con extrapolar la fórmula.

## Adquisición periódica

**Sketch independiente para Arduino-ESP32 3.x**, sin filtrado ni LCD:

```cpp
constexpr uint8_t PIN_LM35 = 34;
constexpr uint32_t TS_MS = 100;
uint32_t anterior = 0;

void setup() {
  Serial.begin(115200);
  analogReadResolution(12);
  analogSetPinAttenuation(PIN_LM35, ADC_0db);
}

void loop() {
  const uint32_t ahora = millis();
  if (ahora - anterior < TS_MS) return;
  anterior = ahora;

  const uint32_t milivoltios = analogReadMilliVolts(PIN_LM35);
  const float temperaturaC = milivoltios / 10.0f;
  Serial.println(temperaturaC, 1);
}
```

El ejemplo se aproxima a **10 muestras/s** mientras `loop()` permanezca disponible. No garantiza muestreo exacto: bloqueos y otras tareas introducen retrasos.

## Ruido y acondicionamiento

Usar conexiones cortas, masa común y desacoplo de alimentación. Espressif contempla un condensador de 100 nF en la entrada ADC; sin embargo, el LM35 tiene capacidad limitada para manejar cargas capacitivas. Si se añade filtrado capacitivo a su salida, aplicar el aislamiento o la red recomendada por TI, en lugar de conectar cualquier condensador directamente.

**Base de clase:** [1], pp. 30–36; [3], apartados de sensor y conversión de unidades. **Verificación:** [4], [5] y [7], secciones 6 y 8.1.1. Véase [Fuentes](../Fuentes.md).
