## CdU22 – Dar de alta paciente (RF-15)

### 1. Requisitos
- **RF-15:** el sistema debe permitir dar de alta a un paciente nuevo.
- **Actor:** personal administrativo
- **Precondiciones:** el paciente no está registrado en el sistema.
- **Flujo principal:**
  1. El usuario abre la ventana de alta e introduce nombre, apellidos, DNI, fecha de nacimiento y, si quiere, el teléfono.
  2. El cliente envía los datos al servidor (`POST /pacientes`).
  3. El servidor valida los datos y guarda el paciente.
  4. El cliente muestra la confirmación y limpia el formulario.
- **Flujos alternativos:**
  - Falta un campo obligatorio, o el DNI, el teléfono o la fecha no son válidos → se rechaza el alta con un mensaje del error.
  - El DNI ya está registrado → se rechaza por duplicado.
  - No hay conexión con el servidor → se muestra un error de conexión y se conserva el formulario.
- **Postcondiciones:** el paciente queda guardado (en MySQL, o en memoria si no hay base de datos).
- **Reglas de validación:** DNI con 8 dígitos y letra de control correcta; teléfono opcional de 9 dígitos; la fecha de nacimiento no puede ser futura; el DNI no puede estar repetido.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaAltaPaciente | Interfaz (boundary) | Recoger los datos y mostrar el resultado |
| ControladorAltaPaciente | Control | Enviar la petición y decidir qué muestra la vista |
| ControladorPacientes | Control | Recibir la petición y traducir los errores en un resultado |
| ServicioPacientes | Control | Validar los datos y comprobar duplicados |
| Paciente | Entidad | Datos del paciente |
| PacienteRepositorio | Entidad | Guardar y buscar pacientes por DNI |

**Modelo de análisis**

<img width="1568" height="659" alt="image" src="https://github.com/user-attachments/assets/04244821-420e-4cdd-8f61-4ed78cb4976d" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia en MySQL, o en memoria si no está definida `MYSQL_URL` (D-010).
- **Paquetes:** `paciente` (modelo), `controlador`, `vista`.
- **API REST:** `POST /pacientes` → **201** si se da de alta, **400** si se rechaza (con un mensaje en `ResultadoAlta`).
- **Comunicación por interfaces:** `ServicioPacientes`, `PacienteRepositorio`, `ClientePacientes`, `ControladorAltaPaciente`, `VistaAltaPaciente`.

**Modelo de diseño**

<img width="1120" height="1077" alt="image" src="https://github.com/user-attachments/assets/e2c1a7e9-dc63-4482-a790-419dce3544ee" />

## Diagrama de secuencia
<img width="1434" height="840" alt="image" src="https://github.com/user-attachments/assets/f9a11812-3dff-4dd1-b6b4-7628d2c61ae7" />


### 4. Implementación
- **Servidor:**
  - `paciente/`: `ServicioPacientesImpl`, `Paciente`, `DatosAltaPaciente`, `ResultadoAlta`, `PacienteRepositorioMySql`, `PacienteRepositorioEnMemoria`, `DatosInvalidosException`, `PacienteDuplicadoException`.
  - `controlador/`: `ControladorPacientes`, `RutasPacientes`.
  - `Servidor`: arranque; usa MySQL si está definida `MYSQL_URL` y, si no, guarda en memoria.
- **Cliente:**
  - `paciente/`: `ClientePacientesHttp`, `DatosAltaPaciente`, `ResultadoAlta`, `ErrorComunicacionException`.
  - `controlador/`: `ControladorAltaPacienteImpl`.
  - `vista/`: `VentanaAltaPaciente`, arrancada desde `AplicacionCliente`.
