# 7. Resultados y análisis

## 7.1. Propósito de los resultados

Esta sección registra el comportamiento observado de WMS durante las pruebas del prototipo. Se compararán las lecturas de los sensores, el nivel de agua estimado y la respuesta de las alertas locales.

Los resultados se documentarán después de ejecutar el protocolo de pruebas definido en la sección anterior.

## 7.2. Relación entre distancia, nivel y alerta

La distancia medida por el sensor ultrasónico tiene una relación inversa con el nivel de agua: cuando el agua disminuye, la distancia entre el sensor y la superficie aumenta.

Para WMS se configuró un umbral crítico de **15 cm**. Cuando la distancia alcanza o supera este valor, el sistema interpreta una posible condición de escasez y activa la alerta roja.

| Condición de agua | Distancia sensor-agua | Estado esperado de alerta |
|---|---:|---|
| Nivel suficiente | Menor a 15 cm | Alerta desactivada. |
| Zona de histéresis | Entre 14.5 cm y 15 cm | Se conserva el estado anterior para evitar cambios por ruido. |
| Posible escasez | Mayor o igual a 15 cm | Alerta roja: LED rojo, buzzer intermitente y mensaje de nivel bajo en la LCD. |
| Recuperación | Menor o igual a 14.5 cm después de una alerta roja | La alerta roja se desactiva. |

La histéresis de 0.5 cm evita que pequeñas variaciones en la lectura del sensor activen y desactiven continuamente la alerta cerca del umbral crítico.

> [!CAUTION]
> **Pendiente por completar:** registrar las dimensiones reales del recipiente y la distancia del sensor al fondo para justificar experimentalmente que el umbral de 15 cm corresponde al nivel mínimo definido por el equipo.

## 7.3. Análisis de resultados

Durante las pruebas realizadas, WMS permitió verificar la integración entre los sensores, el ESP32, la pantalla LCD y las alertas físicas.

En el caso de nivel suficiente, se registró una distancia de **14 cm**, inferior al umbral crítico de 15 cm. En esta condición, la alerta permaneció desactivada, cumpliendo el requisito de no generar alarmas cuando el nivel de agua se encontraba dentro del rango definido.

En la prueba de posible escasez, la distancia medida fue de **16 cm**, superior al umbral crítico. El sistema activó la alerta roja mediante el LED RGB, el buzzer intermitente y el mensaje de nivel bajo en la LCD. Este comportamiento corresponde al requisito funcional de generar una alerta local ante una condición crítica.

La histéresis de 0.5 cm permitió conservar el estado de alerta cuando la distancia se encontraba cerca del umbral, evitando cambios continuos causados por pequeñas variaciones en la lectura del sensor.

Las pantallas LCD mostraron correctamente las variables que registraron cada uno de los sensores, y el botón permitió cambiar entre las cuatro vistas del sistema. Las variables ambientales se utilizaron para calcular el índice relativo de evaporación y, cuando este superó el 70 %, se generó una alerta preventiva amarilla o naranja sin activar el buzzer.

## 7.4. Límites de la medición

La irradiancia presentada por WMS es una estimación basada en la lectura del fotoresistor y en un rango configurado en el software. Por lo tanto, no debe interpretarse como una medición calibrada de radiación solar.

La precisión de la estimación del nivel depende de la ubicación del sensor ultrasónico, las dimensiones del recipiente, la estabilidad de la superficie del agua y la definición experimental del umbral crítico.