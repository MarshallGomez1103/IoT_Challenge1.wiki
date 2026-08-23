# 6. Configuración experimental y validación

## 6.1. Objetivo de la validación

La validación experimental busca comprobar que WMS adquiere correctamente las variables del entorno, estima el nivel de agua a partir de la distancia medida y genera una alerta local cuando se presenta una condición de posible escasez.

También se verificará que la pantalla LCD, el LED RGB, el buzzer y el botón funcionen de forma integrada con el ESP32.

## 6.2. Configuración experimental

El prototipo se prueba sobre un recipiente con agua. El sensor ultrasónico se ubica sobre la superficie del recipiente y mide la distancia hasta el agua. Esta distancia se utiliza para estimar el nivel disponible.

| Elemento | Configuración durante la prueba |
|---|---|
| Recipiente | Contenedor con agua que representa un punto de almacenamiento. |
| Sensor ultrasónico | Ubicado sobre el recipiente, orientado hacia la superficie del agua. |
| ESP32 | Conectado a sensores, pantalla LCD, LED RGB, buzzer y botón. |
| Pantalla LCD | Muestra las variables y el estado de alerta. |
| LED RGB y buzzer | Generan las alertas visual y sonora. |
| Variables ambientales | Temperatura, humedad, presión y luz, medidas durante la prueba. |

> [!CAUTION]
> **Pendiente por completar:** registrar altura interna del recipiente, distancia del sensor al fondo, posición definitiva del sensor y fuente de alimentación utilizada.

## 6.3. Variables observadas

| Variable | Unidad | Instrumento o fuente |
|---|---|---|
| Distancia sensor-agua | cm | HC-SR04 |
| Nivel de agua estimado | cm | Cálculo a partir de la distancia medida |
| Temperatura | °C | DHT22 |
| Humedad relativa | % | DHT22 |
| Presión atmosférica | hPa | BMP180 |
| Irradiancia estimada | W/m² | Fotoresistor y cálculo configurado |
| Estado de alerta | Activa / inactiva | LCD, LED RGB y buzzer |

## 6.4. Protocolo de pruebas

| ID | Caso de prueba | Procedimiento | Resultado esperado |
|---|---|---|---|
| CP-01 | Encendido inicial | Encender el prototipo y esperar la inicialización de sensores. | La LCD indica que los sensores están listos y no se presentan errores de inicialización. |
| CP-02 | Lectura de variables | Observar los valores mostrados durante el funcionamiento. | Se visualizan distancia, presión, temperatura, humedad e irradiancia estimada. |
| CP-03 | Cambio de pantallas | Presionar el botón de usuario. | La LCD cambia entre las tres vistas disponibles. |
| CP-04 | Nivel sin condición crítica | Mantener el agua por encima del nivel crítico definido. | No se activa la alerta visual ni sonora. |
| CP-05 | Condición de escasez | Disminuir el nivel de agua hasta que la distancia supere el umbral crítico. | La LCD muestra alerta, el LED alterna rojo y azul, y el buzzer emite sonido intermitente. |
| CP-06 | Recuperación | Aumentar el nivel de agua por encima de la condición crítica. | La alerta se desactiva y el sistema vuelve a mostrar las variables correspondientes. |

> [!CAUTION]
> **Pendiente por completar:** ejecutar CP-04, CP-05 y CP-06 después de ajustar el umbral de escasez en el código final.

## 6.5. Criterios de validación

La solución se considerará validada para esta entrega si:

- El ESP32 adquiere y muestra las variables esperadas.
- El botón permite navegar por las pantallas de la LCD.
- La distancia medida representa cambios consistentes en el nivel de agua.
- La alerta se activa únicamente cuando la distancia supera el umbral crítico definido.
- La alerta visual, sonora y el mensaje en pantalla se presentan de forma simultánea.
- La demostración se registra en el video requerido para la entrega.

## 6.6. Evidencias de validación

> [!CAUTION]
> **Pendiente por completar:** agregar fotografías de cada prueba, tabla de datos observados, enlace al video demostrativo y fecha de realización de las pruebas.