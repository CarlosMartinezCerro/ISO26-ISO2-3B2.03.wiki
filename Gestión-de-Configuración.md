# PLAN DE GESTIÓN DE LA CONFIGURACIÓN

## 1. Introducción

### 1.1 Propósito del plan

Este plan establece y protege la integridad del sistema de radiodiagnóstico del SESCAM durante todo su ciclo de vida (desde la definición de requisitos hasta la entrega y mantenimiento), siguiendo el estándar IEEE 828. Asimismo, asegura la coherencia entre el producto software y su definición de configuración asociada según la norma ISO 12207/MMIS, identificando formalmente cada cambio y trazando su estado desde su origen hasta su incorporación.

### 1.2 Alcance del plan

El plan cubre las cuatro actividades básicas de la gestión de la configuración definidas por Sommerville: gestión del cambio, gestión de versiones, construcción del sistema y gestión de liberaciones o entregas. Su aplicación abarca todas las fases del ciclo de vida, conectando con el proceso de mantenimiento.

La planificación del proyecto según el Proceso Unificado de Desarrollo (PUD) es definitiva y prevalece sobre este documento. Los elementos ya articulados en ella (casos de uso, prioridades, iteraciones, estimaciones horarias, roles, arquitectura y decisiones de diseño D-001 a D-004) se referencian como línea base sin duplicar su contenido.

### 1.3 Relación con la organización y con otros proyectos

El cliente destinatario es el Servicio de Radiodiagnóstico e Imagen Médica del SESCAM.

Este plan forma parte del Trabajo de Teoría 1 de Ingeniería del Software II, junto con la planificación PUD y el plan de gestión de la calidad.

### 1.4 Términos clave

- Elemento de configuración (Configuration Item): Agregación de productos de trabajo designados para ser integrados en el control de configuración y tratados como entidades simples en los procesos asociados.
- Línea base (Baseline): Especificación o producto formalmente revisado y acordado que sirve de base para futuros desarrollos y que solo puede cambiarse mediante procedimientos formales de cambio. Representa un hito de cada fase de desarrollo.
- Petición de cambio (Change Request): Solicitud formal de un cliente interno o externo para modificar la línea base de la configuración.
- CCB (Configuration Control Board / Consejo de Control de Configuración): Grupo de personal cualificado responsable de evaluar, aceptar o rechazar los cambios propuestos a las líneas base.
- Autoridad de CM (Configuration Management Authority): Persona o grupo designado para planificar y ejecutar las actividades de gestión de la configuración.
- Tag: Identificador explícito e inmutable de una versión de software insertado en cada elemento de configuración para identificar su versión exacta en el repositorio.
- Liberación (Release): Versión de software que se pone formalmente a disposición de la comunidad o de los clientes.

### 1.5 Referencias

IEEE 828 (2012); Sommerville (2011); Pino, Rodríguez et al. (MMIS V.2, 2018); Piattini et al. (2003); Especificación Semantic Versioning 2.0; Apuntes de la asignatura Tema 02.01 v1.15; Enunciado del proyecto de curso v1.15; Documento de planificación del proyecto según el PUD y su hoja de cálculo asociada.

## 2. Identificación de los elementos de configuración

### 2.1 Criterios

Un artefacto software se pone bajo el control de la gestión de la configuración si satisface alguno de los siguientes criterios: forma parte de una línea base (librerías, componentes o ficheros de configuración); ha sido formalmente revisado sirviendo de base a desarrollos posteriores; constituye un incremento (delta) producido tras una iteración; forma parte de una liberación (ejecutable, instalador, datos o manuales); o es un producto de trabajo propio de la gestión de la configuración.

### 2.2 Elementos de configuración del proyecto

Los elementos de configuración del proyecto, enlazados en la wiki del repositorio GitHub, se estructuran por categorías:

