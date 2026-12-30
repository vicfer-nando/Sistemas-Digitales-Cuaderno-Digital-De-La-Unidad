# 02 · Del bucle principal a las tareas

[Índice semanal](README.md) · [Anterior](01-Sistemas-de-Tiempo-Real.md) · [Siguiente](03-Estados-y-Cambio-de-Contexto.md)

Un bucle principal ejecuta las operaciones en el orden escrito. Si consulta primero el sensor y después ocupa 40 ms actualizando la pantalla, un evento que aparece al iniciar el refresco puede esperar casi 40 ms hasta la siguiente consulta.

## Descomposición del controlador

| Tarea | Activación | Trabajo |
|---|---|---|
| Adquisición | Cada 10 ms | Leer y validar la muestra. |
| Protección | Al detectar un valor fuera de rango | Cambiar el estado del actuador. |
| Pantalla | Cada 200 ms | Mostrar la última lectura válida. |

Una tarea **periódica** se activa a intervalos regulares. Una tarea **esporádica** responde a eventos con una separación mínima conocida. Para una tarea **aperiódica**, las llegadas pueden carecer de ese límite.

Una espera bloqueante del RTOS permite que otra tarea use el procesador. En cambio, consultar continuamente una bandera consume tiempo de CPU. Si el controlador de pantalla deshabilita la planificación durante toda la transferencia, separar las funciones en tareas apenas ayuda a la alarma.

---

**Referencia técnica** · [FreeRTOS · RTOS Fundamentals](https://education.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals) · [Zephyr · Scheduling](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html)
