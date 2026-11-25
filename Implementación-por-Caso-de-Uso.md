# CdU 22: Dar de alta paciente

Responsable: Roberto
Iteración: 1 (fase de elaboración)
Versión: 0.2.0
Prioridad: 1
Requisito: RF-15
Rama: `feature/cdu22-dar-alta-paciente`
Issue: #11


## Índice
1. Descripción.
2. Actores, precondiciones y postcondiciones.
3. Flujo principal.
4. Flujos alternativos.
5. Implementación.
6. Esfuerzo.


## 1. Descripción
El personal administrativo registra un nuevo paciente en el sistema con sus datos personales y de contacto. Una vez dado de alta, el paciente puede recibir solicitudes de pruebas, citas y notificaciones.


## 2. Actores, precondiciones y postcondiciones

| Elemento | Descripción |
|---|---|
| Actor principal | Personal administrativo |
| Precondiciones | El usuario ha iniciado sesión con rol de personal administrativo. El paciente no está registrado en el sistema. |
| Postcondiciones | El paciente queda registrado en el servidor y disponible para el resto de casos de uso (solicitar pruebas, asignar citas, notificar). |


## 3. Flujo principal

| Paso | Actor | Acción |
|---|---|---|
| 1 | Personal administrativo | Abre la pantalla "Dar de alta paciente" en el cliente. |
| 2 | Sistema | Muestra el formulario de alta. |
| 3 | Personal administrativo | Introduce los datos del paciente: DNI, nombre, apellidos, fecha de nacimiento y datos de contacto. |
| 4 | Personal administrativo | Pulsa "Dar de alta". |
| 5 | Sistema (cliente) | Valida que los campos obligatorios estén completos y tengan el formato correcto, y envía la petición `POST /pacientes` al servidor. |
| 6 | Sistema (servidor) | Comprueba que el paciente no exista ya y lo registra. |
| 7 | Sistema (servidor) | Responde con el paciente creado. |
| 8 | Sistema (cliente) | Muestra un mensaje de confirmación. |


## 4. Flujos alternativos

| Paso | Situación | Respuesta del sistema |
|---|---|---|
| 4a | El personal administrativo cancela el alta. | El cliente cierra el formulario sin enviar nada. Fin del caso de uso. |
| 5a | Faltan campos obligatorios o algún dato tiene un formato incorrecto (DNI, fecha, correo). | El cliente no envía la petición y marca los campos que hay que corregir. Vuelve al paso 3. |
| 6a | Ya existe un paciente con ese DNI. | El servidor rechaza el alta y el cliente informa de que el paciente ya está registrado. Vuelve al paso 3. |
| 6b | El servidor no responde. | El cliente informa de que no se ha podido conectar con el servidor. El paciente no se registra. |


## 5. Implementación

| Módulo | Elemento | Descripción |
|---|---|---|
| Servidor | Modelo | Entidad paciente. |
| Servidor | Controlador | Lógica de validación y registro del paciente. |
| Servidor | Ruta | `POST /pacientes` |
| Servidor | Pruebas | Pruebas unitarias y de rutas. |
| Cliente | Pantalla | Formulario de alta (JavaFX). |
| Cliente | Controlador | Gestiona el formulario y la respuesta del servidor. |
| Cliente | Cliente HTTP | Envía la petición `POST /pacientes`. |
| Cliente | Pruebas | Pruebas del cliente HTTP, del controlador y de la ventana. |


## 6. Esfuerzo

| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 3 | 4 | 5 | 4 | 18 |

Esfuerzo: 18 horas. Coste: 360 €.

El desarrollo se hace en la rama `feature/cdu22-dar-alta-paciente`, creada desde `develop`, y entra por pull request con al menos una revisión aprobada.# CdU 13: Solicitar prueba de seguimiento periódica

