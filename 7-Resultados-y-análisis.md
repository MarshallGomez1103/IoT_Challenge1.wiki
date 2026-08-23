# 7. Resultados y análisis

## 7.1. Propósito de los resultados

Esta sección registra el comportamiento observado de WMS durante las pruebas del prototipo. Se compararán las lecturas de los sensores, el nivel de agua estimado y la respuesta de las alertas locales.

Los resultados se documentarán después de ejecutar el protocolo de pruebas definido en la sección anterior.

## 7.2. Registro de resultados

| Caso de prueba | Distancia medida | Nivel estimado | Variables ambientales observadas | Estado de LCD | Estado de LED RGB | Estado de buzzer | Resultado |
|---|---:|---:|---|---|---|---|---|
| CP-01: Encendido inicial | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente |
| CP-02: Lectura de variables | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente |
| CP-03: Cambio de pantallas | Pendiente | No aplica | No aplica | Pendiente | No aplica | No aplica | Pendiente |
| CP-04: Nivel sin condición crítica | Pendiente | Pendiente | Pendiente | Pendiente | Apagado | Apagado | Pendiente |
| CP-05: Condición de escasez | Pendiente | Pendiente | Pendiente | `!! ALERTA !!` | Rojo / azul intermitente | Intermitente | Pendiente |
| CP-06: Recuperación | Pendiente | Pendiente | Pendiente | Pendiente | Apagado | Apagado | Pendiente |

> [!CAUTION]
> **Pendiente por completar:** ejecutar las pruebas y reemplazar los valores pendientes con los datos reales observados.

## 7.3. Relación entre distancia, nivel y alerta

La distancia medida por el sensor ultrasónico tiene una relación inversa con el nivel de agua: cuando el agua disminuye, la distancia entre el sensor y la superficie aumenta.

| Condición de agua | Distancia sensor-agua | Estado esperado de alerta |
|---|---|---|
| Nivel suficiente | Menor o igual al umbral crítico | Alerta desactivada |
| Posible escasez | Mayor al umbral crítico | Alerta activada |

> [!CAUTION]
> **Pendiente por completar:** registrar el valor final de `umbral_critico` y justificarlo con las dimensiones reales del recipiente.

## 7.4. Análisis de resultados

> [!CAUTION]
> **Pendiente por completar:** redactar el análisis únicamente después de obtener los datos. Explicar si cada caso de prueba cumplió o no el resultado esperado y relacionarlo con los requisitos funcionales de WMS.

## 7.5. Límites de la medición

La irradiancia presentada por WMS es una estimación basada en la lectura del fotoresistor y en un rango configurado en el software. Por lo tanto, no debe interpretarse como una medición calibrada de radiación solar.

La precisión de la estimación del nivel depende de la ubicación del sensor ultrasónico, las dimensiones del recipiente, la estabilidad de la superficie del agua y la definición experimental del umbral crítico.

## 7.6. Evidencia audiovisual

> [!CAUTION]
> **Pendiente por completar:** agregar fotografías de las pruebas y el enlace al video demostrativo. El video debe durar máximo cinco minutos, mostrar el funcionamiento del prototipo y contar con la participación de todos los integrantes del equipo.