- Gestión: Planificación PUD y su hoja Excel, actas de reuniones, hojas de imputación de horas, issues y tablero Kanban.
- Requisitos y análisis: Especificación de requisitos funcionales y no funcionales, los 40 casos de uso detallados por prioridad, documentos de análisis, proyectos de Visual Paradigm y esquemas PlantUML.
- Arquitectura: Documentación arquitectónica, interfaces Java (patrón MVC y principios SOLID), interfaces de integración simuladas (SSO, HCE, Admisión y RIS/PACS) y reglas de restricción para agentes de IA.
- Agentes de IA: Ficheros de contexto y reglas operativas (CONTEXT.md, PLAN.md, DECISIONS.md) y prompts persistentes.
- Código fuente: Proyecto Maven multimódulo padre (radiodiagnostico) conteniendo los módulos servidor y cliente, donde cada caso de uso se implementa como un incremento de los mismos.
- Pruebas: Casos de prueba unitarios y pruebas de integración automatizadas.
- Liberación: Ejecutables, archivos de configuración, datos de prueba, instalador y manual de usuario.
- Gestión de la configuración: Este plan, procedimientos, registro de CM, peticiones de cambio e informes de estado y evaluación.
- Elementos externos: Librerías de terceros con su versión explícitamente fijada en la línea base.

### 2.3 Versiones y líneas base

Todas las versiones se identifican con un tag en Semantic Versioning 2.0.0. Al gestionarse las versiones centralizadamente desde el POM del proyecto Maven padre (decisión D-002), el sistema completo y los módulos servidor y cliente comparten la misma versión.

Las líneas base representan los hitos del PUD y congelan los elementos de configuración para garantizar la reproducibilidad del sistema:

- Línea base de Arquitectura (Fase de Inicio-Iteración 0): Fija las interfaces Java, la estructura del proyecto Maven multimódulo y las decisiones de diseño D-001 a D-004.
- Línea base de Casos de Uso de Prioridad 1 (Fase de Elaboración-Iteraciones 1 a 2): Fija los doce casos de uso de mayor valor clínico que condicionan la arquitectura del sistema.
- Línea base de Casos de Uso Completos (Fase de Construcción-Iteraciones 3 a 7): Fija la implementación completa de los 40 casos de uso planificados.
- Línea base de Liberación (Fase de Transición-Iteración 8): Fija la integración de módulos, ejecutable final, pruebas de integración, manual de usuario y empaquetado de despliegue (Versión 1.0.0).

## 3. Limitaciones y suposiciones que afectan al plan

### 3.1 Limitaciones

- Fecha de entrega: La entrega global del proyecto (práctica, testing y mantenimiento) es el 15/12/2026.
- Stack y herramientas: Uso de Java, Visual Studio Code, Visual Paradigm y estructura Maven multimódulo (decisión D-002).
- Entorno corporativo: GitHub con cuenta de alumno UCLM, agregando al profesor de prácticas como colaborador del repositorio.
- Estrategia de ramas: Obligatoriedad de aplicar Git Flow, prohibiendo los commits directos sobre la rama main.
- Agentes de IA: Uso de GitHub Copilot Chat bajo la licencia GitHub Campus (decisión D-001). Sus cambios se detienen si agotan tokens y requieren revisión e inspección por un humano.
- Privacidad de datos: Utilización de datos sintéticos y ficticios para cumplir con la normativa RGPD.

### 3.2 Suposiciones

- Mapeo PUD: Cada caso de uso se implementará en su iteración planificada y genera un incremento del proyecto Maven multimódulo.
- Estructura temporal: Se compone de la Iteración 0 (Inicio), 7 iteraciones de casos de uso ordenadas por prioridad (decisión D-003) (las dos primeras suponen la fase de elaboración y el resto construcción) y la Iteración 8 (Transición).
- Identificador de repositorio: El repositorio adopta la nomenclatura oficial ISO26-ISO2-3B203.
- Equivalencia de ramas: La rama main enunciada equivale formalmente a la rama master del modelo Git Flow de los apuntes.
- Simulación de entornos: Los sistemas hospitalarios (SSO, HCE, Admisión y RIS/PACS) se simulan tras interfaces internas.

## 4. Responsabilidades y autoridades del plan

La Autoridad de CM supervisa y garantiza la planificación y ejecución de las actividades de gestión de la configuración. El CCB evalúa las solicitudes de modificación y aprueba o rechaza los cambios en las líneas base. La responsabilidad final del desarrollo e integridad del código recae sobre los miembros humanos del equipo, nunca sobre los agentes de IA.

El reparto de responsabilidades determina que el CCB es la autoridad para la aprobación de requisitos, la validación de los incrementos de cada iteración, la resolución de peticiones de cambio y la aprobación de liberaciones. La persona asignada a cada caso de uso en la planificación PUD responde directamente de su desarrollo mediante el issue correspondiente.

