## Uso de IA y criterio de imputación

En el desarrollo hemos usado IA (Claude Code) como apoyo en todas las disciplinas: redacción de requisitos y análisis, propuesta de diseño, generación de código, diseño de los casos de prueba (clases de equivalencia, valores límite, conjetura de errores, each use y pairwise con PICT) y código JUnit. Por eso las horas reales están por debajo del esfuerzo previsto en la planificación.

Las horas imputadas son sobre todo de **revisión de lo que produjo la IA**:
- Comprobar que los requisitos, el análisis y el diseño se ajustaban al enunciado y a las decisiones del equipo (DECISIONS.md).
- Revisar el código y que siguiera la estructura MVC acordada.
- Comprobar que el diseño de pruebas aplicaba solo las técnicas de la teoría (T.4).
- Revisar los fallos que encontraron los tests y decidir cuáles se corregían y cuáles quedaban pendientes del equipo.
- Ejecutar `mvn verify`, resolver los conflictos con develop y preparar los PR.

En cada PR se indica qué hizo la IA y qué revisamos nosotros.

## Iteración 1

**Esfuerzo previsto**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req13 | CdU22 | Dar alta paciente | 1 | 2 | 3 | 4 | 5 | 4 | 18 |
| Req5 | CdU10 | Consultar historial de pruebas | 1 | 2 | 3 | 4 | 5 | 4 | 18 |
| Req16 | CdU25 | Asignar cita solicitada | 1 | 3 | 5 | 7 | 8 | 7 | 30 |
| Req1 | CdU1 | Consultar cita | 1 | 2 | 2 | 2 | 3 | 2 | 11 |
| Req11 | CdU17 | Crear imagen | 1 | 4 | 6 | 7 | 8 | 7 | 32 |
| Req11 | CdU16 | Crear informe | 1 | 3 | 5 | 6 | 7 | 6 | 27 |


**Esfuerzo real**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req13 | CdU22 | Dar alta paciente | 1 | 0,5 | 1 | 1,5 | 3 | 4 | 10 |
| Req5 | CdU10 | Consultar historial de pruebas | 1 | 0,5 | 1 | 1 | 3 | 3,5 | 9 |
| Req16 | CdU25 | Asignar cita solicitada | 1 | 1 | 2 | 2 | 6 | 6 | 17 |
| Req1 | CdU1 | Consultar cita | 1 | 0,5 | 0,5 | 1 | 3 | 2 | 7 |
| Req11 | CdU17 | Crear imagen | 1 | 1 | 2 | 2,5 | 5 | 5,5 | 16 |
| Req11 | CdU16 | Crear informe | 1 | 1 | 1,5 | 2,5 | 3,5 | 5 | 13,5 |


## Iteración 2

**Esfuerzo previsto**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req7 | CdU13 | Solicitar prueba de seguimiento periódica | 1 | 3 | 4 | 5 | 6 | 5 | 23 |
| Req5 | CdU11 | Consultar prueba de seguimiento periódica | 1 | 2 | 3 | 4 | 5 | 4 | 18 |
| Req6 | CdU12 | Solicitar prueba diagnostica | 1 | 3 | 4 | 5 | 6 | 5 | 23 |
| Req2 | CdU2 | Confirmar cita | 2 | 2 | 2 | 2 | 3 | 2 | 11 |
| Req12 | CdU18 | Consultar informe | 2 | 2 | 2 | 2 | 3 | 2 | 11 |
| Req10 | CdU19 | Consultar imagen | 2 | 2 | 4 | 5 | 6 | 5 | 22 |



**Esfuerzo real**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req7 | CdU13 | Solicitar prueba de seguimiento periódica | 1 | 0,5 | 1,5 | 2 | 4 | 5 | 13 |
| Req5 | CdU11 | Consultar prueba de seguimiento periódica | 1 | 0,5 | 1,5 | 1,5 | 4 | 4,5 | 12 |
| Req6 | CdU12 | Solicitar prueba diagnostica | 1 | 1 | 1 | 1,5 | 3,5 | 3 | 10 |
| Req2 | CdU2 | Confirmar cita | 2 | 0,5 | 1 | 1 | 3 | 2 | 7,5 |
| Req12 | CdU18 | Consultar informe | 2 | 0,5 | 1 | 1,5 | 3,5 | 5 | 11,5 |
| Req10 | CdU19 | Consultar imagen | 2 | 1 | 2 | 2 | 5 | 6 | 16 |



