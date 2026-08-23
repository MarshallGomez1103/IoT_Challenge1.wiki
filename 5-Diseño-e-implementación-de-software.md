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

El sistema obtiene las siguientes variables:

- **Distancia sensor-agua:** medida por el HC-SR04.
- **Temperatura y humedad relativa:** medidas por el DHT22.
- **Presión atmosférica:** medida por el BMP180.
- **Lectura de luz:** obtenida por el fotoresistor.
- **Irradiancia estimada:** calculada a partir de la lectura analógica del fotoresistor.

> [!CAUTION]
> **Pendiente por completar:** validar experimentalmente la relación entre la lectura del fotoresistor y la irradiancia. El valor mostrado en W/m² corresponde actualmente a una estimación configurada en el software, no a una calibración física certificada.

## 5.6. Interfaz local

La pantalla LCD presenta tres vistas que se alternan mediante el botón:

| Pantalla | Información mostrada |
|---|---|
| 1 | Distancia al agua y presión atmosférica. |
| 2 | Temperatura y humedad relativa. |
| 3 | Irradiancia estimada y mensaje de radiación solar. |

Cuando se detecta una condición de alerta, la LCD presenta el mensaje `!! ALERTA !!`.

## 5.7. Lógica de alerta

La alerta física utiliza un LED RGB y un buzzer. El LED alterna entre rojo y azul, mientras el buzzer genera una señal sonora intermitente.

La condición de escasez esperada para WMS es:

`Si distancia_sensor_agua > umbral_critico, entonces activar alerta.`

> [!CAUTION]
> **Pendiente por completar:** ajustar la función `actualizarAlerta()` para que la alerta se active cuando la distancia aumente y supere el umbral crítico de escasez. La versión actual del código activa la alerta ante una distancia pequeña, por lo que todavía representa una condición de proximidad y no la condición final de bajo nivel de agua.

## 5.8. Código fuente

El código fuente completo y documentado del ESP32 se incluye como anexo de esta wiki.

> [!CAUTION]
> **Pendiente por completar:** agregar el enlace al archivo fuente final y registrar la fecha o versión validada durante las pruebas.