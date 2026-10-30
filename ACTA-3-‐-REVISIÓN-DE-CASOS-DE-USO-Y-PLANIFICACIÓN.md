**ACTA 3 - REVISIÓN DE CASOS DE USO Y PLANIFICACIÓN**

**Asistentes**

* Ana María Gamarra Muñoz


* Carlos Martínez Cerro


* Lucas Cano Jiménez


* Alejandro Gálvez García-Calvo


* Roberto Diezma Bravo


* David Utrilla Ortega



**Resumen de la reunión**
La reunión se centró en la corrección de los diagramas de casos de uso y en la estimación de esfuerzos para la planificación del proyecto. Se discutió la necesidad de eliminar las relaciones de herencia de los diagramas siguiendo las indicaciones del profesor (Moisés), sustituyéndolas por relaciones `include` o `extend`.
Posteriormente, el equipo debatió sobre la creación de un archivo Excel para estimar los tiempos de desarrollo en distintas fases (Requisitos, Análisis, Diseño, Implementación y Pruebas) y cómo estructurar las iteraciones del proyecto. Finalmente, se gestionaron tareas en GitHub, incluyendo la aprobación de *pull requests* y la actualización del documento de decisiones (`decision.md`).

**Acuerdos alcanzados**

**Revisión de Casos de Uso**
Eliminar las herencias de los diagramas, ya que no están permitidas. Configurar acciones como "añadir imagen a un informe" mediante una dependencia `extend` opcional, y separar completamente casos de uso independientes como "solicitar prueba diagnóstica" y "prueba de seguimiento".

**Estimación de esfuerzos (Excel)**
Crear un Excel colaborativo para detallar las horas de esfuerzo. Se acordó unificar la implementación del cliente y del servidor por grupos funcionales para evitar duplicar columnas y agilizar la planificación.

**Planificación de iteraciones**
Establecer una Iteración 0 exclusiva para la fase de inicio/planificación y agrupar varios casos de uso en las iteraciones de desarrollo. La estrategia preliminar será asignar un caso de uso por persona en cada iteración.

**Gestión del repositorio**
Aprobar la *pull request* correspondiente a la Issue #4 (Casos de uso). Reflejar en el documento `decision.md` las justificaciones sobre por qué un requisito puede dividirse en varios casos de uso y la unificación del esfuerzo de cliente/servidor.

**Tareas pendientes**

**Ana**
Actualizar el documento `decision.md` para dejar constancia formal de que se utilizarán grupos funcionales (unificando cliente y servidor en la estimación) y que no hay una relación estricta de un solo caso de uso por requisito.

**Alejandro**
Subir y gestionar la *pull request* de la decisión inicial de los casos de uso (Issue #4) para que sea aprobada y fusionada (*merged*) en el repositorio.

**Lucas**
Contribuir a la revisión y corrección de los casos de uso. Gestionar los permisos y compartir el acceso del documento Excel colaborativo con el resto del equipo para que todos puedan editarlo. Encargarse de finalizar, guardar y gestionar la transcripción de la reunión para la elaboración de las actas.

**Carlos y David**
Contribuir a la corrección de los casos de uso junto con Lucas. Revisar los ejercicios y apuntes de las prácticas anteriores para confirmar que la estructura de la tabla de planificación (Iteración 0 y agrupación de casos) es la correcta. Carlos se encarga de crear la Issue de planificación en GitHub.

**Todo el equipo**
Rellenar de forma colaborativa el documento Excel con las estimaciones de esfuerzo para cada caso de uso en sus respectivas fases (Análisis, Diseño, Implementación, Pruebas).

**Riesgos y dudas identificadas**

* Incertidumbre sobre cómo estructurar exactamente la iteración 0 y la final según los requisitos de las prácticas, requiriendo revisión de apuntes pasados.


* Dudas sobre si el profesorado penalizará la eliminación de la separación estricta entre las horas de implementación de cliente y servidor.


* No hay total seguridad sobre si las relaciones `extend` y la separación de casos elegidas son la interpretación exacta que espera el evaluador, aunque se documentarán en el `decision.md` para justificarlas.