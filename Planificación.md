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
Esfuerzo de la iteración: 136 horas. Coste: 2.720 €. Duración prevista: 4 días (9 a 12 de noviembre de 2026).

Cada responsable crea su issue en el Kanban con la plantilla del equipo y trabaja en su rama `feature/cdu<n>`, desde `develop`.
## Acuerdos 
- No se edita código con el editor web de GitHub. Todo cambio entra por pull request desde una rama `feature/*`.
- Las ramas `feature/*` no modifican la versión del POM padre. La sube quien coordina al integrar.
