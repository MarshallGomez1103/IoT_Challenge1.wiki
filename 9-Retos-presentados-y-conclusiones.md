# 9. Retos presentados y conclusiones

## 9.1. Retos presentados durante el desarrollo

| Reto | Impacto en el proyecto | Acción tomada o estado actual |
|---|---|---|
| Identificación inicial de sensores | Al inicio fue necesario reconocer qué sensor correspondía a cada función y cómo integrarlo al sistema. | Se identificaron los componentes y se definió su función dentro de WMS. |
| Estado físico y disponibilidad de componentes | Algunos sensores y conexiones requieren cuidado por ser materiales de préstamo y presentar condiciones físicas de uso. | El equipo manejó los componentes con precaución y adaptó el montaje a los recursos disponibles. |
| Longitud de los cables | La longitud disponible limita la distribución física de algunos componentes en la maqueta. | La ubicación de sensores y actuadores se ajustó al alcance de las conexiones disponibles. |
| Alimentación del ESP32 | La alimentación debe ser estable y compatible con el montaje final. | Se documentará la solución de alimentación seleccionada para la validación final. |
| Coordinación del equipo | Los horarios de los integrantes dificultan coincidir para realizar montaje, pruebas y ajustes conjuntos. | El trabajo se ha distribuido entre actividades de diseño, materiales, montaje, código y documentación. |
| Diseño de la maqueta | La maqueta debe permitir un montaje funcional, ordenado y comprensible durante la demostración. | El equipo definirá la disposición final de los elementos sin afectar la medición ni las alertas del sistema. |

## 9.2. Alcance logrado

WMS integra un ESP32 con sensores para medir la distancia al agua, temperatura, humedad, presión atmosférica y una estimación de radiación solar. La solución presenta estas variables localmente mediante una pantalla LCD e incluye un LED RGB y un buzzer para comunicar condiciones de alerta.

El sistema fue diseñado para operar sin redes de comunicación convencionales, de manera que la lectura, procesamiento y notificación ocurren directamente en el prototipo.

## 9.3. Conclusiones

El desarrollo de WMS permitió aplicar un enfoque de diseño modular para integrar sensado, procesamiento local, interfaz de usuario y alertas físicas dentro de un prototipo de bajo costo.

La solución plantea una forma de monitoreo local del nivel de agua y de variables ambientales, adecuada al alcance del reto y a la restricción de no utilizar redes de comunicación convencionales.

> [!CAUTION]
> **Pendiente por completar antes de la entrega:** complementar estas conclusiones con el resultado final de la validación: indicar si cada requisito funcional se cumplió y registrar cualquier limitación observada durante las pruebas.

## 9.4. Actividades fuera del alcance actual

Las siguientes actividades no se presentan como implementadas en esta entrega:

- Comunicación remota o almacenamiento en la nube.
- Aplicación móvil o plataforma web.

Estas posibilidades se reconocen únicamente como extensiones posibles y no como funcionalidades entregadas por WMS.