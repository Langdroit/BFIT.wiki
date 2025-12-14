**Proyecto BFIT**

Borrador del Informe  
1. Introducción
El proyecto BFIT consiste en el desarrollo de una aplicación móvil Android orientada a la evaluación básica del estado de salud. La aplicación permite al usuario ingresar datos antropométricos personales y obtener indicadores simples que facilitan una primera aproximación al estado general de salud.
El objetivo principal del proyecto es aplicar conceptos de desarrollo de aplicaciones móviles utilizando Kotlin y Jetpack Compose, poniendo énfasis en la experiencia de usuario, la claridad visual y la correcta navegación entre pantallas. El proyecto se desarrolla como un trabajo académico, con foco en la funcionalidad, la organización del código y el diseño de la interfaz.

2. Descripción general de la aplicación
BFIT es una aplicación que guía al usuario a través de un flujo sencillo compuesto por distintas pantallas: bienvenida, evaluación, resultados, resumen e información. Cada pantalla cumple un rol específico dentro del proceso de evaluación, permitiendo una interacción clara y progresiva.
El flujo comienza con una pantalla de bienvenida, continúa con la carga de datos en la pantalla de evaluación, muestra los resultados obtenidos y finaliza con un resumen interpretativo y una pantalla informativa que explica el significado de los indicadores utilizados.

3. Indicadores utilizados
La aplicación calcula y presenta los siguientes indicadores:
IMC (Índice de Masa Corporal): relaciona el peso y la altura del usuario para estimar si el peso corporal se encuentra dentro de rangos considerados saludables.
BFIT 1: evalúa la relación peso-altura de forma simplificada, aportando una referencia adicional al IMC.
BFIT 2: considera la circunferencia de cintura como indicador de riesgo metabólico.
A partir de estos valores, la aplicación determina un estado global de salud, clasificado en categorías como óptimo, moderado, alerta o crítico. Estos indicadores no reemplazan un diagnóstico médico, sino que ofrecen una referencia inicial para el usuario.

4. Diseño y experiencia de usuario
Durante el desarrollo se priorizó un diseño simple, claro y consistente, utilizando una paleta de colores uniforme y un encabezado visual unificado en todas las pantallas. El logo de BFIT se mantiene visible como elemento de identidad, acompañado de subtítulos que indican el contexto de cada pantalla.
Se realizaron ajustes progresivos en la disposición de los elementos, el tamaño de las tipografías y los espaciados, con el objetivo de mejorar la legibilidad y la comprensión de los resultados. Asimismo, se implementó una navegación clara mediante botones de avanzar, volver e inicio, evitando que el usuario quede bloqueado en alguna pantalla.
De manera sutil, se incorporaron pequeños detalles visuales para mejorar la percepción estética de la aplicación sin afectar el rendimiento ni distraer la atención del contenido principal.

5. Arquitectura y tecnologías utilizadas
La aplicación fue desarrollada utilizando:
Kotlin como lenguaje principal.
Jetpack Compose para la construcción de la interfaz de usuario.
Material 3 para los componentes visuales.
Navigation Compose para la gestión de la navegación entre pantallas.
El código se organiza siguiendo una estructura clara, separando la lógica de presentación, los componentes reutilizables y las pantallas principales, facilitando el mantenimiento y la extensión futura del proyecto.

6. Estado actual y posibles mejoras
BFIT se encuentra en un estado funcional completo como MVP (Producto Mínimo Viable). Permite realizar evaluaciones, visualizar resultados, interpretar el estado de salud y acceder a información explicativa sobre los indicadores.
Como posibles mejoras futuras se identifican:
Persistencia de un historial de evaluaciones.
Personalización avanzada de recomendaciones.
Integración con fuentes de datos externas o sensores.
Ampliación de indicadores y métricas de salud.

7. Conclusión
El desarrollo del proyecto BFIT permitió aplicar de manera práctica los conocimientos adquiridos sobre desarrollo de aplicaciones Android, diseño de interfaces con Jetpack Compose y organización del código. El resultado es una aplicación clara, funcional y coherente, adecuada como entrega académica y como base para futuras extensiones.
