# Procesamiento digital de señales

[Índice de la semana](README.md) · [Siguiente: muestreo](02-Muestreo-Nyquist-y-Aliasing.md)

## Señales analógicas y digitales

Una **señal analógica** representa una magnitud mediante valores continuos, como el voltaje que entrega un sensor de temperatura. Para procesarla en el ESP32 se obtiene una secuencia de muestras numéricas.

| Concepto | Qué representa |
|---|---|
| Señal analógica $x(t)$ | Amplitud que puede variar continuamente con el tiempo |
| Señal muestreada $x[n]$ | Valores tomados en instantes separados |
| Señal digitalizada | Muestras cuantizadas y representadas mediante códigos binarios |

**Muestrear** discretiza el tiempo; **cuantizar** discretiza la amplitud. Son operaciones distintas. El LM35 entrega un voltaje analógico: los escalones numéricos aparecen en la conversión ADC, no porque el sensor mida únicamente grados enteros.

## Cadena de digitalización

1. **Sensor:** transforma la temperatura en voltaje.
2. **Acondicionamiento analógico:** adapta el nivel y limita el ruido o las frecuencias que llegan al ADC.
3. **Muestreo:** toma un valor cada período $T_s$.
4. **Cuantización y codificación:** asigna un nivel y lo expresa como un número binario.
5. **Procesamiento:** convierte unidades, filtra y aplica una regla de decisión.
6. **Salida:** presenta el resultado en una LCD, activa un indicador o transmite datos.

El **DSP** (*Digital Signal Processing*) comprende las operaciones sobre esas muestras. El ADC realiza la adquisición; el programa trabaja con sus resultados.

## Ventajas y límites

- **Reprogramabilidad:** se modifican filtros y decisiones mediante código.
- **Repetibilidad:** una misma operación y los mismos datos producen el mismo resultado.
- **Tratamiento del ruido:** permite reducir componentes no deseadas y almacenar o transmitir datos con facilidad.

> **Precisión:** trabajar con números no elimina el ruido del sensor, los errores del ADC ni la información perdida al muestrear y cuantizar. La resolución del ADC y el ancho de palabra del procesador son características diferentes.

**Base de clase:** [1], pp. 3–7; [3], apartados de señales y cadena de digitalización. **Complemento:** [13], cap. 3. Véase [Fuentes](../Fuentes.md).
