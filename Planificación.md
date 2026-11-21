# Acta de reunión: Asignación de casos de uso, iteración 1

Fecha: (rellenar)
Asistentes: (rellenar)
Redacta el acta: (rellenar)

## Orden del día
1. Asignación de casos de uso de la iteración 1 según la planificación PUD.
2. Estado del repositorio y de las ramas.
3. Desviaciones respecto al calendario.

## 1. Asignación de casos de uso (iteración 1, fase de elaboración)
Según la planificación PUD. Cada persona desarrolla un grupo funcional completo (cliente y servidor).

| Responsable | Caso de uso | Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|---|---|
| David | CdU 1 Consultar cita | 2 | 2 | 2 | 3 | 2 | 11 |
| Roberto | CdU 22 Dar alta paciente | 2 | 3 | 4 | 5 | 4 | 18 |
| Lucas | CdU 10 Consultar historial pruebas | 2 | 3 | 4 | 5 | 4 | 18 |
| Alejandro | CdU 17 Crear imagen | 4 | 6 | 7 | 8 | 7 | 32 |
| Carlos | CdU 16 Crear informe | 3 | 5 | 6 | 7 | 6 | 27 |
| Ana | CdU 25 Asignar cita solicitada | 3 | 5 | 7 | 8 | 7 | 30 |
| Total | | 16 | 24 | 30 | 36 | 30 | 136 |


Esfuerzo de la iteración: 136 horas. Coste: 2.720 €. Duración prevista: 4 días 

Cada responsable crea su issue en el Kanban con la plantilla del equipo y trabaja en su rama `feature/cdu<n>`, desde `develop`.
## Acuerdos 
- No se edita código con el editor web de GitHub. Todo cambio entra por pull request desde una rama `feature/*`.
- Las ramas `feature/*` no modifican la versión del POM padre. La sube quien coordina al integrar.


# Acta de reunión: Asignación de casos de uso, iteración 2

Fecha: 21/11/2026
Asistentes: Carlos, Alejandro, Ana, Lucas, Roberto, David
## Orden del día
1. Asignación de casos de uso de la iteración 2 según la planificación PUD.
Según la planificación PUD. Cada persona desarrolla un grupo funcional completo (cliente y servidor).

| Responsable | Caso de uso | Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|---|---|
| David | CdU 12 Solicitar prueba diagnóstica | 3 | 4 | 5 | 6 | 5 | 23 |
| Roberto | CdU 13 Solicitar prueba de seguimiento periódica | 3 | 4 | 5 | 6 | 5 | 23 |
| Lucas | CdU 11 Consultar prueba de seguimiento periódica | 2 | 3 | 4 | 5 | 4 | 18 |
| Alejandro | CdU 2 Confirmar cita | 2 | 2 | 2 | 3 | 2 | 11 |
| Carlos | CdU 18 Consultar informe | 2 | 2 | 2 | 3 | 2 | 11 |
| Ana | CdU 19 Consultar imagen | 2 | 4 | 5 | 6 | 5 | 22 |
| Total | | 14 | 19 | 23 | 29 | 23 | 108 |

Esfuerzo de la iteración: 108 horas. Coste: 2.160 €. Duración prevista: 3 días.

Cada responsable crea su issue en el Kanban con la plantilla del equipo y trabaja en su rama `feature/cdu<n>`, desde `develop`.

