# Muestreo, Nyquist y aliasing

[Índice de la semana](README.md) · [Siguiente: cuantización y ADC](03-Cuantizacion-y-ADC-del-ESP32.md)

## Período y frecuencia

Una **muestra** es el valor observado en un instante. El **muestreo uniforme** obtiene muestras separadas por el mismo período:

$$
t_n=nT_s,\qquad x[n]=x(nT_s),\qquad f_s=\frac{1}{T_s}.
$$

$T_s$ se expresa en segundos y $f_s$ en muestras por segundo o Hz.

| $T_s$ | Conversión a segundos | $f_s$ |
|---|---|---|
| 100 ms | 0,1 s | 10 Hz |
| 250 ms | 0,25 s | 4 Hz |

La frecuencia de muestreo describe cuántas lecturas se toman; no es la frecuencia de la señal medida.

## Condición de Nyquist

Para representar una señal limitada en banda, la condición utilizada en clase es:

$$
f_s>2f_{max}.
$$

$f_{max}$ es la componente de mayor frecuencia que se desea conservar. Para una señal de **3 Hz** se requiere $f_s>6\,\mathrm{Hz}$; en la práctica se deja margen para el filtrado analógico. La frecuencia $f_s/2$ es el límite de Nyquist del muestreo elegido.

## Aliasing

Si entran componentes por encima de ese límite, pueden aparecer como frecuencias más bajas. Para una sinusoide:

$$
f_{alias}=|f-kf_s|,\qquad 0\leq f_{alias}\leq\frac{f_s}{2},
$$

donde se elige el entero $k$ que sitúa el resultado en ese intervalo; **no es siempre 1**.

**Ejemplo del PDF:** $T_s=250\,\mathrm{ms}$ implica $f_s=4\,\mathrm{Hz}$. Una señal de 3 Hz se observa como $|3-1\times4|=1\,\mathrm{Hz}$.

Un **filtro antialiasing analógico**, colocado antes del ADC, atenúa las componentes demasiado rápidas. Filtrar después de digitalizar no recupera la información que el aliasing ya mezcló.

## Elección para la temperatura

El material propone **10 Hz** para disponer de muestras que después se promedian. El intervalo debe mantenerse regular; actualizar la LCD no debe gobernar la adquisición.

> **Precisión sobre la diapositiva 15:** afirmar solamente que la señal cambia a menos de 1 Hz no demuestra que muestrear a 1 Hz sea suficiente. Para esa tasa se necesita $f_{max}<0{,}5\,\mathrm{Hz}$. También deben considerarse el ruido y el acondicionamiento de entrada.

**Base de clase:** [1], pp. 8–15; [3], apartados de muestreo y Nyquist. **Verificación:** [13], cap. 3. Véase [Fuentes](../Fuentes.md).