## 5. Organización del proyecto

El equipo humano asume las decisiones de análisis, diseño, arquitectura y auditoría, mientras que la IA actúa como fuerza ejecutora de código. El estudiante diseña las interfaces y la IA implementa los contratos.

La estructura organizativa establece que Carlos actúa como Coordinador del repositorio, mientras que las funciones de Administrador del proyecto, Autoridad de CM y CCB son asumidas colectivamente por los seis integrantes del equipo. El equipo humano asume las disciplinas RADIT de análisis, diseño y testing; la IA (GitHub Copilot Chat) ejecuta el código y las pruebas automatizadas.

El trabajo se organiza por grupos funcionales verticales (decisión D-004), donde cada integrante responde de una funcionalidad completa (interfaces, controladores y tests). El flujo de trabajo exige: planificación PUD -> asignación en acta -> creación de issue en Kanban -> desarrollo y commit/pull request -> seguimiento en GitHub Insights.

### 5.1 Reglas sobre la IA

El agente de IA no posee cuenta en Git ni permisos para realizar commits, crear ramas o aprobar pull requests. Se aplica la norma de "Man in the loop", exigiendo que todo código generado sea leído, probado y firmado por un humano antes de ingresar al repositorio. La IA no toma decisiones arquitectónicas, limitándose a implementar las interfaces definidas por los desarrolladores.

## 6. Responsabilidades de la gestión de la configuración

### 6.1 Resultados del proceso y responsables

Siguiendo la norma ISO 12207 / MMIS V.2 (Pino et al., 2018), la gestión de la configuración garantiza los siguientes resultados del proceso (RP) mediante sus productos de trabajo asociados:

- RP 1 (Identificación de elementos): Se identifican y gestionan los elementos de configuración (código, artefactos, UML y contexto de IA). Responsable: Autoridad de CM. Producto de trabajo: Registro de gestión de configuración.
- RP 2 (Líneas base): Se establecen las líneas base en cada hito de desarrollo (iteraciones 0, 2, 7 y 8). Responsable: Autoridad de CM. Producto de trabajo: Línea base de configuración.
- RP 3 (Control de cambios): Se evalúan y controlan los cambios a los elementos bajo gestión de configuración. Responsable: CCB. Producto de trabajo: Registro de peticiones de cambio y/o variación.
- RP 4 (Estado de la configuración): Se proporciona y mantiene disponible la información del estado de los elementos e issues. Responsable: Autoridad de CM. Producto de trabajo: Informe del estado de la configuración.
- RP 5 (Auditorías de configuración): Se ejecutan auditorías funcionales (FCA) y físicas (PCA) de la configuración. Responsable: Autoridad de CM. Producto de trabajo: Informe de evaluación de la configuración.
- RP 6 (Control de liberaciones): Se controlan y aprueban las liberaciones y entregables del sistema. Responsable: CCB. Producto de trabajo: Informe de entrega del sistema.

### 6.2 Reglas generales de incremento de versión

Se aplica el estándar Semantic Versioning 2.0.0 (formato MAJOR.MINOR.PATCH):

- MAJOR (X.0.0): Se incrementa cuando se introducen cambios incompatibles en la API/interfaces Java o al alcanzar la versión oficial de producción (v1.0.0 al cierre de la iteración N).
- MINOR (0.Y.0): Se incrementa tras finalizar cada iteración (1 a 36), al incorporar una nueva funcionalidad compatible con la versión anterior (ej. iteración 1 genera 0.1.0; iteración 40 genera 0.40.0).
- PATCH (0.0.Z): Se incrementa al aplicar correcciones de errores (bugfixes), refactorizaciones internas u optimizaciones de rendimiento que no alteren las interfaces.

## 7. Políticas aplicables, directivas y procedimientos

### 7.1 Normas que se siguen

El proyecto se rige formalmente por IEEE 828, ISO 12207/MMIS, Semantic Versioning 2.0.0 y el modelo de ramificación Git Flow.

### 7.2 Ramas

