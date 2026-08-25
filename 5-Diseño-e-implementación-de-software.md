# 5. Diseño e implementación de software

## 5.1. Descripción general

El software de WMS se desarrolló para ejecutarse localmente en el ESP32. Su función es adquirir las lecturas de los sensores, procesarlas, presentarlas en la pantalla LCD y activar las alertas físicas cuando se identifica una condición crítica.

La implementación se organiza en módulos funcionales para facilitar la comprensión, el mantenimiento y la validación del sistema.

## 5.2. Módulos de software

| Módulo | Responsabilidad | Funciones principales |
|---|---|---|
| Adquisición de nivel | Obtiene la distancia entre el sensor ultrasónico y la superficie del agua. | `medirDistancia()` |
| Adquisición ambiental | Obtiene temperatura, humedad, presión y lectura analógica de luz. | Lecturas de DHT22, BMP180 y fotoresistor. |
| Procesamiento ambiental | Convierte la lectura del fotoresistor en una estimación de irradiancia. | Cálculo de `proporcionLuz` e `irradiancia`. |
| Lógica de alerta | Decide si se activa o se desactiva la alerta física. | `actualizarAlerta()` y `apagarAlerta()` |
| Interfaz de usuario | Presenta las variables en la LCD. | `mostrarPantalla()` |
| Control de botón | Detecta la pulsación y cambia la pantalla activa. | `revisarBoton()` |
| Inicialización y ciclo principal | Configura periféricos y coordina los módulos. | `setup()` y `loop()` |

## 5.3. Flujo general del programa

```mermaid
flowchart TD
    A[Inicio] --> B[setup: configurar pines, I2C, LCD y sensores]
    B --> C[loop]

    C --> D[Medir distancia al agua]
    D --> E[Leer presión y luz]
    E --> F[Calcular irradiancia estimada]
    F --> G[Leer DHT22 cada 2 segundos]
    G --> H[Evaluar condición de alerta]
    H --> I[Revisar botón]
    I --> J[Actualizar pantalla LCD]
    J --> K[Esperar 100 ms]
    K --> C
```

## 5.4. Modelo UML conceptual de módulos

El siguiente diagrama representa responsabilidades del software. Es un modelo conceptual y no afirma que el código Arduino esté implementado literalmente como clases.

```mermaid
classDiagram
    class AplicacionWMS {
        +setup()
        +loop()
    }

    class AdquisicionNivel {
        +medirDistancia()
    }

    class AdquisicionAmbiental {
        +leerTemperatura()
        +leerHumedad()
        +leerPresion()
        +leerLuz()
    }

    class LogicaAlerta {
        +actualizarAlerta()
        +apagarAlerta()
    }

    class InterfazLocal {
        +mostrarPantalla()
        +revisarBoton()
    }

    AplicacionWMS --> AdquisicionNivel
    AplicacionWMS --> AdquisicionAmbiental
    AplicacionWMS --> LogicaAlerta
    AplicacionWMS --> InterfazLocal
```

## 5.5. Procesamiento de las variables

El sistema obtiene y procesa las siguientes variables:

- **Distancia sensor-agua:** medida por el HC-SR04. Esta variable permite identificar cambios en el nivel de agua.
- **Temperatura y humedad relativa:** medidas por el DHT11.
- **Presión atmosférica:** medida por el BMP180.
- **Luz relativa:** obtenida mediante el fotoresistor. La lectura analógica se promedia con 20 muestras y se convierte a un porcentaje entre 0 % y 100 % a partir de dos valores de calibración: condición oscura y condición clara.
- **Índice relativo de evaporación:** calculado entre 0 % y 100 % mediante una fusión de luz relativa, temperatura, aire seco y presión atmosférica.

El índice relativo de evaporación se usa como una alerta preventiva ambiental. Los valores de referencia y ponderaciones configurados corresponden al contexto definido para Chía, Cundinamarca, durante agosto.

## 5.6. Interfaz local

La pantalla LCD presenta cuatro vistas que se alternan mediante el botón:

| Pantalla | Información mostrada |
|---|---|
| 1 | Distancia sensor-agua y presión atmosférica. Si el nivel es crítico, muestra `ALARMA NIVEL`. |
| 2 | Temperatura y humedad relativa. Si falla la lectura, indica `Error DHT11`. |
| 3 | Luz relativa e índice relativo de evaporación. |
| 4 | Estado general del sistema: normal, fusión ambiental alta o nivel bajo. |

El botón se configura con `INPUT_PULLUP` y usa un bloqueo de 250 ms para evitar cambios de pantalla por rebote.

La LCD se actualiza cada 200 ms, mientras las lecturas principales de distancia, presión y luz se actualizan cada 250 ms. La lectura de temperatura y humedad se realiza cada 2 segundos.

## 5.7. Lógica de alerta

WMS implementa tres estados de alerta: normal, amarillo y rojo.

| Estado | Condición | LED RGB | Buzzer | Mensaje principal |
|---|---|---|---|---|
| Normal | No hay nivel crítico ni índice ambiental alto. | Apagado. | Apagado. | `NORMAL` |
| Amarillo | El índice relativo de evaporación es mayor o igual a 70 % y el nivel de agua no es crítico. | Alterna entre amarillo y naranja. | Apagado. | `FUSION:EVAP ALTA` |
| Rojo | La distancia sensor-agua es mayor o igual a 15 cm. | Rojo fijo. | Intermitente. | `ROJO:NIVEL BAJO` |

La condición crítica de nivel se define mediante la siguiente regla:

`Si distancia_sensor_agua >= 15 cm, entonces activar alerta roja.`

Para evitar cambios constantes de estado por ruido cerca del límite, se implementa una histéresis de 0.5 cm. Una vez activada la alerta roja, solo se desactiva cuando la distancia baja a 14.5 cm o menos.

La alerta roja tiene prioridad sobre la alerta amarilla. Por esta razón, si se presenta simultáneamente un nivel crítico y un índice ambiental alto, el sistema activa la alerta roja de nivel bajo.

> [!TIP]
> La lógica final ya relaciona correctamente una distancia mayor con un nivel de agua menor, que es la condición esperada de posible escasez en WMS.

## 5.8. Código fuente

El código fuente completo y documentado del ESP32 se incluye como anexo de esta wiki.

[Codigo Fuente](https://github.com/MarshallGomez1103/IoT_Challenge1/blob/main/ESP32_Sensores/ESP32_Sensores.ino)