# Resumen de la planificación PUD: todas las iteraciones

Fecha: 25/09/2026
Equipo: Carlos, Ana, Lucas, Alejandro, David, Roberto


## Índice
1. [Desarrollo iteraciones](#1-Desarrollo-iteraciones)
2. [Resumen planificación](#2-Resumen-general)
3. [Desarrollo planificación](#3-Desarrollo-planificación)
4. [Detalle de cada iteración, fase de elaboración](#4-Fase-de-elaboración)
5. [Detalle de cada iteración, fase de construcción](#5-Fase-de-construcción)

## 1. Desarrollo iteraciones

| Iteración | Casos de Uso | Inicio | Fin previsto | Fin real | Versión servidor | Versión cliente | Release |
|---|---|---|---|---|---|---|---|
| It1 | CdU 1, 22, 10, 17, 16, 25 | 9/11/2026 | 11/11/2026 | 19/11/2026 | v1.2.0 | v1.2.0 | - |
| It2 | CdU 12, 13, 11, 2, 18, 19 | 13/11/2026 | 17/11/2026 | 30/11/2026 | v0.13.0 | v0.13.0 | [Release v0.1.0](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/releases/tag/v0.1.0) | 
| It3 | CdU 20, 26, 27, 4, 3, 5 | 29/11/2026 | 2/12/2026 | 2/12/2026 | v0.19.0 | v0.19.0 | - |
| It4 | CdU 15, 14 ,28, 23, 29, 7 | 3/12/2026 | 4/12/2026 | 5/12/2026 | v0.24.0 | v0.24.0 | [Release v0.2.0](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/releases/tag/v0.2.0) |
| It5 | CdU 6, 30, 8, 34, 24, 9 | 5/12/2026 | 6/12/2026 | 7/12/2026 | v0.30.0 | v0.30.0 | - |
| It6 | CdU 35, 33, 31, 32, 36, 21 | 7/12/2026 | 8/12/2026 | 10/12/2026 | v0.37.0 | v0.37.0 | - |
| It7 | CdU 40, 39, 37, 38 | 9/12/2026 | 10/12/2026 | 13/12/2026 |  |  | [Release v1.0.0]() |

*Las fechas a partir de la iteración 3 corresponden con la [replanificación](Replanificación)


## 2. Resumen planificación

Planificación obtenida con el [desarrollo](#3-Desarrollo-planificación) explicado en el siguiente apartado.

Según la planificación PUD. Coste calculado a 20 €/hora.

| Fase | Iteración | Esfuerzo (h) | Coste (€) | Duración (días) | Agenda |
|---|---|---|---|---|---|
| Inicio | Iteración 0 | 480 | 1.000 | 10 | 23/10/2026 |
| Elaboración | Iteración 1 | 136 | 2.720 | 4 | 09/11/2026 |
| Elaboración | Iteración 2 | 108 | 2.160 | 3 | 13/11/2026 |
| Construcción | Iteración 3 | 96 | 1.920 | 3 | 18/11/2026 |
| Construcción | Iteración 4 | 135 | 2.700 | 5 | 23/11/2026 |
| Construcción | Iteración 5 | 104 | 2.080 | 4 | 30/11/2026 |
| Construcción | Iteración 6 | 139 | 2.780 | 4 | 4/12/2026 |
| Construcción | Iteración 7 | 50 | 1.000 | 2 | 10/12/2026 |
| Transición | Iteración 8 | 256 | 2.000 | 2 | 14/12/2026 |
| Total | 1504 | 18.360 | 37 | 15/12/2026 |

Fase de elaboración: 244 horas. Coste: 4.880 €. Duración: 7 días.
Fase de construcción: 524 horas. Coste: 10.480 €. Duración: 18 días.

**Calendario:**

| Mes | L | M | X | J | V | S | D |
|---|---|---|---|---|---|---|---|
| Octubre | 19 | 20 | 21 | 22 | 23 It0 | 24 | 25 |
| | 26 It0 | 27 It0 | 28 It0 | 29 It0 | 30 It0 | 31 | 1 |
| Noviembre | 2 FIESTA | 3 It0 | 4 It0 | 5 It0 | 6 It0 | 7 | 8 |
| | 9 It1 | 10 It1 | 11 It1 | 12 It1 | 13 It2 | 14 | 15 |
| | 16 It2 | 17 It2 | 18 It3 | 19 It3 | 20 It3 | 21 | 22 |
| | 23 It4 | 24 It4 | 25 It4 | 26 It4 | 27 It4 | 28 | 29 |
| Diciembre | 30 It5 | 1 It5 | 2 It5 | 3 It5 | 4 It6 | 5 | 6 |
| | 7 It6 | 8 It6 | 9 It6 | 10 It7 | 11 It7 | 12 | 13 |
| | 14 It8 | 15 It8 | 16 | 17 | 18 | 19 | 20 |

## 3. Desarrollo planificación

### Desarrollo fase inicio Iteración 0

La iteración 0 es la fase de inicio. Tiene un coste fijo de recursos humanos de 1.000 € y en ella se toman las decisiones que sostienen el resto del proyecto. Tendrá una duración de dos semanas. En las iteraciones siguientes es donde nuestro equipo diseña las interfaces Java del sistema, siguiendo el patrón MVC (modelo, vista, controlador) y los principios SOLID. La IA se limita a implementar esos contratos y no tiene margen para improvisar la arquitectura.
El proyecto se organiza como un Maven multimódulo: un proyecto padre llamado radiodiagnostico que agrupa dos módulos, servidor y cliente. El proyecto padre gestiona las versiones en un único sitio, y la construcción completa se lanza con el comando mvn verify, que compila los dos módulos y ejecuta todas sus pruebas.


### Supuestos iniciales

- El equipo está formado por 6 desarrolladores todos con el mismo conocimiento.
- Cada desarrollador cobra 20 €/hora.
- El proyecto comienza el 23/10/2026.
- La disponibilidad de cada uno de los desarrolladores será de 40 horas semanales que suponen las de un trabajo a jornada completa. Se respetan las fiestas del calendario: Día de Todos los Santos 2/11/2026.
- Para simplificar la mínima unidad de tiempo es 1 hora y en un mismo día no se puede acabar una iteración y empezar otra, se esperará al día siguiente.
- Se pueden desarrollar varios casos de uso en la misma iteración.
- Por incompatibilidad de horarios cada caso de uso será desarrollado por un solo trabajador. Es decir, en cada iteración cada desarrollador desarrolla un caso de uso.
- Una iteración finaliza cuando todos los desarrolladores han terminado su caso de uso. Un desarrollador no puede estar en la iteración siguiente si todavía no se ha terminado la anterior.
- Es posible que cada desarrollador esté trabajando en una disciplina RADIP distinta. Por ejemplo, Carlos puede estar todavía en el análisis mientras que David está con el Diseño.
- En la iteración inicial se desarrolla la fase de inicio cuesta 1.000€ y dura 2 semanas.
- En la iteración final se desarrolla la fase de transición cuesta 2.000€ y dura 2 días.
- Hemos agrupado los casos de uso que tienen la misma funcionalidad en el cliente y en el servidor en grupos funcionales. Los casos de uso que solo son del cliente los desarrollamos solos ya que no tienen ningún caso de uso paralelo en el servidor.

### Análisis disciplinas RADIP

En conjunto analizamos y estimamos las horas que creemos tardar en desarrollar cada disciplina de cada caso de uso. Tendremos en cuenta que con la inteligencia artificial los tiempos de cada disciplina sobretodo implementación y pruebas serán menores en comparación con que sólo los desarrolle un humano. Sin embargo, hemos decidido ser conservadores para evitar sobreestimar la ayuda de la IA o forzarnos a hacerlo muy rápido pudiendo cometer el error de generar código de manera descontrolada sin supervisión.

Además, como en la planificación hemos supuesto una jornada completa de 40 horas semanales pero no disponemos de tiempo de invertir 8 horas diarias al proyecto extenderemos tenderemos a hacer los tiempos un poco mayores para que nos pueda dar tiempo a desarrollar las iteraciones en los días propuestos.

La primera estimación antes de la calidad:
En el cliente

<img width="969" height="802" alt="Estimacion1Cliente" src="https://github.com/user-attachments/assets/27677d87-f812-455e-80a4-3ae3af642612" />
 
En el servidor

<img width="1156" height="747" alt="Estimacion1Servidor" src="https://github.com/user-attachments/assets/c24539ea-a867-4d10-96da-ef7e37a2f7e3" />

Tras desarrollar la gestión de calidad debido a los requisitos no funcionales los tiempos de las disciplinas se verán incrementados. Ya que tendremos que tener en cuenta la calidad al desarrollar las distintas disciplinas.

La nueva estimación:
En el cliente

<img width="1007" height="843" alt="Estimacion2Cliente" src="https://github.com/user-attachments/assets/0a12c60e-b7d4-46ba-8444-99bc0e9c50e5" />

En el servidor

<img width="1031" height="800" alt="Estimacion2Servidor" src="https://github.com/user-attachments/assets/6349d847-087b-40f5-a762-5544a72af6f1" />

Si lo sumamos obtenemos la estimación de los grupos funcionales

<img width="773" height="761" alt="Estimacion" src="https://github.com/user-attachments/assets/3f80e9b1-f265-4f01-8f49-79ed3a0aced3" />


### Asignación casos de uso por persona

| Responsable | Iter 1 | Iter 2 | Iter 3 | Iter 4 | Iter 5 | Iter 6 | Iter 7 |
|---|---|---|---|---|---|---|---|
| David | CdU 1 | CdU 12 | CdU 20 | CdU 15 | CdU 6 | CdU 35 | CdU 38 |
| Roberto | CdU 22 | CdU 13 | CdU 26 | CdU 14 | CdU 30 | CdU 33 | CdU 39 |
| Lucas | CdU 10 | CdU 11 | CdU 27 | CdU 28 | CdU 8 | CdU 31 | CdU 37 |
| Alejandro | CdU 17 | CdU 2 | CdU 4 | CdU 23 | CdU 34 | CdU 32 | CdU 40 |
| Carlos | CdU 16 | CdU 18 | CdU 3 | CdU 29 | CdU 24 | CdU 36 | - |
| Ana | CdU 25 | CdU 19 | CdU 5 | CdU 7 | CdU 9 | CdU 21 | - |

Si desglosamos las horas de las disciplinas para cada caso de uso obtenemos

<img width="687" height="179" alt="Planificacion" src="https://github.com/user-attachments/assets/e9c87b4c-0680-4747-8f56-c08a84ddb1da" />

Las iteraciones 1 y 2 corresponden a la fase de elaboración y abordan los 9 casos de uso de prioridad 1 y los 3 de prioridad 2 que también hemos considerado necesarios: consultar cita, consultar historial de pruebas, consultar prueba de seguimiento periódica, solicitar prueba diagnóstica, solicitar prueba de seguimiento periódica, crear informe, crear imagen, dar de alta paciente, asignar cita solicitada, confirmar cita, consultar informe y consultar imagen. Son los de mayor valor clínico y los que más condicionan la arquitectura, así que conviene que fijen la línea base del sistema cuanto antes. Las iteraciones 3 a 7, de construcción, siguen con las prioridades 2, 3 y 4 hasta completar los casos de uso. Dentro de cada prioridad, los casos de uso van en general de menor a mayor esfuerzo.


## 4. Fase de elaboración

### Iteración 1
| Responsable | Caso de uso | Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|---|---|
| David | CdU 1 Consultar cita | 2 | 2 | 2 | 3 | 2 | 11 |
| Roberto | CdU 22 Dar alta paciente | 2 | 3 | 4 | 5 | 4 | 18 |
| Lucas | CdU 10 Consultar historial pruebas | 2 | 3 | 4 | 5 | 4 | 18 |
| Alejandro | CdU 17 Crear imagen | 4 | 6 | 7 | 8 | 7 | 32 |
| Carlos | CdU 16 Crear informe | 3 | 5 | 6 | 7 | 6 | 27 |
| Ana | CdU 25 Asignar cita solicitada | 3 | 5 | 7 | 8 | 7 | 30 |
| Total | | 16 | 24 | 30 | 36 | 30 | 136 |

Esfuerzo de la iteración: 136 horas. Coste: 2.720 €. Duración prevista: 4 días.

### Iteración 2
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


## 5. Fase de construcción

### Iteración 3
| Responsable | Caso de uso | Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|---|---|
| David | CdU 20 | 2 | 3 | 4 | 5 | 4 | 18 |
| Roberto | CdU 26 | 3 | 4 | 5 | 6 | 5 | 23 |
| Lucas | CdU 27 | 2 | 2 | 2 | 3 | 2 | 11 |
| Alejandro | CdU 4 | 2 | 2 | 2 | 3 | 2 | 11 |
| Carlos | CdU 3 | 2 | 3 | 4 | 5 | 4 | 18 |
| Ana | CdU 5 | 2 | 3 | 3 | 4 | 3 | 15 |
| Total | | 13 | 17 | 20 | 26 | 20 | 96 |

Esfuerzo de la iteración: 96 horas. Coste: 1.920 €. Duración prevista: 3 días.

### Iteración 4
| Responsable | Caso de uso | Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|---|---|
| David | CdU 15 | 3 | 5 | 6 | 7 | 6 | 27 |
| Roberto | CdU 14 | 2 | 3 | 4 | 5 | 4 | 18 |
| Lucas | CdU 28 | 3 | 6 | 8 | 9 | 8 | 34 |
| Alejandro | CdU 23 | 2 | 2 | 2 | 3 | 2 | 11 |
| Carlos | CdU 29 | 3 | 5 | 7 | 8 | 7 | 30 |
| Ana | CdU 7 | 2 | 3 | 3 | 4 | 3 | 15 |
| Total | | 15 | 24 | 30 | 36 | 30 | 135 |

Esfuerzo de la iteración: 135 horas. Coste: 2.700 €. Duración prevista: 5 días.

### Iteración 5
| Responsable | Caso de uso | Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|---|---|
| David | CdU 6 | 2 | 3 | 3 | 4 | 3 | 15 |
| Roberto | CdU 30 | 3 | 4 | 5 | 6 | 5 | 23 |
| Lucas | CdU 8 | 2 | 2 | 2 | 3 | 2 | 11 |
| Alejandro | CdU 34 | 3 | 5 | 7 | 8 | 7 | 30 |
| Carlos | CdU 24 | 2 | 2 | 2 | 3 | 2 | 11 |
| Ana | CdU 9 | 2 | 2 | 3 | 4 | 3 | 14 |
| Total | | 14 | 18 | 22 | 28 | 22 | 104 |

Esfuerzo de la iteración: 104 horas. Coste: 2.080 €. Duración prevista: 4 días.

### Iteración 6
| Responsable | Caso de uso | Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|---|---|
| David | CdU 35 | 3 | 5 | 7 | 8 | 7 | 30 |
| Roberto | CdU 33 | 2 | 3 | 4 | 5 | 4 | 18 |
| Lucas | CdU 31 | 3 | 4 | 5 | 6 | 5 | 23 |
| Alejandro | CdU 32 | 3 | 4 | 5 | 6 | 5 | 23 |
| Carlos | CdU 36 | 3 | 5 | 6 | 7 | 6 | 27 |
| Ana | CdU 21 | 2 | 3 | 4 | 5 | 4 | 18 |
| Total | | 16 | 24 | 31 | 37 | 31 | 139 |

Esfuerzo de la iteración: 139 horas. Coste: 2.780 €. Duración prevista: 4 días.

### Iteración 7
Carlos y Ana no tienen caso de uso asignado en esta iteración.

| Responsable | Caso de uso | Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|---|---|
| David | CdU 38 | 1 | 1 | 3 | 3 | 2 | 10 |
| Roberto | CdU 39 | 1 | 1 | 3 | 3 | 3 | 11 |
| Lucas | CdU 37 | 2 | 2 | 3 | 4 | 4 | 15 |
| Alejandro | CdU 40 | 2 | 2 | 3 | 4 | 3 | 14 |
| Total | | 6 | 6 | 12 | 14 | 12 | 50 |

Esfuerzo de la iteración: 50 horas. Coste: 1.000 €. Duración prevista: 2 días.

Cada responsable crea su issue en el Kanban con la plantilla del equipo y trabaja en su rama `feature/cdu<n>`, desde `develop`