- Rama develop (desarrollo): Rama principal de trabajo que integra el desarrollo continuo y la resolución de defectos no urgentes.
- Ramas feature/* (características): Ramas paralelas creadas a partir de develop para desarrollar de forma aislada la funcionalidad de una iteración. Se fusionan de nuevo en develop mediante pull request.
- Ramas release/* (pre-producción): Ramas destinadas a la preparación de liberaciones, pruebas de integración y corrección de errores. Se fusionan en master/main y en develop.
- Rama master / main (producción): Rama de código estable desplegable en producción. Cada hito se fija mediante un tag inmutable. No acepta commits directos.
- Ramas hotfix/* (corrección urgente): Ramas creadas desde master/main para solucionar fallos críticos en producción. Se mezclan en master/main y en develop.

### 7.3 Control de cambios

Cualquier modificación sobre las interfaces Java fijadas en la iteración 0 constituye una petición de cambio gestionada por el CCB. El proceso consta de: envío y registro de la petición de cambio (issue); análisis de impacto y coste-beneficio por el CCB; desarrollo en rama feature/* si es aceptada; pruebas y revisión por pares mediante pull request; y fusión en la rama develop.

### 7.4 Contenido de los issues

Cada issue del tablero Kanban debe incluir: objetivos y disciplinas RADIT involucradas, contratos/interfaces afectados, criterios de aceptación (Definition of Done) y estimación de horas (con y sin asistencia de IA), de acuerdo con la hoja de planificación PUD.

### 7.5 Construcción automática

La construcción del sistema se ejecuta mediante mvn verify desde el módulo raíz y sigue de forma automatizada los 9 pasos del servidor de construcción: generación de scripts; integración con Git; recompilación mínima; ejecución de pruebas unitarias automatizadas; ejecución de analizadores de calidad; creación del ejecutable; generación de informes; generación de documentación de código; y empaquetado final de artefactos.

## 8. Actividades planificadas, agenda y recursos

### 8.1 Agenda de la gestión de la configuración

Las fechas institucionales fijan la entrega del Plan de Configuración el 13/11/2026 y la entrega global del proyecto el 15/12/2026. El desarrollo técnico de las iteraciones se ejecuta entre el 23/10/2026 y el 15/12/2026 según el calendario de la planificación PUD.

En el ciclo de configuración: la iteración 0 crea el repositorio y en él se desarrolla la fase de inicio. La línea base de arquitectura tras la iteración 1 y 2; las iteraciones 3 a 7 desarrollan cada caso de uso en su rama feature/* versionando el incremento; y la iteración 8 ejecuta la integración global, pruebas, empaquetado y manual de usuario.

### 8.2 Plan de versiones

La secuencia de versionado adopta las siguientes notaciones según el estado de desarrollo:

- Línea base de arquitectura (Fin iteración 2): Versión 0.12.0 en rama develop. Ya que se desarrollan 12 casos de uso, que son los considerados para la línea base.
- Desarrollo de caso de uso (Iteraciones 3 a 7): Versión 0.y.0-SNAPSHOT en ramas feature/*.
- Caso de uso finalizado e integrado: Incremento del minor (v0.1.0 a v0.39.0) en rama develop.
- Corrección compatible durante desarrollo: Incremento del patch (ej. v0.3.1) en rama develop.
- Construcción en pre-producción (Iteración 8): Versiones pre-release 1.0.0-alpha o 1.0.0-beta en ramas release/*.
- Liberación de versión oficial: Versión 1.0.0 etiquetada con tag en rama master/main.
- Defecto crítico en producción: Incremento del patch (v1.0.1) mediante rama hotfix/*.
- Cambio incompatible en API tras la 1.0.0: Incremento del major (v2.0.0) en rama develop.

(La etiqueta -SNAPSHOT es una convención de Maven para versiones en desarrollo y se omite en las liberaciones oficiales).

### 8.3 Recursos

El proyecto emplea como recursos el equipo humano, GitHub (repositorio, wiki, issues, proyectos y Insights), Git, Maven, Eclipse, Visual Studio Code, Visual Paradigm y GitHub Copilot Chat.

## 9. Mantenimiento del plan

Este plan es un elemento de configuración sujeto al control formal de cambios. Cualquier modificación sobre su texto debe aprobarse por el CCB, incrementando su número de versión y garantizando que no entre en conflicto con la planificación PUD. En caso de desviaciones en la agenda o en el plan de versiones, las causas se analizarán en las reuniones semanales y se documentarán en el informe del estado de la configuración junto con sus acciones correctoras.