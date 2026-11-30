# Comunicación I2C y programación LCD

[Índice de la semana](README.md) · [Tema anterior: LCD y HD44780](07-Pantallas-LCD-16x2-y-Controlador-HD44780.md)

## Adaptador PCF8574 y bus I2C

El **PCF8574** es un expansor de ocho E/S que conecta el bus I2C con las señales paralelas del HD44780. En el adaptador habitual se utiliza el modo de 4 bits; el mapeo de sus salidas debe coincidir con la biblioteca.

- **SDA:** transporta los datos.
- **SCL:** proporciona el reloj generado por el controlador del bus.
- Varios dispositivos pueden compartir las líneas si sus direcciones no entran en conflicto.

Las direcciones de **7 bits** son 0x20–0x27 para PCF8574 y 0x38–0x3F para PCF8574A, según A0–A2. **0x27 y 0x3F son frecuentes, no universales.**

## Conexiones y niveles

En el ESP32 genérico se usan **GPIO21 para SDA** y **GPIO22 para SCL**. Además se necesitan alimentación y masa común.

| Módulo LCD a 5 V | Conexión |
|---|---|
| VCC | Fuente de 5 V adecuada |
| GND | Masa común |
| SDA | GPIO21 mediante conversor bidireccional de nivel |
| SCL | GPIO22 mediante conversor bidireccional de nivel |

> **Corrección técnica de [2], p. 23:** si las resistencias *pull-up* del adaptador elevan SDA y SCL a 5 V, no conectar esas líneas directamente al ESP32. Una corriente pequeña no hace tolerante a 5 V al GPIO. Usar un conversor apropiado para I2C, con pull-ups a 3,3 V y 5 V en sus respectivos lados. Cambiar solo las pull-ups a 3,3 V tampoco garantiza el nivel alto del PCF8574 alimentado a 5 V, cuyo mínimo es $0{,}7V_{CC}$ [6], [9].

## Escáner I2C

**Sketch independiente:** identifica direcciones que responden; no demuestra por sí solo que el dispositivo sea una LCD.

```cpp
#include <Wire.h>

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);
  Wire.setClock(100000);
  uint8_t encontrados = 0;
  for (uint8_t direccion = 0x08; direccion <= 0x77; ++direccion) {
    Wire.beginTransmission(direccion);
    if (Wire.endTransmission() == 0) {
      Serial.printf("Respuesta en 0x%02X\n", direccion);
      ++encontrados;
    }
  }
  Serial.printf("Dispositivos encontrados: %u\n", encontrados);
}

void loop() {}
```

Se evitan las direcciones reservadas y se usa **100 kHz**, compatible con el PCF8574. Si no hay respuesta, revisar alimentación, niveles y cableado antes de cambiar el código LCD.

## Biblioteca y funciones

El material utiliza **LiquidCrystal_I2C**. Los fragmentos siguientes siguen la API de la distribución de Frank de Brabander enlazada en [12]. Existen bibliotecas homónimas con inicialización y mapeos distintos; comprobar la instalada y su compatibilidad con Arduino-ESP32.

| Llamada | Uso |
|---|---|
| `LiquidCrystal_I2C lcd(0x27, 16, 2)` | Declara dirección y dimensiones |
| `lcd.init()` | Inicializa el controlador |
| `lcd.backlight()` / `lcd.noBacklight()` | Controla la luz |
| `lcd.setCursor(col, fila)` | Selecciona la posición |
| `lcd.print(valor)` | Escribe texto o números |
| `lcd.clear()` | Borra la pantalla; evitarlo en cada actualización |
| `lcd.createChar(indice, patron)` / `lcd.write(codigo)` | Define y muestra un carácter de CGRAM |

## Actualizar sin parpadeos ni restos

Escribir las etiquetas una vez y sobrescribir los valores con **ancho fijo**. De lo contrario, pasar de `25.10` a `9.5` puede dejar caracteres anteriores. `clear()` en cada vuelta produce intervalos en blanco.

**Fragmento de presentación:** llamar a `iniciarLCD()` desde `setup()` y a `mostrarLCD()` con la temperatura filtrada y el estado de histéresis. El escáner anterior se ejecuta por separado. Sustituir 0x27 por la dirección comprobada.

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <stdio.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);
uint8_t grado[8] = {0x06, 0x09, 0x09, 0x06, 0, 0, 0, 0};

void iniciarLCD() {
  Wire.begin(21, 22);
  lcd.init();
  Wire.setClock(100000);
  lcd.backlight();
  lcd.createChar(0, grado);
  lcd.setCursor(0, 0);
  lcd.print("Temp:");
  lcd.setCursor(0, 1);
  lcd.print("Alarma:");
}

void mostrarLCD(float temperaturaC, bool alarma) {
  char campo[7];
  snprintf(campo, sizeof(campo), "%6.1f", temperaturaC);
  lcd.setCursor(6, 0);
  lcd.print(campo);
  lcd.write(static_cast<uint8_t>(0));
  lcd.print("C");
  lcd.setCursor(8, 1);
  lcd.print(alarma ? "SI" : "NO");
}
```

El campo ocupa seis columnas para el intervalo térmico de esta práctica. El patrón tiene ocho filas y usa cinco bits por fila; ocupa la posición 0 de las ocho disponibles en CGRAM. Se carga después de inicializar y debe recrearse tras perder alimentación. `write(0)` envía el código del carácter; `print(0)` imprimiría el número cero.

Actualizar la pantalla a una cadencia útil para la lectura, sin interferir con el muestreo. Apagar la retroiluminación cuando no se necesita reduce el consumo.

**Base de clase:** [2], pp. 18–31; [3], apartados de I2C y biblioteca LCD. **Verificación:** [6] y [8]–[12]. Véase [Fuentes](../Fuentes.md).