- **Rama y PR:** `feature/cdu22-dar-alta-paciente` · PR #___
- **Versión del módulo:** servidor ___ · cliente ___
- **Datos de prueba:** DNI `12345678Z`, fecha `12/05/1990` (ficticios).

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite y conjetura de errores, combinadas con each use y pairwise (comprobado con PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU22-diseno-pruebas.md`, más los modelos PICT `CdU22-SP` y `CdU22-VA`.
- **Clases de prueba:**
  - Servidor: `ServicioPacientesImplCdU22Test`, `PacienteRepositorioMySqlCdU22Test`, `PacienteRepositorioEnMemoriaCdU22Test`, `ControladorPacientesCdU22Test`.
  - Cliente: `ControladorAltaPacienteImplCdU22Test`, `ClientePacientesHttpCdU22Test`, `VentanaAltaPacienteCdU22Test`.
- **Fallos encontrados:**
  - **Corregidos:** PF-1 (fechas inexistentes), PF-2 (campos con solo espacios), PF-5 (respuesta vacía del servidor), PF-7 (respuesta mal formada).
  - **Pendientes del equipo (`@Disabled`):** PF-3 (longitud máxima de nombre y apellidos), PF-4 (fecha de nacimiento mínima), PF-6 (DNI duplicado en el repositorio).
- **Cobertura:** regla JaCoCo `comprobar-cdu22`, con un mínimo del 80 % de líneas y ramas por clase.
- **Resultado:** `mvn verify` → BUILD SUCCESS · ___ tests
- **Informe completo:** página «Informes de pruebas».# CdU 22: Dar de alta paciente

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

## CdU13 – Solicitar prueba de seguimiento periódica (RF-08)

### 1. Requisitos
- **RF-08:** «El sistema debe permitir a los médicos prescribir pruebas de seguimiento con periodicidad y generar automáticamente la necesidad de nuevas citas.»
- **Actor:** médico
- **Precondiciones:** el usuario está registrado como médico y el tipo de prueba admite seguimiento.
- **Flujo principal:**
  1. El médico abre la ventana e introduce el paciente, el tipo de prueba, la justificación, la prioridad, la periodicidad (cada N días, semanas o meses), la fecha de inicio y el fin (número de repeticiones o fecha límite).
  2. El cliente envía la solicitud al servidor (`POST /seguimientos`).
  3. El servidor comprueba que los datos son válidos, que el usuario es médico y que el tipo de prueba admite seguimiento.
  4. El servidor genera las repeticiones con su fecha prevista, en estado `PENDIENTE_CITA`, y guarda la solicitud.
  5. El cliente muestra las repeticiones generadas.
- **Flujos alternativos:**
  - Datos que faltan o no son válidos (periodicidad, fechas, fin) → se rechaza con un mensaje.
  - El usuario no es médico → se rechaza.
  - El tipo de prueba no admite seguimiento → se rechaza.
  - No hay conexión o el servidor responde vacío → se muestra un error de conexión.
- **Postcondiciones:** la solicitud queda guardada con sus repeticiones pendientes de cita.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaSolicitarSeguimiento | Interfaz (boundary) | Recoger los datos y mostrar las repeticiones o el error |
| ControladorSolicitarSeguimiento | Control | Enviar la solicitud y decidir qué muestra la vista |
| ControladorSolicitudSeguimiento | Control | Recibir la petición y traducir los errores en un resultado |
| ServicioSolicitudSeguimiento | Control | Validar, comprobar médico y tipo de prueba, y generar las repeticiones |
| SolicitudSeguimiento | Entidad | La solicitud con su periodicidad y sus repeticiones |
| SolicitudSeguimientoRepositorio | Entidad | Guardar las solicitudes |
| CatalogoTiposPrueba | Entidad | Saber qué tipos de prueba admiten seguimiento |
| RegistroMedicos | Entidad | Saber si un usuario es médico |

**Modelo de análisis**

<img width="1568" height="726" alt="image" src="https://github.com/user-attachments/assets/39f24bba-cb4f-4ff3-8b16-b656f555a9da" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009).
- **Paquetes:** `prueba` (modelo), `controlador`, `vista`. `PrioridadSolicitud` está en `solicitud`.
- **API REST:** `POST /seguimientos`.
- **Comunicación por interfaces:** `ServicioSolicitudSeguimiento`, `SolicitudSeguimientoRepositorio`, `CatalogoTiposPrueba`, `RegistroMedicos`, `ClienteSeguimientos`, `ControladorSolicitarSeguimiento`, `VistaSolicitarSeguimiento`.
- **Sistemas externos simulados:** `CatalogoTiposPruebaSimulado` y `RegistroMedicosSimulado`.
- **Persistencia:** en memoria (`SolicitudSeguimientoRepositorioEnMemoria`). `schema.sql` no tiene tablas del CdU13.

**Modelo de diseño**

<img width="1359" height="896" alt="image" src="https://github.com/user-attachments/assets/1d46df82-3167-4c8a-ab11-176c5da91bd3" />

**Diagrama de secuencia**

<img width="1568" height="724" alt="image" src="https://github.com/user-attachments/assets/5d7d4252-f6c0-4a3e-8dee-a62f8f80c961" />

### 4. Implementación
- **Servidor:**
  - `prueba/`: `ServicioSolicitudSeguimientoImpl`, `SolicitudSeguimiento`, `PeriodicidadSeguimiento`, `RepeticionSeguimiento`, `EstadoRepeticionSeguimiento`, `UnidadPeriodicidad`, `DatosSolicitudSeguimiento`, `ResultadoSolicitudSeguimiento`, `SolicitudSeguimientoRepositorioEnMemoria`, `CatalogoTiposPruebaSimulado`, `RegistroMedicosSimulado` y las excepciones `DatosSeguimientoInvalidosException`, `UsuarioNoMedicoException`, `TipoPruebaSinSeguimientoException`.
  - `controlador/`: `ControladorSolicitudSeguimiento`, `RutasSolicitudSeguimiento`.
- **Cliente:**
  - `prueba/`: `ClienteSeguimientosHttp`, `DatosSolicitudSeguimiento`, `ResultadoSolicitudSeguimiento`, `RepeticionSeguimiento`, `PrioridadSeguimiento`, `UnidadPeriodicidad`, `ErrorComunicacionException`.
  - `controlador/`: `ControladorSolicitarSeguimientoImpl`.
  - `vista/`: `VentanaSolicitarSeguimiento`.
- **Rama y PR:** `feature/CdU13-solicitar-prueba-seguimiento` · PR #___
- **Versión del módulo:** servidor ___ · cliente ___

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite y conjetura de errores, combinadas con each use y pairwise (comprobado con PICT).
- **Diseño de pruebas:** `docs/testing/CdU13-diseno-pruebas.md`, más los modelos PICT `CdU13-SS`, `SC`, `PF`, `CA` y `VA`.
- **Clases de prueba:**
  - Servidor: `ServicioSolicitudSeguimientoImplCdU13Test`, `SolicitudSeguimientoCdU13Test`, `PeriodicidadSeguimientoCdU13Test`, `SolicitudSeguimientoRepositorioEnMemoriaCdU13Test`, `CatalogoTiposPruebaSimuladoCdU13Test`, `RegistroMedicosSimuladoCdU13Test`, `ResultadoSolicitudSeguimientoCdU13Test`, `ControladorSolicitudSeguimientoCdU13Test`.
  - Cliente: `ControladorSolicitarSeguimientoImplCdU13Test`, `ClienteSeguimientosHttpCdU13Test`, `VentanaSolicitarSeguimientoCdU13Test`, `ResultadoSolicitudSeguimientoCdU13Test`, `UnidadPeriodicidadCdU13Test`.
- **Fallos encontrados** (se numeran PX porque PF ya es la unidad PeriodicidadSeguimiento):
  - **Corregidos:** PX-1 (fechas inexistentes en la ventana), PX-2 (campos con solo espacios), PX-3 (respuesta vacía del servidor), PX-4 (respuesta mal formada), PX-5 (repeticiones con fechas que no se pueden representar).
  - **Pendientes del equipo (`@Disabled`):** PX-6 (formato del DNI del paciente), PX-7 (DNI de médicos en minúscula en el registro simulado).
  - **Sin caso de prueba:** PX-8 (generación de las citas). Depende de unificar con el CdU12 y el CdU25.
- **Resultado:** `mvn verify` → BUILD SUCCESS · servidor 565 tests (3 omitidos) · cliente 531 tests (módulos completos).
- **Informe completo:** página «Informes de pruebas».