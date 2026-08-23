# 1. Contexto del reto y requisitos

## 1.1. Contexto del reto

La región Sabana Centro de Cundinamarca puede enfrentar escenarios de disminución en la disponibilidad de agua asociados a condiciones de sequía, altas temperaturas y radiación solar. En estos escenarios, disponer de información local sobre el nivel de almacenamiento de agua y sobre variables ambientales permite reconocer situaciones que requieren atención.

El reto propone desarrollar un prototipo funcional de bajo costo que permita monitorear el nivel de agua y variables meteorológicas relevantes, y que genere alertas tempranas en el mismo lugar de instalación. La solución debe funcionar sin redes de comunicación convencionales; por lo tanto, la información y las alertas deben estar disponibles directamente en el prototipo.

WMS - Water Monitoring System responde a este reto mediante un sistema embebido que adquiere datos de sensores, procesa las mediciones localmente y comunica el estado mediante una pantalla LCD, un LED RGB y un buzzer.

## 1.2. Pregunta guía adaptada al sistema

¿Cómo diseñar un sistema embebido de bajo costo que monitoree el nivel de agua y variables ambientales, identifique localmente una posible condición de escasez y emita alertas visuales y sonoras in situ, sin utilizar redes de comunicación convencionales?

## 1.3. Requisitos funcionales

| ID | Requisito |
|---|---|
| RF-01 | El sistema debe medir la distancia entre el sensor ultrasónico y la superficie del agua para estimar el nivel de agua. |
| RF-02 | El sistema debe adquirir variables ambientales: temperatura, humedad relativa, presión atmosférica y una estimación de radiación solar. |
| RF-03 | El sistema debe procesar las lecturas de forma local mediante un microcontrolador ESP32. |
| RF-04 | El sistema debe mostrar las variables medidas en una pantalla LCD. |
| RF-05 | El sistema debe identificar una condición de posible escasez cuando la distancia sensor-agua supere un umbral crítico definido para el recipiente. |
| RF-06 | Ante una condición crítica, el sistema debe activar una alerta visual con LED RGB, una alerta sonora con buzzer y un mensaje de alerta en la pantalla LCD. |
| RF-07 | El sistema debe permitir consultar las diferentes variables en la pantalla mediante un botón. |

## 1.4. Restricciones y requisitos de diseño

| ID | Restricción o requisito |
|---|---|
| RD-01 | Se debe utilizar un sistema embebido; en WMS se utiliza un ESP32. |
| RD-02 | La solución debe ser de bajo costo y usar componentes disponibles para el prototipo. |
| RD-03 | No se deben utilizar redes de comunicación convencionales para transmitir datos o alertas. |
| RD-04 | La notificación debe realizarse in situ mediante elementos físicos de alerta y visualización. |
| RD-05 | El montaje debe contar con una alimentación eléctrica estable y conexiones seguras entre sensores, actuadores y microcontrolador. |
| RD-06 | El sensor ultrasónico debe ubicarse de forma que pueda medir la distancia a la superficie del agua sin interferencias. |
| RD-07 | El umbral de escasez debe definirse a partir de las dimensiones reales del recipiente y validarse experimentalmente. |
| RD-08 | La solución debe poder demostrarse y validarse mediante pruebas del prototipo funcional. |

## 1.5. Alcance de esta entrega

La presente entrega documenta el diseño, implementación y validación inicial de un prototipo local. WMS no incorpora comunicación remota, almacenamiento en la nube ni una aplicación móvil, ya que estas características no hacen parte de las restricciones ni del alcance definido para el reto.