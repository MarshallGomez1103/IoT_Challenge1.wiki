# 10. Uso de inteligencia artificial

## 10.1. Declaración de uso

Durante el desarrollo de WMS se utilizó inteligencia artificial como herramienta de apoyo técnico y documental. La IA no sustituyó las decisiones del equipo ni la validación experimental del prototipo.

## 10.2. Herramientas consultadas

| Herramienta | Uso realizado |
|---|---|
| OpenAI Codex | Apoyo para estructurar la documentación técnica de la wiki, organizar requisitos, plantear diagramas y revisar la coherencia entre hardware, software y validación. |
| Asistente de IA utilizado para el código | Apoyo iterativo para proponer, ajustar y comprender el código del ESP32 a partir de los componentes disponibles. |

> [!CAUTION]
> **Pendiente por completar:** indicar el nombre exacto de la herramienta de IA utilizada durante el desarrollo del código, si fue distinta de OpenAI Codex.

## 10.3. Forma de uso en WMS

La IA se consultó durante dos actividades principales:

1. **Desarrollo de software:** se describieron los componentes disponibles y el comportamiento esperado del sistema. A partir de ello, se solicitaron propuestas de código y se realizaron iteraciones hasta obtener una versión que integrara sensores, pantalla LCD, botón y alertas físicas.

2. **Documentación técnica:** se utilizó como apoyo para organizar la wiki, redactar borradores técnicos, identificar requisitos, plantear diagramas y preparar la estructura de validación.

Las decisiones sobre componentes, conexiones, montaje, pruebas y aceptación del funcionamiento fueron tomadas por el equipo.

## 10.4. Registro de consultas

> [!CAUTION]
> **Pendiente por completar:** pegar aquí el enlace compartido de la conversación, si está disponible. Antes de compartirlo, revisar que no contenga información privada.

**Enlace de conversación:**

`[Pegar enlace aquí]`

En caso de no contar con un enlace compartible, se transcribirán las instrucciones exactas más relevantes:

> [!CAUTION]
> **Pendiente por completar:** copiar las consultas reales enviadas a la IA durante el desarrollo del código y de la documentación. No resumirlas como si fueran citas textuales.

## 10.5. Validación de las respuestas obtenidas

El equipo validó los aportes de la IA mediante las siguientes acciones:

- Revisión de que las propuestas de código correspondieran a los sensores y actuadores disponibles.
- Verificación de conexiones y niveles eléctricos compatibles con el ESP32.
- Carga del código en el microcontrolador y observación del comportamiento del prototipo.
- Pruebas de lectura de sensores, navegación en la LCD y activación de alertas.
- Ajuste del código cuando el comportamiento observado no correspondió con el comportamiento esperado.

La información generada por IA se utilizó como apoyo, pero la evidencia de funcionamiento se obtiene mediante el montaje físico, el protocolo de pruebas y los resultados documentados en esta wiki.

## 10.6. Aplicación específica a la solución

En WMS, la IA apoyó la integración lógica de los sensores, la pantalla LCD, el LED RGB, el buzzer y el botón dentro del programa del ESP32. También apoyó la organización de esta documentación.

El equipo conserva la responsabilidad sobre la selección de componentes, el montaje, las pruebas, la validación y las conclusiones de la solución.