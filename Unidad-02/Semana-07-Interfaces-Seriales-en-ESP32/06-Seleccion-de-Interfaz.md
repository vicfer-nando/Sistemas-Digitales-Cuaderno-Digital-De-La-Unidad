# 06 · Selección de la interfaz

[Índice semanal](README.md) · [Anterior](05-Modos-y-Transferencias-SPI.md)

Un equipo puede registrar mediciones por UART, consultar sensores por I2C y actualizar una pantalla por SPI. La elección depende de cuántos pines quedan libres y de la cantidad de datos que debe mover cada enlace.

| Necesidad | Interfaz | Condición de diseño |
|---|---|---|
| Enviar registros al computador | UART | Ajustar la velocidad del monitor y el tamaño de los mensajes. |
| Leer cinco sensores con dos GPIO | I2C | Cada sensor necesita una dirección distinta en el mismo segmento. |
| Redibujar una pantalla a color | SPI | Verificar la frecuencia máxima del controlador de pantalla. |

## Tiempo de refresco

Una imagen de 128 × 160 píxeles a 16 bits por píxel ocupa **40 960 bytes**. Si el enlace SPI trabaja a 8 MHz, transferir solo los píxeles requiere:

$$
t = (128 × 160 × 16) / 8\,000\,000 = 40{,}96\ \mathrm{ms}
$$

El límite ideal es de unos **24,4 cuadros/s**. Los comandos y las pausas reducen esa cifra. Si cambia únicamente la lectura de temperatura, redibujar el rectángulo de los dígitos reduce el tráfico.

---

**Referencia técnica** · [Espressif · Serial (UART)](https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/serial.html) · [Espressif · I2C](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2c.html) · [Espressif · SPI](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/spi.html)
