# Equipo y roles

## Miembros del equipo

| Miembro | Usuario de GitHub | Rol |
|---|---|---|
| Carlos | @CarlosMartinezCerro | Coordinador y desarrollador |
| Ana | @anagm06 | Desarrolladora |
| Lucas | @Lucascano06 | Desarrollador |
| David | @utri13 | Desarrollador |
| Alejandro | @alejandrogvz2323 | Desarrollador |
| Roberto | @Melli25 | Desarrollador |

## Roles del proyecto

Todos los miembros del equipo hacemos de todo: cada uno se encarga de sus casos de uso en todas las disciplinas (requisitos, análisis, diseño, implementación y pruebas) y todos participamos en la gestión del proyecto. Carlos, además, es el coordinador.

| Rol | Qué hace | Quién |
|---|---|---|
| Coordinador | Crea el repositorio, lo administra y coordina al equipo | Carlos |
| Administrador del proyecto | Crea las tareas y los issues, y los asigna | Todos |
| Analista y diseñador | Requisitos, prioridades, análisis, diseño y arquitectura de sus casos de uso | Todos |
| Desarrollador | Implementación de sus casos de uso | Todos |
| Tester | Diseño de pruebas según la teoría (T.4) y revisión de los resultados | Todos |
| Autoridad de gestión de la configuración (CM) | Vela por que se cumplan las actividades de CM: Git Flow, versiones y releases | Todos |
| Comité de control de cambios (CCB) | Evalúa los cambios, aprueba los requisitos, los componentes, los PR y las releases | Todos |
| Agente de IA | Implementa el diseño y los casos de prueba, y los ejecuta. No hace commits, no crea ramas ni aprueba PR | Claude |

**Responsabilidad:** los miembros del equipo deciden y revisan, y la IA ejecuta bajo control. La responsabilidad final siempre es de una persona, nunca de la IA. Cada componente es responsabilidad de la persona a la que se asigna su issue.

## Forma de trabajo
1. La planificación marca un hito.
2. En la reunión se decide quién lo hace y queda en el acta.
3. Se crea el issue, se asigna y se sigue en el tablero Kanban.
4. La persona asignada hace los commits en su rama `feature/` y abre el PR hacia `develop`.
5. Otro miembro del equipo revisa y aprueba el PR.
6. El avance se consulta en Insights.

## Reparto de casos de uso por iteración

| Miembro | It1 | It2 | It3 | It4 | It5 | It6 | It7 |
|---|---|---|---|---|---|---|---|
| Carlos | CdU16 Crear informe | CdU18 Consultar informe | CdU3 Solicitar cambio de cita | CdU29 Gestionar lista de espera | CdU24 Dar de baja paciente | CdU36 Generar estadísticas | Revisión de la wiki |
| Ana | CdU25 Asignar cita solicitada | CdU19 Consultar imagen | CdU5 Notificar | CdU7 Notificar informe | CdU9 Responder encuesta de satisfacción | CdU21 Consultar estadísticas solicitudes | Revisión de la wiki |
| Lucas | CdU10 Consultar historial pruebas | CdU11 Consultar prueba seguimiento periódica | CdU27 Cancelar cita solicitada | CdU28 Gestionar agenda médico | CdU8 Comunicar incidencia | CdU31 Gestionar huecos de agenda | CdU37 Registrar admisión |
| David | CdU1 Consultar cita | CdU12 Solicitar prueba diagnóstica | CdU20 Registrar realización prueba | CdU15 Gestionar estado solicitudes y agenda | CdU6 Notificar cita | CdU35 Auditar actividades y acceso a datos | CdU38 Iniciar sesión |
| Alejandro | CdU17 Crear imagen | CdU2 Confirmar cita | CdU4 Cancelar cita | CdU23 Modificar paciente | CdU34 Configurar roles y permisos | CdU32 Generar informes | CdU38 Iniciar sesión |
| Roberto | CdU22 Dar alta paciente | CdU13 Solicitar prueba de seguimiento periódica | CdU26 Reprogramar cita | CdU14 Consultar estado solicitudes y agenda | CdU30 Gestionar prioridades | CdU33 Configurar parámetros | CdU39 Guardar informe local |

Las fechas de cada iteración están en la página [Replanificación](Replanificación).