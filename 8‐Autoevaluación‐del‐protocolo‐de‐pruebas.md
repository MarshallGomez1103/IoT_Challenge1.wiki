# 8. Autoevaluación del protocolo de pruebas

## 8.1. Propósito

La autoevaluación permite verificar si el protocolo de pruebas definido para WMS cubre los requisitos funcionales del sistema y si la evidencia obtenida es suficiente para sustentar el funcionamiento del prototipo.

Esta sección evalúa el protocolo de prueba; no reemplaza los resultados experimentales.

## 8.2. Cobertura de requisitos

| Requisito | Caso de prueba asociado | Evidencia esperada | Estado |
|---|---|---|---|
| Medición de distancia al agua | CP-02, CP-04 y CP-05 | Lecturas registradas de distancia y nivel estimado. | Pendiente |
| Lectura de variables ambientales | CP-02 | Valores visibles en LCD y registro de observación. | Pendiente |
| Navegación por pantallas | CP-03 | Fotografías o video del cambio de pantallas. | Pendiente |
| Alerta por posible escasez | CP-05 | LCD, LED RGB y buzzer activados. | Pendiente |
| Desactivación de alerta | CP-06 | Regreso al estado normal al recuperar el nivel. | Pendiente |
| Funcionamiento integrado | CP-01 a CP-06 | Video demostrativo del prototipo. | Pendiente |

## 8.3. Fortalezas del protocolo

El protocolo propuesto considera tanto el funcionamiento individual de las interfaces como la integración entre sensores, procesamiento local y alertas físicas. Además, incluye una prueba de recuperación, la cual permite verificar que el sistema no solo active una alerta, sino que también retorne a un estado normal cuando cambia la condición del agua.

## 8.4. Limitaciones identificadas

> [!CAUTION]
> **Pendiente por completar:** actualizar esta sección después de realizar las pruebas. Registrar limitaciones reales observadas, por ejemplo variación en las mediciones, sensibilidad del sensor ultrasónico, estabilidad del nivel de agua, legibilidad de la LCD o comportamiento de las alertas.

## 8.5. Criterio de aceptación del protocolo

El protocolo se considerará suficiente para esta entrega si se completa cada caso de prueba, se registran evidencias verificables y se identifica claramente si el comportamiento observado coincide con el resultado esperado.

> [!CAUTION]
> **Pendiente por completar:** después de las pruebas, indicar si el protocolo fue suficiente o si algún caso requirió repetición, ajuste o evidencia adicional.