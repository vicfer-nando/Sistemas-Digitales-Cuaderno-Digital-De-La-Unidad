# Histéresis y toma de decisiones

[Índice de la semana](README.md) · [Siguiente: LCD 16x2](07-Pantallas-LCD-16x2-y-Controlador-HD44780.md)

## Por qué hacen falta dos umbrales

Una decisión con un único umbral de 27 °C puede alternar continuamente si la lectura fluctúa: 26,9; 27,1; 26,95 °C.

La **histéresis** utiliza un umbral para activar y otro para desactivar. Entre ambos conserva el estado anterior:

| Temperatura filtrada | Decisión del ejemplo de clase |
|---|---|
| $T\geq28\,{}^\circ\mathrm{C}$ | Activar alarma |
| $T\leq26\,{}^\circ\mathrm{C}$ | Desactivar alarma |
| $26<T<28\,{}^\circ\mathrm{C}$ | Mantener el estado |

La banda de histéresis tiene ancho $28-26=2\,{}^\circ\mathrm{C}$.

## Estado persistente

**Fragmento para integrar después del filtrado**, sin manejar directamente un actuador:

```cpp
bool alarma = false;

void actualizarAlarma(float temperaturaC) {
  if (temperaturaC >= 28.0f) {
    alarma = true;
  } else if (temperaturaC <= 26.0f) {
    alarma = false;
  }
}
```

Si la temperatura es 27 °C, la alarma estará activa si antes se alcanzaron 28 °C, y permanecerá apagada si venía de menos de 26 °C. Al arrancar dentro de la banda se conserva la inicialización elegida, aquí `false`.

## Aplicación al control

En una alarma de temperatura alta, la variable persistente puede gobernar un indicador o una solicitud de ventilación. Un control de calefacción necesitaría invertir la lógica.

**Filtrado e histéresis se complementan:** el filtro suaviza las muestras; la histéresis estabiliza la decisión. La banda debe elegirse según el proceso y el ruido observado; no garantiza evitar conmutaciones si las variaciones cruzan ambos límites.

**Base de clase:** [1], p. 40; [3], apartado de decisiones y actuadores. Véase [Fuentes](../Fuentes.md).
