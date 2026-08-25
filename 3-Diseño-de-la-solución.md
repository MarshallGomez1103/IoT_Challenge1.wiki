# 3. Diseño de la solución

## 3.1. Enfoque de diseño

WMS se diseñó como un sistema embebido de monitoreo local. Los sensores capturan el nivel de agua y variables ambientales; el ESP32 procesa las mediciones y comunica el estado directamente al usuario mediante una pantalla LCD y alertas físicas.

La solución no depende de Bluetooth, LoRa, Wi-Fi, Internet ni de un servidor externo. Esta decisión responde a la restricción del reto de generar alertas in situ sin redes de comunicación convencionales.

## 3.2. Criterios de diseño

| ID | Criterio | Aplicación en WMS |
|---|---|---|
| CD-01 | Monitoreo local | Las mediciones se adquieren y procesan en el ESP32. |
| CD-02 | Medición de nivel | Un sensor ultrasónico mide la distancia hasta la superficie del agua. |
| CD-03 | Contexto ambiental | Se miden temperatura, humedad, presión atmosférica y una estimación de radiación solar. |
| CD-04 | Alerta comprensible | La condición crítica se comunica con mensaje LCD, LED RGB y buzzer. |
| CD-05 | Interacción simple | Un botón permite cambiar la información presentada en la LCD. |
| CD-06 | Modularidad | Cada sensor y función de software cumple una responsabilidad específica. |
| CD-07 | Bajo costo | Se emplean un ESP32 y componentes electrónicos de disponibilidad común. |
| CD-08 | Seguridad de montaje | Las conexiones eléctricas deben respetar los niveles de voltaje compatibles con el ESP32 y los componentes. |

## 3.3. Arquitectura general

```mermaid
flowchart LR
    U[Usuario] --> B[Botón]
    
    subgraph Sensores
        US[Sensor ultrasónico<br/>Nivel de agua]
        DHT[DHT22<br/>Temperatura y humedad]
        BMP[BMP180<br/>Presión atmosférica]
        LDR[Fotoresistor<br/>Estimación de radiación]
    end

    subgraph Procesamiento local
        ESP[ESP32]
        ACQ[Adquisición de datos]
        DEC[Procesamiento y decisión<br/>de alerta]
        UI[Control de interfaz]
        ESP --> ACQ --> DEC
        ESP --> UI
    end

    US --> ESP
    DHT --> ESP
    BMP --> ESP
    LDR --> ESP
    B --> ESP

    UI --> LCD[Pantalla LCD]
    DEC --> LCD
    DEC --> RGB[LED RGB]
    DEC --> BUZ[Buzzer]
```

## 3.4. Diseño modular

La solución se divide en los siguientes módulos:

| Módulo | Responsabilidad |
|---|---|
| Adquisición de nivel | Obtiene la distancia entre el sensor ultrasónico y la superficie del agua. |
| Adquisición ambiental | Obtiene temperatura, humedad, presión y lectura de luz. |
| Procesamiento local | Convierte las lecturas en información útil para la visualización y la decisión de alerta. |
| Lógica de alerta | Compara la distancia medida con el umbral crítico de escasez. |
| Interfaz local | Presenta las variables en la LCD y permite cambiar de pantalla mediante un botón. |
| Alertas físicas | Activa las señales visuales y sonoras ante una condición crítica. |

## 3.5. Decisión de alerta por escasez

El nivel de agua se estima a partir de la distancia medida por el sensor ultrasónico. Cuando el nivel de agua disminuye, la distancia entre el sensor y la superficie del agua aumenta.

La condición de posible escasez se establecerá mediante un umbral crítico de distancia:

`Si distancia_sensor_agua > umbral_critico, entonces activar alerta.`

El valor del umbral se definirá cuando se documenten las dimensiones reales del recipiente y se complete la validación experimental.

## 3.6. Modelo de negocio preliminar

El valor principal de WMS es ofrecer monitoreo local de bajo costo para recipientes o puntos pequeños de almacenamiento de agua, sin depender de infraestructura de comunicaciones.

WMS ofrece un beneficio práctico al proporcionar información frecuente sobre el nivel de agua y las variables ambientales, lo que permite identificar condiciones de posible escasez y tomar acciones preventivas antes de que la situación se agrave. Por su bajo costo y funcionamiento local, la solución puede ser útil en comunidades, pueblos y zonas urbanas donde no siempre existe infraestructura de comunicaciones. Además, el uso de materiales reutilizables en la maqueta reduce el aprovechamiento de nuevos recursos y fortalece el enfoque ambiental del proyecto.

La propuesta también puede ser relevante para entidades gubernamentales y organizaciones comunitarias interesadas en el monitoreo y cuidado del agua. En contextos de comunidades indígenas, WMS se plantea como una herramienta que podría integrarse de manera participativa y respetuosa con sus prácticas de cuidado de las fuentes hídricas, apoyando procesos de educación tecnológica y prevención de contaminación, sin reemplazar el conocimiento propio de cada comunidad.

## 3.7 Prototipo modelado en 3D

<img width="750" height="533" alt="3D_Prototype" src="https://github.com/user-attachments/assets/c25502b7-1650-48ff-8eef-14cd3dc1b19b" />

