# Filtrado digital y promedio móvil

[Índice de la semana](README.md) · [Siguiente: histéresis](06-Histeresis-y-Toma-de-Decisiones.md)

## Ruido y media móvil

El ruido introduce variaciones que no representan necesariamente cambios de temperatura. Una **media móvil** suaviza la lectura promediando las últimas $N$ muestras:

$$
y[n]=\frac{1}{N}\sum_{k=0}^{N-1}x[n-k].
$$

$x[n]$ es la entrada, $y[n]$ la salida filtrada y $N$ el tamaño de ventana. En la práctica, **$N=10$ y $f_s=10\,\mathrm{Hz}$** permiten renovar diez muestras en aproximadamente un segundo.

## Búfer circular

Un arreglo conserva la ventana y un índice señala la muestra más antigua. Para cada nueva lectura:

1. Restar de la suma el valor que sale.
2. Guardar y sumar la muestra nueva.
3. Avanzar el índice; al llegar a $N$, volver a cero.
4. Dividir por la cantidad de muestras válidas.

Así se evita sumar el arreglo completo en cada actualización.

**Fragmento reutilizable:** recibe milivoltios y devuelve milivoltios promediados. Se llama una vez por muestra, desde `loop()`.

```cpp
constexpr uint8_t N = 10;
uint16_t muestras[N] = {};
uint8_t indice = 0;
uint8_t cantidad = 0;
uint32_t suma = 0;

float filtrarMv(uint16_t nuevaMv) {
  suma -= muestras[indice];
  muestras[indice] = nuevaMv;
  suma += nuevaMv;
  indice = (indice + 1) % N;
  if (cantidad < N) ++cantidad;
  return suma / static_cast<float>(cantidad);
}
```

Durante el arranque se divide por las muestras recibidas, evitando que los ceros iniciales falseen el promedio. Con la ventana llena se aplica la fórmula de $N$ muestras. La suma entera evita acumular redondeos de coma flotante; debe dimensionarse para $N$ veces el máximo de entrada.

El resultado se convierte a temperatura con la relación del [LM35](04-Sensor-LM35-y-Adquisicion-de-Temperatura.md).

## Ventajas y limitaciones

- **Ventajas:** implementación sencilla, poca memoria y reducción de fluctuaciones rápidas.
- **Limitaciones:** suaviza también cambios reales y conserva parte del efecto de un pico; no identifica automáticamente datos falsos ni corrige descalibración.

Una ventana mayor suaviza más, pero responde más lentamente. El orden de tiempo para renovar toda la ventana es $NT_s$. No debe confundirse con el **retardo de grupo** de la media móvil con ventana llena:

$$
\tau_g=\frac{N-1}{2}T_s.
$$

Para $N=10$ y $T_s=0{,}1\,\mathrm{s}$, la renovación ronda 1 s y el retardo de grupo es 0,45 s.

## FIR, IIR y FFT

| Recurso | Idea principal |
|---|---|
| FIR | Combina un número finito de muestras de entrada; la media móvil es un FIR con pesos iguales |
| IIR | Incluye realimentación de salidas previas; puede lograr respuestas eficientes, pero exige revisar estabilidad y coeficientes |
| FFT | Calcula eficientemente la transformada discreta de Fourier para analizar componentes de frecuencia; no elimina ruido por sí sola |

La suma ponderada de un FIR es una **convolución discreta**. Aunque el código optimiza la media mediante una suma acumulada, su respuesta sigue siendo FIR. La FFT mencionada en las anotaciones pertenece al análisis espectral, no al cálculo del promedio.

**Base de clase:** [1], pp. 37–39; [3], apartados de filtrado, FIR, IIR y FFT. **Complemento:** [13], caps. 12, 14, 15 y 19. Véase [Fuentes](../Fuentes.md).