## Iteración 3

**Esfuerzo previsto**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req16 | CdU27 | Cancelar cita solicitada | 1 | 2 | 2 | 2 | 3 | 2 | 11 |
| Req2 | CdU5 | Notificar | 3 | 2 | 3 | 3 | 4 | 3 | 15 |
| Req16 | CdU26 | Reprogramar cita | 2 | 3 | 4 | 5 | 6 | 5 | 23 |
| Req11 | CdU20 | Registrar realización de prueba | 2 | 2 | 3 | 4 | 5 | 4 | 18 |
| Req2 | CdU3 | Solicitar cambio de cita | 2 | 2 | 3 | 4 | 5 | 4 | 18 |
| Req2 | CdU4 | Cancelar cita | 2 | 2 | 2 | 2 | 3 | 2 | 11 |


**Esfuerzo real**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req16 | CdU27 | Cancelar cita solicitada | 1 | 0,5 | 1 | 1 | 3 | 4,5 | 10 |
| Req2 | CdU5 | Notificar | 3 | 2 | 2 | 3 | 5 | 6 | 18 |
| Req16 | CdU26 | Reprogramar cita | 2 | 0,5 | 1,5 | 2 | 4 | 5 | 13 |
| Req11 | CdU20 | Registrar realización de prueba | 2 | 0,5 | 1 | 1,5 | 3 | 2 | 8 |
| Req2 | CdU3 | Solicitar cambio de cita | 2 | 2 | 1,5 | 2 | 1 | 2 | 10,5 |
| Req2 | CdU4 | Cancelar cita | 2 | 0,5 | 1 | 1 | 2,5 | 2,5 | 7,5 |

## Iteración 4

**Esfuerzo previsto**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req8 | CdU14 | Consultar estado solicitudes y agenda | 3 | 2 | 3 | 4 | 5 | 4 | 18 |
| Req20 | CdU29 | Gestionar lista de espera | 3 | 3 | 5 | 7 | 8 | 7 | 30 |
| Req17 | CdU28 | Gestionar agenda médico | 3 | 3 | 6 | 8 | 9 | 8 | 34 |
| Req2 | CdU7 | Notificar informe | 4 | 2 | 3 | 3 | 4 | 3 | 15 |
| Req16 | CdU23 | Modificar paciente | 3 | 2 | 2 | 2 | 3 | 2 | 11 |
| Req8 | CdU15 | Gestionar estado solicitudes y agenda | 3 | 3 | 5 | 6 | 7 | 6 | 27 |


**Esfuerzo real**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req8 | CdU14 | Consultar estado solicitudes y agenda | 3 | 0,5 | 1,5 | 1,5 | 3 | 4,5 | 11 |
| Req20 | CdU29 | Gestionar lista de espera | 3 | 1 | 1 | 2 | 1 | 2 | 7 |
| Req17 | CdU28 | Gestionar agenda médico | 3 | 1 | 1,5 | 1,5 | 3 | 4 | 11 |
| Req2 | CdU7 | Notificar informe | 4 | 1 | 1 | 2 | 2 | 2 | 8 |
| Req16 | CdU23 | Modificar paciente | 3 | 0,5 | 1 | 1 | 2,5 | 2,5 | 7,5 |
| Req8 | CdU15 | Gestionar estado solicitudes y agenda | 3 | 0,5 | 1 | 1 | 2,5 | 2 | 7 |

## Iteración 5

