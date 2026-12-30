# 04 · Lectura de un sensor con Wire

[Índice semanal](README.md) · [Anterior](03-Transacciones-I2C.md) · [Siguiente](05-Modos-y-Transferencias-SPI.md)

La biblioteca `Wire` recibe la **dirección de 7 bits**. Para el sensor del ejemplo se pasa `0x48`. La biblioteca incorpora el bit de lectura o escritura al transmitir.

```cpp
#include <Wire.h>

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22, 100000);
}

void loop() {
  const uint8_t sensor = 0x48;
  Wire.beginTransmission(sensor);
  Wire.write(0x01);
  if (Wire.endTransmission(false) != 0) {
    Serial.println("Error al seleccionar el registro");
  } else if (Wire.requestFrom(sensor, (size_t)1, true) == 1) {
    Serial.println(Wire.read(), HEX);
  } else {
    Serial.println("Sin datos");
  }
  delay(500);
}
```

El argumento `false` mantiene la transacción abierta para la lectura con inicio repetido. El programa solo imprime un dato cuando recibe el byte solicitado.

**Límite del ejemplo.** La dirección y el registro son ilustrativos. El tamaño, el orden de los bytes y la conversión a unidades físicas dependen del sensor. Un valor hexadecimal por sí solo no expresa una temperatura.

---

**Referencia técnica** · [Espressif · I2C](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2c.html) · [NXP · Especificación del bus I2C](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)