Responsable: Roberto
Iteración: 2 (fase de elaboración)
Versión: 0.8.0
Prioridad: 1
Requisito: RF-08
Rama: `feature/CdU13-solicitar-prueba-seguimiento`
Issue: #58

###CdU13-solicitar-prueba-seguimiento
## Índice
1. Descripción.
2. Actores, precondiciones y postcondiciones.
3. Flujo principal.
4. Flujos alternativos.
5. Implementación.
6. Esfuerzo.


## 1. Descripción
El médico prescribe a un paciente una prueba de seguimiento con periodicidad (por ejemplo, control de nódulos, revisiones oncológicas o cribados). El sistema registra la solicitud y genera automáticamente la necesidad de nuevas citas según la periodicidad indicada.


## 2. Actores, precondiciones y postcondiciones

| Elemento | Descripción |
|---|---|
| Actor principal | Médico |
| Precondiciones | El médico ha iniciado sesión. El paciente está dado de alta en el sistema. El tipo de prueba admite seguimiento periódico. |
| Postcondiciones | La solicitud de seguimiento queda registrada en el servidor y genera la necesidad de nuevas citas, que asigna el personal administrativo. |


## 3. Flujo principal

| Paso | Actor | Acción |
|---|---|---|
| 1 | Médico | Abre la pantalla "Solicitar prueba de seguimiento periódica" en el cliente. |
| 2 | Sistema | Muestra el formulario de solicitud. |
| 3 | Médico | Selecciona el paciente y el tipo de prueba. |
| 4 | Médico | Indica la periodicidad, la indicación clínica y la prioridad (urgente, preferente u ordinario). |
| 5 | Médico | Pulsa "Solicitar". |
| 6 | Sistema (cliente) | Valida que los campos obligatorios estén completos y envía la petición `POST /seguimientos` al servidor. |
| 7 | Sistema (servidor) | Valida los datos, registra la solicitud de seguimiento y genera la necesidad de nuevas citas. |
| 8 | Sistema (servidor) | Responde con la solicitud creada. |
| 9 | Sistema (cliente) | Muestra al médico un mensaje de confirmación. |


## 4. Flujos alternativos

| Paso | Situación | Respuesta del sistema |
|---|---|---|
| 6a | Faltan campos obligatorios o la periodicidad no es válida. | El cliente no envía la petición y marca los campos que hay que corregir. Vuelve al paso 3. |
| 7a | El paciente no existe en el sistema. | El servidor rechaza la petición y el cliente muestra el error. Vuelve al paso 3. |
| 7b | El tipo de prueba no admite seguimiento periódico. | El servidor rechaza la petición y el cliente muestra el error. Vuelve al paso 3. |
| 7c | El servidor no responde. | El cliente informa de que no se ha podido conectar con el servidor. La solicitud no se registra. |
| 3a | El médico cancela la solicitud. | El cliente cierra el formulario sin enviar nada. Fin del caso de uso. |


## 5. Implementación

| Módulo | Elemento | Descripción |
|---|---|---|
| Servidor | Modelo | Entidad de la solicitud de seguimiento periódica. |
| Servidor | Controlador | Lógica de validación y registro de la solicitud. |
| Servidor | Ruta | `POST /seguimientos` |
| Servidor | Pruebas | Pruebas unitarias y de rutas. |
| Cliente | Pantalla | Formulario de solicitud (JavaFX). |
| Cliente | Controlador | Gestiona el formulario y la respuesta del servidor. |
| Cliente | Cliente HTTP | Envía la petición `POST /seguimientos`. |
| Cliente | Pruebas | Pruebas del cliente HTTP, del controlador y de la ventana. |


## 6. Esfuerzo

| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 3 | 4 | 5 | 6 | 5 | 23 |

Esfuerzo: 23 horas. Coste: 460 €.

El desarrollo se hace en la rama `feature/CdU13-solicitar-prueba-seguimiento`, creada desde `develop`, y entra por pull request con al menos una revisión aprobada.