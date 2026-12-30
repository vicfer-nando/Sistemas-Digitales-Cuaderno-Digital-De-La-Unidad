# 04 · Planificación de hilos

[Índice semanal](README.md) · [Anterior](03-Concurrencia-y-Paralelismo.md) · [Siguiente](05-Condiciones-de-Carrera.md)

Dos hilos de igual prioridad comparten un núcleo con turnos máximos de **2 ms**. El hilo A requiere 1 ms de CPU para solicitar una medición, espera 3 ms por el sensor y utiliza 1 ms más para procesarla. B necesita 5 ms de CPU para preparar la pantalla.

| Tiempo | Hilo en ejecución | Estado del otro hilo |
|---|---|---|
| 0–1 ms | A solicita la medición. | B está listo. |
| 1–3 ms | B prepara la pantalla. | A espera al sensor. |
| 3–5 ms | B recibe otro turno. | A pasa a listo en 4 ms. |
| 5–6 ms | A procesa el dato. | B espera su turno. |
| 6–7 ms | B termina. | A ha finalizado. |

Se supone que despertar un hilo de igual prioridad no interrumpe el turno vigente. A queda listo en 4 ms y comienza en 5 ms. Su respuesta total es **6 ms**, repartidos entre 2 ms de CPU, 3 ms de espera del periférico y 1 ms en la lista de preparados.

---

**Referencia técnica** · [Zephyr · Scheduling](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html) · [Zephyr · Threads](https://docs.zephyrproject.org/latest/kernel/services/threads/index.html)
