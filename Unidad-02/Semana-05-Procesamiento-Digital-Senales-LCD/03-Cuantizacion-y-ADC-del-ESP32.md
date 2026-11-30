# Cuantización y ADC del ESP32

[Índice de la semana](README.md) · [Siguiente: sensor LM35](04-Sensor-LM35-y-Adquisicion-de-Temperatura.md)

## Resolución y niveles

La **cuantización** asigna cada muestra a un nivel discreto. Con $N$ bits:

$$
L=2^N,\qquad \text{códigos}=0\ldots(2^N-1).
$$

En el **ESP32 clásico**, el ADC SAR de 12 bits tiene **4096 niveles**, codificados de **0 a 4095**. SAR significa aproximaciones sucesivas: el conversor determina los bits mediante comparaciones.

El tamaño de paso ideal o **LSB** se estima como:

$$
q=\frac{V_{FS}}{2^N}.
$$

Con el modelo docente de $V_{FS}=1100\,\mathrm{mV}$:

$$
q=\frac{1100}{4096}\approx0{,}269\,\mathrm{mV}.
$$

El divisor **4096** cuenta intervalos del modelo ideal; **4095** es el código máximo. El error ideal de redondeo es de hasta $\pm q/2$, sin saturación. **Resolución no equivale a exactitud:** el ruido, la no linealidad y la calibración también afectan la medida.

## ADC1 y ADC2

| Unidad | Canales del ESP32 clásico | Consideración |
|---|---|---|
| ADC1 | 8: GPIO32–GPIO39 | Preferible si se usa Wi-Fi; no todos los pines están expuestos en cada placa |
| ADC2 | 10: GPIO0, 2, 4, 12–15 y 25–27 | Comparte recursos con Wi-Fi; puede impedir o limitar la adquisición |

En esta práctica se utiliza **GPIO34 = ADC1_CH6**, que es solo de entrada. Varios pines de ADC2 también intervienen en el arranque.

## Atenuación y rango medible

La referencia interna nominal es aproximadamente **1,1 V**, distinta de la alimentación de 3,3 V. La atenuación reduce el voltaje que llega internamente al conversor y amplía su rango de entrada.

| Ajuste Arduino | Rango medible documentado para ESP32 |
|---|---|
| `ADC_0db` | 100–950 mV |
| `ADC_2_5db` | 100–1250 mV |
| `ADC_6db` | 150–1750 mV |
| `ADC_11db` | 150–3100 mV |

Se elige la menor atenuación que cubra la señal prevista. Estos rangos de [4] no son límites de protección eléctrica ni garantizan exactitud en los extremos.

> **Corrección de las anotaciones:** el ADC no aplica universalmente la relación `lectura × 3.3 / 4095`. El rango depende de la atenuación; 4095 puede indicar saturación y no demuestra una entrada exacta de 3,3 V. La atenuación tampoco vuelve tolerante a 5 V al GPIO.

## Lectura y calibración

- `analogReadResolution(12)`: fija la resolución de lectura.
- `analogSetPinAttenuation(pin, ADC_0db)`: selecciona la atenuación del canal.
- `analogRead(pin)`: devuelve el código crudo.
- `analogReadMilliVolts(pin)`: devuelve una conversión calibrada en milivoltios.

La calibración utiliza los datos disponibles del chip; si faltan determinados datos eFuse puede recurrir a una referencia estimada. No elimina todos los errores de medida.

**Base de clase:** [1], pp. 16–30; [3], apartados de ADC y LSB. **Verificación:** [4]–[6] y [13], cap. 3. Véase [Fuentes](../Fuentes.md).
