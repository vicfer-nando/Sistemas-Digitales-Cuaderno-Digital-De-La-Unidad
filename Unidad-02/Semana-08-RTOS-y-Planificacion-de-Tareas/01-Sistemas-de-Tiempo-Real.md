# 01 · Sistemas de tiempo real

[Índice semanal](README.md) · [Siguiente](02-Del-Bucle-a-las-Tareas.md)

En un sistema de tiempo real importa tanto el resultado como el instante en que está disponible. Una lectura de temperatura correcta puede llegar demasiado tarde para evitar el sobrecalentamiento.

| Requisito temporal | Consecuencia de llegar tarde | Ejemplo |
|---|---|---|
| Estricto (*hard*) | Se incumple una condición esencial del sistema. | Cortar la alimentación antes del límite de protección. |
| Firme (*firm*) | El resultado pierde su utilidad, aunque se toleren fallos aislados. | Descartar una muestra que ya fue sustituida. |
| Flexible (*soft*) | Disminuye la calidad del servicio. | Actualizar tarde el valor de la pantalla. |

## Determinismo

Un controlador debe responder en **5 ms**. Si tarda 1 ms en promedio, pero llega a 8 ms cuando la pantalla está ocupada, el promedio oculta un incumplimiento. Para justificar el diseño interesa acotar la respuesta en el peor caso.

Un RTOS decide qué tarea se ejecuta y proporciona mecanismos de espera. Cumplir el plazo también depende de las prioridades, las interrupciones y el tiempo que cada tarea retiene los recursos.

---

**Referencia técnica** · [FreeRTOS · RTOS Fundamentals](https://education.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals)
