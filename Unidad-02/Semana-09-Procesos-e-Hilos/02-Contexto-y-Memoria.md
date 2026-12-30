# 02 · Contexto y memoria de un hilo

[Índice semanal](README.md) · [Anterior](01-Procesos-e-Hilos.md) · [Siguiente](03-Concurrencia-y-Paralelismo.md)

Dos hilos pueden ejecutar la misma función y encontrarse en líneas distintas. Cada uno conserva un **contexto** con su punto de ejecución, sus registros y el puntero a su pila.

```cpp
int ultimaMuestra;

void procesar(int lectura) {
  int corregida = lectura + 2;
  ultimaMuestra = corregida;
}
```

| Elemento | Alcance durante dos llamadas concurrentes |
|---|---|
| `lectura` | Cada llamada recibe su argumento. |
| `corregida` | Cada llamada calcula su propio resultado local. |
| `ultimaMuestra` | Ambas llamadas escriben el mismo objeto global. |

El fragmento ilustra un acceso sin protección. Dos escrituras simultáneas sobre el entero compartido producen una carrera de datos en C++.

## Presupuesto de RAM

Si adquisición, control y pantalla reservan 2, 2 y 4 KiB de pila, respectivamente, las pilas suman **8 KiB**. A esa cantidad se agregan estructuras de control, búferes y datos globales. Un arreglo local grande aumenta el espacio que necesita cada invocación activa.

---

**Referencia técnica** · [Arpaci-Dusseau y Arpaci-Dusseau · Concurrency: An Introduction](https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf) · [Zephyr · Threads](https://docs.zephyrproject.org/latest/kernel/services/threads/index.html)
