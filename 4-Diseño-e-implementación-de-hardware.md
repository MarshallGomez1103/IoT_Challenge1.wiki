# 4. Diseño e implementación de hardware

## 4.1. Componentes del prototipo

| Componente | Función en WMS |
|---|---|
| ESP32 WROOM-32E | Microcontrolador encargado de adquirir, procesar y controlar el sistema. |
| HC-SR04 | Mide la distancia entre el sensor y la superficie del agua para estimar el nivel. |
| DHT22 | Mide temperatura y humedad relativa. |
| BMP180 | Mide presión atmosférica. |
| Fotoresistor | Proporciona una lectura de luz para estimar la radiación solar. |
| Pantalla LCD 16x2 con módulo I2C | Muestra variables y mensajes de alerta. |
| LED RGB de ánodo común | Genera la alerta visual. |
| Buzzer activo | Genera la alerta sonora. |
| Botón pulsador | Permite cambiar la pantalla mostrada en la LCD. |
| Recipiente con agua | Representa el punto de almacenamiento monitoreado. |

## 4.2. Conexiones principales

| Componente | Conexión al ESP32 | Observación |
|---|---|---|
| HC-SR04 - TRIG | GPIO 18 | Señal de activación del sensor. |
| HC-SR04 - ECHO | GPIO 19 | La señal de retorno utiliza divisor de voltaje para proteger el GPIO del ESP32. |
| DHT22 - DATA | GPIO 27 | Lectura de temperatura y humedad. |
| BMP180 - SDA / SCL | GPIO 21 / GPIO 22 | Bus I2C compartido con la LCD. |
| LCD - SDA / SCL | GPIO 21 / GPIO 22 | Dirección I2C configurada: `0x27`. |
| Fotoresistor - AO | GPIO 34 | Lectura analógica de luz. |
| LED RGB - Rojo | GPIO 25 | El LED es de ánodo común: `LOW` enciende el canal. |
| LED RGB - Verde | GPIO 26 | El LED es de ánodo común: `LOW` enciende el canal. |
| LED RGB - Azul | GPIO 32 | El LED es de ánodo común: `LOW` enciende el canal. |
| Buzzer | GPIO 33 | En el montaje actual, `LOW` activa el sonido. |
| Botón pulsador | GPIO 14 | Configurado con `INPUT_PULLUP`. |

Todos los componentes comparten una referencia de tierra común. El BMP180, fotoresistor, LED RGB y buzzer se conectan a 3.3 V; la LCD y el HC-SR04 se alimentan desde 5 V/VIN.

## 4.3. Arquitectura de conexiones

```mermaid
flowchart TB
    ESP[ESP32 WROOM-32E]

    US[HC-SR04<br/>TRIG: GPIO 18<br/>ECHO: GPIO 19]
    DHT[DHT22<br/>DATA: GPIO 27]
    BMP[BMP180<br/>I2C: GPIO 21 y 22]
    LDR[Fotoresistor<br/>AO: GPIO 34]
    BTN[Botón<br/>GPIO 14]

    LCD[LCD 16x2<br/>I2C: GPIO 21 y 22]
    RGB[LED RGB<br/>GPIO 25, 26 y 32]
    BUZ[Buzzer<br/>GPIO 33]

    US --> ESP
    DHT --> ESP
    BMP --> ESP
    LDR --> ESP
    BTN --> ESP

    ESP --> LCD
    ESP --> RGB
    ESP --> BUZ
```

## 4.4. Medición de nivel de agua

El sensor HC-SR04 se instala sobre el recipiente y mide la distancia hasta la superficie del agua. Esta distancia aumenta cuando el nivel de agua disminuye.

> [!CAUTION]
> **Pendiente por completar:** agregar la altura interna del recipiente (`H_recipiente`), la distancia entre el sensor y el fondo (`D_sensor_fondo`) y las fotografías del montaje real.

La estimación del nivel de agua se expresará a partir de las dimensiones reales del montaje:

`nivel_estimado = D_sensor_fondo - distancia_sensor_agua`

## 4.5. Consideraciones de seguridad eléctrica

El ESP32 trabaja con lógica de 3.3 V. Por esta razón, la señal ECHO del HC-SR04 no debe conectarse directamente al GPIO 19 si el sensor se alimenta a 5 V. Se utiliza un divisor de voltaje para adaptar esa señal y proteger el microcontrolador.

> [!CAUTION]
> **Pendiente por completar:** agregar el esquemático eléctrico final y fotografías donde se observe el divisor de voltaje, la alimentación y el cableado del prototipo.

## 4.6. Alimentación

> [!CAUTION]
> **Pendiente por completar:** documentar la fuente de alimentación utilizada durante las pruebas del prototipo y su forma de conexión.