**Esfuerzo previsto**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req20 | CdU30 | Gestionar prioridades | 3 | 2 | 3 | 4 | 6 | 5 | 20 |
| Req25 | CdU34 | Configurar roles y permisos | 4 | 3 | 5 | 7 | 8 | 7 | 30 
| Req5 | CdU9 | Responder encuesta de satisfacción | 4 | 2 | 2 | 3 | 4 | 3 | 14 |
| Req5 | CdU8 | Comunicar incidencia | 4 | 2 | 2 | 2 | 3 | 2 | 11 |
| Req2 | CdU6 | Notificar cita | 3 | 2 | 3 | 3 | 4 | 3 | 15 |
| Req17 | CdU24 | Dar de baja paciente | 4 | 2 | 2 | 2 | 3 | 2 | 11 |
| Req12 | CdU21 | Consultar estadísticas solicitudes | 4 | 2 | 3 | 4 | 5 | 4 | 18 |

**Esfuerzo real**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req20 | CdU30 | Gestionar prioridades | 3 | 0,5 | 1,5 | 1,5 | 3 | 5 | 11,5 |
| Req25 | CdU34 | Configurar roles y permisos | 4 | 1 | 2 | 2,5 | 4 | 4,5 | 14 |
| Req5 | CdU9 | Responder encuesta de satisfacción | 4 | 1 | 1 | 2 | 2 | 2 | 8 |
| Req5 | CdU8 | Comunicar incidencia | 4 | 0,5 | 0,5 | 1 | 2 | 2 | 6 |
| Req2 | CdU6 | Notificar cita | 3 | 0,5 | 1 | 1 | 2 | 1,5 | 6 |
| Req17 | CdU24 | Dar de baja paciente | 4 | 0,5 | 0,5 | 1,5 | 1 | 1,5 | 5 |
| Req12 | CdU21 | Consultar estadísticas solicitudes | 4 | 1 | 1 | 2 | 2 | 2 | 8 |

## Iteración 6

**Esfuerzo previsto**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req23 | CdU32 | Generar informes operativos | 3 | 3 | 4 | 5 | 6 | 5 | 23 |
| Req22 | CdU31 | Gestionar huecos de agenda | 4 | 3 | 4 | 5 | 6 | 5 | 23 |
| Req24 | CdU33 | Configurar parámetros | 4 | 2 | 3 | 4 | 6 | 5 | 20 |
| Req26 | CdU35 | Auditar actividades y acceso a datos | 4 | 3 | 5 | 7 | 8 | 7 | 30 |

**Esfuerzo real**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req23 | CdU32 | Generar informes operativos | 3 | 0,5 | 1 | 1,5 | 4 | 4 | 11 |
| Req22 | CdU31 | Gestionar huecos de agenda | 4 | 1 | 1 | 1,5 | 3 | 2,5 | 9 |
| Req24 | CdU33 | Configurar parámetros | 4 | 0,5 | 1,5 | 2 | 3,5 | 5 | 12,5 |
| Req26 | CdU35 | Auditar actividades y acceso a datos | 4 | 0,5 | 1 | 1,5 | 2 | 2 | 7 |




## Iteración 7

**Esfuerzo previsto**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req11 | CdU39 | Guardar informe local | 4 | 1 | 1 | 3 | 3 | 2 | 10 |
| Req27 | CdU37 | Registrar admisión | 4 | 2 | 2 | 2 | 4 | 4 | 14 |
| Req27 | CdU38 | Iniciar sesión | 4 | 2 | 2 | 3 | 4 | 3 | 14 |
| Req11 | CdU40 | Guardar imagen local | 4 | 2 | 2 | 2 | 4 | 3 | 13 |



**Esfuerzo real**

| Req | CdU | Nombre Caso de Uso | Prioridad | Requisito | Análisis | Diseño | Implementación | Prueba | Total Horas |
|---|---|---|---|---|---|---|---|---|---|
| Req11 | CdU39 | Guardar informe local | 4 | 0,5 | 0,5 | 1 | 1,5 | 3 | 6,5 |
| Req27 | CdU37 | Registrar admisión | 4 | 1 | 1 | 1 | 3 | 2 | 8 |
| Req27 | CdU38 | Iniciar sesión | 4 | 0,5 | 1 | 1 | 3 | 2,5 | 8 |
| Req11 | CdU40 | Guardar imagen local | 4 | 0,5 | 0,5 | 1 | 1,5 | 2,5 | 6 |