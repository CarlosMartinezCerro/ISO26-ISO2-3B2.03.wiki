# Iteración 1

| Caso de uso | Responsable |
|---|---|
| CdU22 – Dar de alta paciente | Roberto |
| CdU10 – Consultar pruebas históricas | Lucas |
| CdU16 – Crear informe | Carlos |
| CdU01 – Consultar cita | David |
| CdU25 – Asignar cita solicitada | Ana |
| CdU17 – Crear imagen | Alejandro |

---

## CdU22 – Dar de alta paciente (RF-15)

**Responsable:** Roberto · **Iteración:** 1 (elaboración) · **Versión:**iter 0.2.0 · **Prioridad:** 1 · **Rama:** `feature/cdu22-dar-alta-paciente` · **Issue:** #11

El personal administrativo registra un nuevo paciente en el sistema con sus datos personales y de contacto. Una vez dado de alta, el paciente puede recibir solicitudes de pruebas, citas y notificaciones.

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

**Diagrama de secuencia**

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
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 3 | 4 | 5 | 4 | 18 |

Esfuerzo: 18 horas. Coste: 360 €.

---

## CdU10 – Consultar pruebas históricas (RF-04)

**Responsable:** Lucas · **Iteración:** 1 (elaboración); completado y probado en la iteración 2 · **Versión del módulo:** servidor 0.13.1 · cliente 0.13.1 · **Prioridad:** 1 · **Ramas:** `feature/cdu10-consultar-pruebas-historicas`, `feature/CdU10-pruebas` · **Issue:** #18

El usuario de historial consulta todas las pruebas diagnósticas de un paciente: las que ya se han realizado, con su imagen, informe y referencia PACS, y las que están solicitadas, con su estado. Así puede ver de un vistazo qué se le ha hecho al paciente y qué tiene pendiente.

### 1. Requisitos
- **RF-04:** «El sistema debe permitir a los pacientes consultar el historial de pruebas realizadas.»
- **Actor:** usuario de historial (paciente o médico)
- **Precondiciones:** el paciente está registrado (CdU22). Las pruebas realizadas tienen imagen (CdU17) y las solicitadas están registradas (CdU25/CU12).
- **Flujo principal:**
  1. El usuario abre «CdU10 · Consultar pruebas históricas», escribe el DNI del paciente y pulsa «Consultar historial».
  2. El cliente envía la consulta al servidor (`GET /historial?dniPaciente=`).
  3. El servidor valida el DNI y reúne las pruebas realizadas (imágenes, con su informe y referencia PACS) y las solicitadas (con su estado).
  4. El servidor las ordena de la más reciente a la más antigua; las que no tienen fecha van al final.
  5. El cliente muestra las pruebas en una tabla.
- **Flujos alternativos:**
  - DNI vacío o en blanco → el cliente avisa sin llamar al servidor; si llega al servidor, este lo rechaza con un mensaje (400).
  - El paciente no tiene pruebas → se informa con un mensaje y la tabla queda vacía.
  - Falla la base de datos → el servidor responde con un error genérico, sin detalles internos.
  - No hay conexión o la respuesta está vacía → se muestra un error de conexión y la tabla no cambia.
- **Postcondiciones:** no se modifica ningún dato (es una consulta).

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaHistorialPruebas | Interfaz (boundary) | Recoger el DNI y mostrar las pruebas o el error |
| ControladorHistorialPruebas (cliente) | Control | Enviar la consulta y decidir qué muestra la vista |
| ControladorHistorialPruebas (servidor) | Control | Recibir la petición y traducir el resultado o los errores en un mensaje |
| ServicioHistorialPruebas | Control | Validar el DNI, reunir imágenes y solicitudes y ordenarlas |
| ImagenRepositorio (CdU17) | Entidad | Buscar las imágenes del paciente (pruebas realizadas) |
| SolicitudRepositorio (CdU25) | Entidad | Buscar las solicitudes del paciente (pruebas solicitadas) |
| PruebaHistorica | Entidad | Una prueba del historial con su estado, informe, referencia PACS y fecha |

**Modelo de análisis**

<img width="2070" height="395" alt="CdU10-analisis" src="https://github.com/user-attachments/assets/f9824df0-1f74-4a01-ab5c-c467d93bc851" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia de los casos de uso que reutiliza: MySQL o memoria (D-010).
- **Paquetes:** `informe` (modelo), `controlador`, `vista`. Reutiliza `SolicitudRepositorio` del paquete `solicitud`.
- **API REST:** `GET /historial?dniPaciente=` → **200** con la lista (aunque esté vacía), **400** si el DNI se rechaza (con el mensaje en `ResultadoHistorialPruebas`).
- **Comunicación por interfaces:** `ServicioHistorialPruebas`, `ImagenRepositorio`, `SolicitudRepositorio`, `ClienteHistorialPruebas`, `ControladorHistorialPruebas`, `VistaHistorialPruebas`.
- **Reutilización:** el servidor comparte la misma instancia de `ImagenRepositorio` con el CdU17/CdU19 y de `SolicitudRepositorio` con el CdU25, para que el historial vea lo que crean esos casos de uso. `DniPacienteInvalidoException` y el mensaje de sin conexión del CdU10 los reutiliza el CdU11.

**Modelo de diseño**

<img width="3571" height="1015" alt="CdU10-diseno" src="https://github.com/user-attachments/assets/e332463c-2107-42d7-96be-d89aa201aa30" />

**Diagrama de secuencia**

<img width="2214" height="1023" alt="CdU10-secuencia" src="https://github.com/user-attachments/assets/e7186d19-67a9-4bf5-b81b-645617b98fc0" />

### 4. Implementación
- **Servidor:**
  - `informe/`: `ServicioHistorialPruebasImpl`, `ServicioHistorialPruebas`, `PruebaHistorica`, `ResultadoHistorialPruebas`, `DniPacienteInvalidoException`. Se añadió `buscarPorPaciente` a `ImagenRepositorio` y a `SolicitudRepositorio`.
  - `controlador/`: `ControladorHistorialPruebas`, `RutasHistorialPruebas`.
- **Cliente:**
  - `informe/`: `ClienteHistorialPruebasHttp`, `ClienteHistorialPruebas`, `PruebaHistorica`, `ResultadoHistorialPruebas`.
  - `controlador/`: `ControladorHistorialPruebasImpl`.
  - `vista/`: `VentanaHistorialPruebas` (JavaFX), arrancada desde `AplicacionCliente`.
- **Ramas y PR:** iteración 1: `feature/cdu10-consultar-pruebas-historicas` · PR #46 (servidor) y #47 (cliente). Iteración 2 (se completa el caso de uso y se diseñan las pruebas): `feature/CdU10-pruebas` · PR #93
- **Versión del módulo:** servidor 0.13.1 · cliente 0.13.1
- **Datos de prueba:** DNI `12345678Z` (ficticio).

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (variante pesada) y conjetura de errores, combinadas con each use y pairwise (comprobado con PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU10-diseno-pruebas.md`, más el modelo PICT `CdU10-SH`.
- **Clases de prueba:**
  - Servidor: `ServicioHistorialPruebasImplCdU10Test`, `ControladorHistorialPruebasCdU10Test` y la prueba de integración `RutasHistorialPruebasTest`.
  - Cliente: `ControladorHistorialPruebasImplCdU10Test`, `ClienteHistorialPruebasHttpCdU10Test`, `VentanaHistorialPruebasCdU10Test`.
- **Fallos encontrados:**
  - **Corregidos:** PF-1 (mensaje en plural con una sola prueba), PF-2 (un fallo de la base de datos daba un 500 sin mensaje), PF-3 (DNI null en el controlador del servidor), PF-4 (respuesta vacía en el controlador del cliente).
  - **Pendientes del equipo:** ninguno.
- **Resultado:** `mvn verify` → BUILD SUCCESS · 142 casos del CdU10, todos correctos.
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 3 | 4 | 5 | 4 | 18 |

Esfuerzo: 18 horas. Coste: 360 €.

---

## CdU16 – Crear informe (RF-11)

**Responsable:** Carlos · **Iteración:** 1 (Elaboración) · **Versión:** v1.1.0 (Antes del arreglo de versiones) · **Prioridad:** 1 · **Rama:** `feature/CU16-CrearInforme` · **Issue:** #14

### 1. Requisitos
- **RF-11:** el sistema debe permitir a los médicos crear informes e imagenes de sus pacientes. Este caso de uso cubre la parte de informes; las imágenes se tratan en los CU17/CU19.
- **Actor:** médico.
- **Precondiciones:**
  - El usuario actúa como médico y está identificado (Actualmente se introduce el dni del medico, hasta que se desarrolle el CU Inicio de sesión).
  - El paciente tiene historial clínico accesible para consultar sus antecedentes. (Se simulará el sistema externo)
- **Flujo principal:**
  1. El médico abre la ventana “Crear informe” desde el menú del cliente.
  2. Introduce el DNI del paciente y la especialidad y pulsa Cargar antecedentes.
  3. El cliente envía GET /informes/antecedentes?dniPaciente=…&especialidad=….
  4. El servidor valida los parámetros, consulta el historial clínico y devuelve los antecedentes generales y el historial de esa especialidad.
  5. El cliente muestra los antecedentes y habilita el resto del formulario.
  6. El médico completa motivo de consulta, consulta actual, diagnóstico, pruebas, tratamiento, anamnesis y fecha, e introduce su DNI.
  7. El cliente envía los datos con POST /informes.
  8. El servidor valida los campos obligatorios, archiva el informe en el historial clínico (le asigna un identificador y lo guarda) y confirma su creación.
  9. El cliente muestra la confirmación y limpia el formulario.
- **Flujos alternativos:**
  - A1. DNI del paciente o especialidad vacíos al cargar antecedentes: se pide al usuario que lo rellene antes de realizar la petición al servidor
  - A2. JSON mal formado: el servidor responde indicando que el informe no es válido
  - A3. Falta un campo obligatorio del informe (dniPaciente, dniMedico, especialidad, consultaActual, diagnostico o fecha): el servidor responde indicando los campos que faltan.
  - A4. Historial clínico no disponible. Se informa al usuario.
  - A5. No hay conexión con el servidor. Se informa y más adelante se implementará Guardar Informe Local
- **Postcondiciones:** el informe queda archivado con un id en el historial clínico. Si el archivado falla, el informe no se considera creado y se devuelve error.
- **Reglas de validación:**
  - dniMedico, dniPaciente, especialidad, diagnostico y fecha: obligatorio y no vacío.
  - motivoConsulta, pruebas, tratamiento, anamnesis, antecedentes, historialEspecialidad y alta son opcionales.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaCrearInforme | Interfaz (boundary) | Recoger los datos del informe, mostrar los antecedentes y el resultado de la operación |
| ControladorCrearInforme | Control | Pedir los antecedentes, enviar la creación y decidir qué mensaje muestra la vista |
| ControladorInforme | Control | Recibir la petición del servidor, delegar en el servicio y traducir los errores a resultados |
| ServicioInforme | Control | Validar los datos obligatorios y archivar/consultar el informe en el historial clínico |
| Informe | Entidad | Datos del informe médico |
| HistorialClinico | Actor (sistema externo) | Proporcionar los antecedentes del paciente y archivar los informes |

**Modelo de análisis**

<img width="1176" height="237" alt="Diagrama Analisis It1" src="https://github.com/user-attachments/assets/fcec81bd-ec30-4a5b-90ac-35a9c58ba711" />


### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). El informe se archiva en el historial clínico externo simulado, no en MySQL: HistorialClinicoSimulado guarda en servidor/src/main/resources/HistorialClinicoBBDD.csv. D-010 no a este CU porque los informes los gestiona un actor externo.
- **Paquetes:** informe (modelo), sistemasexternos (historial clínico), controlador y vista.
- **API REST:**
  - POST /informes → 201 si se crea, 400 si los datos no son válidos o falta un campo obligatorio, 503 si el historial clínico no está disponible. Cuerpo: DatosCreacionInforme; respuesta: ResultadoCreacionInforme { correcto, mensaje, informe }, con informe de tipo InformeRespuesta.
  - GET /informes/antecedentes?dniPaciente=…&especialidad=… → 200 con ResultadoAntecedentes { correcto, mensaje, antecedentes, historialEspecialidad }, 400 si faltan parámetros y 503 si el historial no está disponible.
- **Comunicación por interfaces:** ServicioInforme, HistorialClinico, ClienteInformes, ControladorCrearInforme, VistaCrearInforme. Las implementaciones se inyectan por constructor.

**Modelo de diseño**

  **Cliente**

<img width="884" height="696" alt="Diagrama clases It1 Cliente" src="https://github.com/user-attachments/assets/1e3ebec2-763b-4243-8aad-d466a31915e9" />

  **Servidor**

<img width="1012" height="662" alt="Diagrama Clases It1 Servidor" src="https://github.com/user-attachments/assets/0ddbdf5d-9ece-48c7-959c-8f3f9a16f8c3" />


**Diagrama de secuencia**

<img width="2828" height="3323" alt="Diagrama Secuencia It1" src="https://github.com/user-attachments/assets/746ba2bc-0490-4b3f-9a37-b09becc6f003" />


### 4. Implementación
- Servidor:
  - informe/: ServicioInforme, ServicioInformeImpl, Informe, DatosCreacionInforme, InformeRespuesta, ResultadoCreacionInforme, ResultadoAntecedentes, InformeResumen, DatosInformeInvalidosException, DniPacienteInvalidoException, HistorialClinicoNoDisponibleException, InformeNoEncontradoException.
  - sistemasexternos/: HistorialClinico, HistorialClinicoSimulado (persistencia en HistorialClinicoBBDD.csv).
  - controlador/: ControladorInforme, RutasInforme.
  - Servidor: arranque; monta RutasInforme(new ControladorInforme(new ServicioInformeImpl(new HistorialClinicoSimulado()))).
- Cliente:
  - informe/: ClienteInformes, ClienteInformesHttp, DatosCreacionInforme, Informe, InformeRespuesta, InformeResumen, ResultadoCreacionInforme, ResultadoAntecedentes, ErrorComunicacionException.
  - controlador/: ControladorCrearInforme, ControladorCrearInformeImpl.
  - vista/: VistaCrearInforme, VentanaCrearInforme.
  - AplicacionCliente: entrada de menú “Crear informe” y método abrirCrearInforme, que conecta la vista con ClienteInformesHttp usando SERVIDOR_URL (por defecto http://localhost:7070).

### 5. Pruebas
Se diseñaron e implementaron pruebas JUnit 5 para el CdU16, **crear informe y cargar antecedentes**, utilizando equivalencia, valores límite, pairwise, each use, conjetura de errores y MC/DC. Los casos se alimentan desde CSV de prueba.

| Clase de prueba | Casos |
|---|---:|
| `ServicioInformeImplCdU16Test.java` | 39 |
| `ControladorInformeCdU16Test.java` | 8 |
| `RutasInformeCdU16Test.java` | 42 |
| `ClienteInformesHttpCdU16Test.java` | 30 |
| `ControladorCrearInformeImplCdU16Test.java` | 25 |
| `VentanaCrearInformeCdU16Test.java` | 31 |
| **Total CdU16** | **175** |

La última ejecución de `mvn verify` terminó correctamente: cliente, **985 tests pasados**; servidor, **1110 pasados y 7 omitidos**; **0 fallos y 0 errores**. No se registraron fallos PX ni hay correcciones PX pendientes. Las dudas de especificación siguen documentadas en el `diseño de pruebas`.

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 3 | 5 | 6 | 7 | 6 | 27 |

Esfuerzo: 27 horas. Coste: 540 €.

---

## CdU01 – Consultar cita (RF-01)

**Responsable:** David · **Iteración:** 1 · **Versión:** 1.1.0-SNAPSHOT (pre-arreglo de versiones) · **Prioridad:** 1 · **Rama:** `feature/cdu-1-consultar-cita` · **Issue:** #35 (#34 servidor, #33 cliente)

El paciente consulta sus citas programadas. El servidor identifica al paciente por la sesión (no por un DNI enviado desde la interfaz) y devuelve solo sus citas, que el cliente muestra en una tabla.

### 1. Requisitos

- **RF-01 (Req1):** «El sistema debe permitir al paciente consultar sus citas programadas.»
- **Actor:** paciente
- **Precondiciones:** el paciente está dado de alta (CdU22) y tiene una sesión autenticada que permite identificarlo mediante su DNI. El servidor está disponible.
- **Flujo principal:**
  1. El paciente abre la ventana de consulta de citas y pulsa «Consultar mis citas».
  2. El cliente envía la consulta al servidor (`GET /citas`).
  3. El servidor obtiene el DNI del paciente de la sesión HTTP y pide al repositorio las citas de ese DNI.
  4. El servidor responde con **200** y la lista de citas en JSON.
  5. El cliente la transforma en objetos `CitaPaciente` y la ventana las muestra en una tabla.
- **Flujos alternativos:**
  * No hay sesión autenticada o no se puede obtener el DNI → el servidor responde **401** y el cliente muestra un error.
  * El paciente no tiene citas → lista vacía con **200** y el cliente muestra «No tienes citas programadas» (no es un error).
  * Falla la consulta o la persistencia → el servidor responde **500** y el cliente informa del error.
  * No hay conexión con el servidor o la respuesta no se puede interpretar → se muestra un error de comunicación.
- **Postcondiciones:** no se modifica ningún dato. Solo se muestran las citas del paciente de la sesión.
- **Reglas de validación y seguridad:** la identidad del paciente se obtiene de la sesión del servidor; no se puede consultar las citas de otro paciente enviando un DNI desde la interfaz; la consulta devuelve solo las citas cuyo `dniPaciente` coincide con el de la sesión.

### 2. Análisis

| Clase de análisis             | Tipo                                | Responsabilidad                                                      |
| ----------------------------- | ----------------------------------- | -------------------------------------------------------------------- |
| VentanaConsultarCitas         | Interfaz (boundary)                 | Permitir iniciar la consulta y mostrar las citas en una tabla        |
| ControladorConsultarCitasImpl | Control                             | Coordinar la consulta desde la interfaz y decidir qué resultado mostrar |
| ClienteCitasHttp              | Interfaz de comunicación (boundary) | Enviar `GET /citas` y transformar la respuesta JSON                  |
| RutasCitas                    | Control                             | Recibir la petición, obtener el DNI de la sesión y gestionar la respuesta |
| ControladorCitas              | Control                             | Recibir la consulta y delegar en el servicio                         |
| ServicioCitasImpl             | Control                             | Ejecutar la consulta de las citas del paciente                       |
| CitaRepositorio               | Entidad                             | Definir la búsqueda de citas por DNI                                 |
| CitaRepositorioMySql          | Entidad                             | Consultar las citas en MySQL                                         |
| CitaRepositorioEnMemoria      | Entidad                             | Consultar las citas en memoria                                       |
| Cita                          | Entidad                             | Información de una cita                                              |
| CitaPaciente                  | Entidad (DTO del cliente)           | Datos de una cita recibidos por el cliente                           |

**Modelo de análisis**

<img width="1381" height="332" alt="image" src="https://github.com/user-attachments/assets/1b236df0-b8fe-47f4-a3a3-ce5ab3096d93" />

### 3. Diseño

- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia en MySQL, o en memoria si no está definida `MYSQL_URL` (D-010).
- **Paquetes:** `cita` (modelo), `controlador`, `vista`.
- **API REST:** `GET /citas` → **200** con la lista de citas del paciente de la sesión (vacía si no tiene), **401** si no hay sesión autenticada válida, **500** si falla la consulta.
- **Comunicación por interfaces:**
  * `ClienteCitas.consultarCitas()`: pide la lista de citas al servidor.
  * `ControladorConsultarCitas.consultarCitas()`: inicia la consulta desde el cliente.
  * `VistaConsultarCitas`: `mostrarCitas(List<CitaPaciente>)`, `mostrarMensaje(String)` (sin citas) y `mostrarError(String)`.
  * `ControladorCitas.consultarCitas(String dniPaciente)`: recibe el DNI identificado por la ruta.
  * `ServicioCitas.buscarCitasPorPaciente(String dniPaciente)` y `CitaRepositorio.buscarPorDniPaciente(String dniPaciente)`.
- **Persistencia:** `CitaRepositorioMySql` usa la tabla `cita` y ordena los resultados por fecha y hora; `CitaRepositorioEnMemoria` mantiene una colección de citas.

**Modelo de diseño**

**Servidor**

<img width="1393" height="828" alt="image" src="https://github.com/user-attachments/assets/fcee30d9-6501-449a-ad6f-90defa34b2d2" />

**Cliente**

<img width="776" height="762" alt="image" src="https://github.com/user-attachments/assets/31f4bafc-cf44-4e78-b554-ff615833542c" />

**Diagrama de secuencia**

<img width="1025" height="828" alt="image" src="https://github.com/user-attachments/assets/4cad636e-95e3-41a4-aadc-0c2920fadb9e" />

### 4. Implementación

- **Servidor:**
  * `cita/`: `Cita`, `ServicioCitas`, `ServicioCitasImpl`, `CitaRepositorio`, `CitaRepositorioMySql`, `CitaRepositorioEnMemoria`.
  * `controlador/`: `ControladorCitas`, `RutasCitas`.
  * `schema.sql`: tabla `cita` (identificador, solicitud asociada, DNI del paciente, tipo de prueba, fecha y hora, sala y estado).
  * `Servidor`: registra las rutas de citas junto con las de los demás casos de uso.
- **Cliente:**
  * `cita/`: `ClienteCitas`, `ClienteCitasHttp`, `CitaPaciente`, `ErrorComunicacionException`.
  * `controlador/`: `ControladorConsultarCitas`, `ControladorConsultarCitasImpl`.
  * `vista/`: `VistaConsultarCitas`, `VentanaConsultarCitas` (JavaFX), arrancada desde `AplicacionCliente` (opción «CU1 · Consultar citas»).
- **Rama y PR:** `feature/cdu-1-consultar-cita` · PR #51 (integrado en `develop`). Rediseño de pruebas: PR #96 (pendiente de revisión e integración).
- **Issues:** #35 (grupo funcional), #34 (servidor), #33 (cliente).
- **Versión del módulo:** servidor `1.1.0-SNAPSHOT` · cliente `1.1.0-SNAPSHOT` (padre `0.2.0-SNAPSHOT`)
- **Datos de prueba:** DNI ficticio y citas de prueba de distintos pacientes, para comprobar que solo se recuperan las del paciente consultado.
- **Pendiente de integración:** el Login debe compartir la sesión/cookie con el cliente HTTP. La ruta usa la sesión del servidor, pero la integración completa con el Login no está terminada.

### 5. Pruebas

- **Técnicas (T.4):** clases de equivalencia, valores límite (variante ligera), conjetura de errores, each use y pairwise (para `ClienteCitasHttp.consultarCitas`), cobertura de decisiones y MC/DC (condición de sesión de la ruta).
- **Diseño de pruebas:** `docs/testing/CdU01-diseno-pruebas.md`, más el modelo PICT `CdU01-CH` y su semilla. No se pudo ejecutar el comando PICT en el entorno.
- **Clases de prueba:**
  * Servidor: `CitaRepositorioEnMemoriaCdU01Test`, `CitaRepositorioMySqlCdU01Test`, `ServicioCitasImplCdU01Test`, `ControladorCitasCdU01Test`, `RutasCitasCdU01Test`.
  * Cliente: `ClienteCitasHttpCdU01Test` (con el doble `HttpClientFalsoCdU01`), `ControladorConsultarCitasImplCdU01Test`, `VentanaConsultarCitasCdU01Test`.
- **Datos de prueba:** ficheros CSV en `servidor/src/test/resources/cdu01/` y `cliente/src/test/resources/cdu01/`.
- **Fallos encontrados:** ninguno funcional (no hay PX corregidos ni pendientes y no se deshabilitó ningún test). Queda documentada la duda sobre cómo tratar un cuerpo JSON `null`.
- **Cobertura:** completa de líneas y ramas en los métodos CdU01 probados: `ClienteCitasHttp.consultarCitas` (19/19 líneas, 4/4 ramas), `ControladorConsultarCitasImpl.consultarCitas` (8/8, 2/2) y la condición de sesión de la ruta (11/11, 4/4). Los diálogos modales quedan fuera del test unitario de la ventana.
- **Resultado:** `mvn verify` → BUILD SUCCESS · 68 tests del CdU01 (servidor 34, cliente 34) · servidor 876 tests (7 omitidos preexistentes) · cliente 740 tests.
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo

| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
| ---------- | -------- | ------ | -------------- | ------- | ----- |
| 2          | 2        | 2      | 3              | 2       | 11    |

Esfuerzo: 11 horas. Coste: 220 €.

---

## CdU25 – Asignar cita solicitada (RF-18)

**Responsable:** Ana · **Iteración:** 1

### 1. Requisitos
- **RF-18:** el sistema debe permitir al personal administrativo asignar citas de las pruebas solicitadas por los médicos.
- **Actor:** personal administrativo
- **Precondiciones:** hay solicitudes de prueba pendientes (las crea el médico con el CdU12; mientras no estaba hecho, el servidor arranca con tres solicitudes de ejemplo). Con MySQL, el paciente de la solicitud tiene que estar dado de alta (CdU22).
- **Flujo principal:**
  1. El usuario abre la ventana y ve las solicitudes pendientes, ordenadas por prioridad (urgente, preferente, ordinario) (`GET /solicitudes/pendientes`).
  2. Elige una solicitud e indica la fecha, la hora y la sala.
  3. El cliente envía la cita al servidor (`POST /citas`).
  4. El servidor comprueba los datos, que la solicitud siga pendiente y que la sala esté libre a esa hora; guarda la cita y marca la solicitud como citada.
  5. El cliente muestra la confirmación y recarga la lista, en la que ya no aparece esa solicitud.
- **Flujos alternativos:**
  - No hay solicitud seleccionada, o la fecha o la hora están vacías o mal escritas → el cliente no envía nada y avisa.
  - Falta un dato, o la fecha no es posterior a ahora → se rechaza con un mensaje del error.
  - La solicitud no existe o ya tiene cita → se rechaza.
  - La sala ya está ocupada a esa hora → se rechaza.
  - Falla la base de datos → se rechaza con un mensaje genérico y no se guarda nada.
  - No hay conexión con el servidor → se muestra un error de conexión.
- **Postcondiciones:** la cita queda guardada y la solicitud pasa a CITADA. O se guardan las dos cosas o ninguna.
- **Reglas de validación:** id de solicitud y sala obligatorios (se recortan los espacios); fecha y hora obligatorias y posteriores a ahora; fecha en formato dd/mm/aaaa y hora en formato h:mm, ambas estrictas (no se acepta el 31/02 ni las 24:00); no puede haber dos citas en la misma sala a la misma hora.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaAsignarCita | Interfaz (boundary) | Mostrar las solicitudes pendientes, recoger fecha, hora y sala y mostrar el resultado |
| ControladorAsignarCita | Control | Pedir las solicitudes, enviar la cita y decidir qué muestra la vista |
| ControladorCitas | Control | Recibir la petición y traducir los errores en un resultado |
| ServicioCitas | Control | Validar los datos, comprobar que la solicitud está pendiente y que la sala está libre |
| SolicitudPrueba | Entidad | Solicitud del médico: paciente, tipo de prueba, prioridad y estado |
| Cita | Entidad | Cita asignada: solicitud, paciente, fecha y hora, sala y estado |
| SolicitudRepositorio | Entidad | Buscar y guardar solicitudes |
| CitaRepositorio | Entidad | Guardar citas y comprobar si una sala está ocupada |

**Modelo de análisis**

<img width="1588" height="177" alt="CdU25-analisis" src="https://github.com/user-attachments/assets/f0e14244-4406-485c-9dce-fef79d1b317a" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia en MySQL, o en memoria si no está definida `MYSQL_URL` (D-010).
- **Paquetes:** `cita` y `solicitud` (modelo), `controlador`, `vista`.
- **API REST:**
  - `GET /solicitudes/pendientes` → **200** con la lista ordenada por prioridad.
  - `POST /citas` → **201** si se asigna, **400** si se rechaza (con un mensaje en `ResultadoAsignacion`).
- **Comunicación por interfaces:** `ServicioCitas`, `SolicitudRepositorio`, `CitaRepositorio`, `ClienteCitas`, `ControladorAsignarCita`, `VistaAsignarCita`.
- **Reloj inyectado** (`Clock`) en el servicio, para poder probar «posterior a ahora» con instantes exactos.
- **Fuentes de los diagramas:** `docs/diseno/CdU25/` (PlantUML).

**Modelo de diseño**

<img width="3200" height="1122" alt="CdU25-diseno" src="https://github.com/user-attachments/assets/51cccee7-beca-467d-a55a-f3aaa6d54088" />

**Diagrama de secuencia**

<img width="1803" height="1421" alt="CdU25-secuencia" src="https://github.com/user-attachments/assets/da8d2353-84ce-4b27-b60c-f9f0342a2d2b" />

### 4. Implementación
- **Servidor:**
  - `cita/`: `ServicioCitasImpl`, `Cita`, `DatosAsignacionCita`, `ResultadoAsignacion`, `CitaRepositorioEnMemoria`, `DatosAsignacionInvalidosException`, `SolicitudNoPendienteException`, `HuecoOcupadoException`.
  - `solicitud/`: `SolicitudPrueba`, `PrioridadSolicitud`, `EstadoSolicitud`, `SolicitudRepositorioEnMemoria`, `SolicitudNoEncontradaException`.
  - `controlador/`: `ControladorCitas`, `RutasCitas`.
  - `Servidor`: arranque; usa MySQL si está definida `MYSQL_URL` y, si no, guarda en memoria.
- **Cliente:**
  - `cita/`: `ClienteCitasHttp`, `SolicitudPendiente`, `DatosAsignacionCita`, `ResultadoAsignacion`, `ErrorComunicacionException`.
  - `controlador/`: `ControladorAsignarCitaImpl`.
  - `vista/`: `VentanaAsignarCita`, arrancada desde `AplicacionCliente` (botón «CdU25 · Asignar cita solicitada»).
- **Rama y PR:** `feature/CdU25-asignar-cita` · PR #40 · Correcciones y pruebas: `bugfix/CdU25-pruebas-y-correcciones` · PR #___ (issue #94)
- **Versión del módulo:** servidor `0.12.1-SNAPSHOT` · cliente `0.12.1-SNAPSHOT` (padre `0.1.0`)
- **Datos de prueba:** solicitudes SOL-001 a SOL-003 y pacientes `12345678Z`, `01234567L` y `87654321X` (ficticios).

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite y conjetura de errores, combinadas con each use y pairwise (comprobado con PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU25-diseno-pruebas.md`, más los modelos PICT `CdU25-SA` y `CdU25-VD`.
- **Clases de prueba:**
  - Servidor: `ServicioCitasImplCdU25Test`, `ControladorCitasCdU25Test`, `CitaRepositorioEnMemoriaCdU25Test`, `SolicitudRepositorioEnMemoriaCdU25Test`.
  - Cliente: `ControladorAsignarCitaImplCdU25Test`, `ClienteCitasHttpCdU25Test`, `VentanaAsignarCitaCdU25Test`.
- **Fallos encontrados:**
  - **Corregidos:** PF-1 (la sala con espacios permitía dos citas a la vez en la misma sala), PF-3 (si fallaba guardar la solicitud, la cita quedaba guardada), PF-5 (respuesta vacía o `null` del servidor), PF-6 (URL del servidor sin `http://`), PF-7 (fechas inexistentes como el 31/02, y fecha leída según el idioma del ordenador), PF-8 (la hora 24:00 se leía como las 00:00 del mismo día).
  - **Pendientes del equipo (`@Disabled`):** PF-2 (longitud máxima de la sala), PF-4 (si las salas distinguen mayúsculas).
- **Cobertura:** `ServicioCitasImpl` 100 % de líneas y ramas; resto de clases del CdU25 por encima del 80 % (detalle en el diseño de pruebas, anexo C).
- **Resultado:** `mvn verify` → BUILD SUCCESS · servidor 1004 tests (10 omitidos, pendientes de decisión) · cliente 853 tests · 0 fallos
- **Informe completo:** página «Informes de pruebas».

---

## CdU17 – Crear imagen (RF-11)

**Responsable:** Alejandro · **Iteración:** 1 (elaboración) · **Versión del módulo:** servidor 0.13.5-SNAPSHOT · cliente 0.13.5-SNAPSHOT · **Prioridad:** 1 · **Rama:** `feature/CU17-crear-imagen` · **Issue:** #27 (#29 cliente, #30 servidor)

El médico añade una imagen (radiografía, ecografía, TAC...) a un informe de un paciente. La imagen se archiva en el RIS/PACS y queda guardada en el sistema con la referencia que devuelve el PACS.

### 1. Requisitos
- **RF-11:** el sistema debe permitir a los médicos crear informes e imágenes de sus pacientes.
- **Actores:** médico (principal) y RIS/PACS (secundario).
- **Relación:** Crear imagen `<<extend>>` Crear informe (CdU16).
- **Precondiciones:** el médico tiene el informe y el fichero de la imagen.
- **Flujo principal:**
  1. El médico abre la ventana «Crear imagen», escribe el informe, el DNI del paciente y su código de médico, elige el tipo de prueba y selecciona el fichero.
  2. El cliente envía los datos al servidor (`POST /imagenes`), con el fichero en Base64.
  3. El servidor valida los datos, asigna el identificador (`IMG-001`, `IMG-002`...), archiva la imagen en el PACS y la guarda con su referencia.
  4. El cliente muestra la confirmación y limpia el formulario.
- **Flujos alternativos:**
  - Falta un campo, el DNI no es válido, el fichero está vacío o su formato no está permitido → se rechaza con un mensaje del error.
  - El PACS no está disponible o no devuelve referencia → se rechaza y no se guarda nada.
  - Falla la base de datos → se muestra un error interno, sin detalles.
  - No hay conexión con el servidor → se muestra un error de conexión y se conservan los datos.
- **Postcondiciones:** la imagen queda archivada en el PACS y guardada (en MySQL, o en memoria si no hay base de datos).
- **Reglas de validación:** todos los campos son obligatorios; DNI con 8 dígitos y letra de control correcta; formatos `.dcm`, `.png`, `.jpg` y `.jpeg` (sin distinguir mayúsculas), con nombre delante de la extensión; el fichero no puede estar vacío.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaCrearImagen | Interfaz (boundary) | Recoger los datos y el fichero y mostrar el resultado |
| ControladorCrearImagen | Control | Enviar la petición y decidir qué muestra la vista |
| ControladorImagenes | Control | Recibir la petición y traducir los errores en un resultado |
| ServicioImagenes | Control | Validar los datos, asignar el identificador y coordinar el archivado |
| SistemaPacs | Interfaz (boundary) | Comunicarse con el RIS/PACS |
| Imagen | Entidad | Datos de la imagen y su referencia en el PACS |
| ImagenRepositorio | Entidad | Guardar y contar imágenes |

**Modelo de análisis**

<img width="1557" height="203" alt="CdU17-analisis" src="https://github.com/user-attachments/assets/d6343785-e210-4c68-b9d4-ad04d0c54c65" />


### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia en MySQL, o en memoria si no está definida `MYSQL_URL` (D-010). Reutiliza el paquete `informe` (D-006).
- **Paquetes:** `informe` (modelo), `controlador`, `vista`.
- **API REST:** `POST /imagenes` → **201** si se crea, **400** si se rechaza (con un mensaje en `ResultadoCreacionImagen`).
- **Comunicación por interfaces:** `ServicioImagenes`, `ImagenRepositorio`, `SistemaPacs`, `ClienteImagenes`, `ControladorCrearImagen`, `VistaCrearImagen`.

**Modelo de diseño**

<img width="2385" height="899" alt="CdU17-diseno" src="https://github.com/user-attachments/assets/2e5a4a60-fc15-4237-bd8c-593a57e2220e" />

**Diagrama de secuencia**

<img width="1968" height="989" alt="CdU17-secuencia" src="https://github.com/user-attachments/assets/c84f80d1-56ba-4fb1-a55c-7f10121f029a" />

### 4. Implementación
- **Servidor:**
  - `informe/`: `ServicioImagenesImpl`, `Imagen`, `DatosImagen`, `ResultadoCreacionImagen`, `ImagenRepositorioMySql`, `ImagenRepositorioEnMemoria`, `SistemaPacsSimulado`, `DatosImagenInvalidosException`, `PacsNoDisponibleException`.
  - `controlador/`: `ControladorImagenes`, `RutasImagenes`.
- **Cliente:**
  - `informe/`: `ClienteImagenesHttp`, `DatosImagen`, `ResultadoCreacionImagen`, `ErrorComunicacionException`.
  - `controlador/`: `ControladorCrearImagenImpl`.
  - `vista/`: `VentanaCrearImagen`, arrancada desde `AplicacionCliente`.
- **Ramas y PR:** `feature/CU17-crear-imagen` · PR #36; `feature/CU17-javafx-rest` · PR #49; pruebas y correcciones: `bugfix/CdU17-CdU2-pruebas-y-correcciones` · PR #106· issue #105
- **Versión del módulo:** servidor 0.13.5-SNAPSHOT · cliente 0.13.5-SNAPSHOT (incluido en la release v0.1.0)
- **Datos de prueba:** informe `INF-001`, DNI `12345678Z`, médico `MED-001` (ficticios).

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (variante ligera) y conjetura de errores, combinadas con each use y pairwise (comprobado con PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU17-diseno-pruebas.md`, más los modelos PICT `CdU17-SI` y `CdU17-VI`.
- **Clases de prueba:**
  - Servidor: `ServicioImagenesImplCdU17Test`, `ImagenRepositorioEnMemoriaCdU17Test`, `ImagenRepositorioMySqlCdU17Test`, `SistemaPacsSimuladoCdU17Test`, `ControladorImagenesCdU17Test`.
  - Cliente: `ControladorCrearImagenImplCdU17Test`, `ClienteImagenesHttpCdU17Test`, `VentanaCrearImagenCdU17Test`.
- **Fallos encontrados:**
  - **Corregidos:** PF-3 (fichero solo «.png»), PF-4 (DNI sin validar), PF-6 (PACS sin referencia), PF-7 (`guardar(null)`), PF-8 (respuesta `null` del servidor), PF-9 (URL no válida).
  - **Pendientes del equipo:** PF-5 (identificadores repetidos con altas simultáneas; no se puede provocar en una prueba unitaria).
- **Resultado:** `mvn verify` → BUILD SUCCESS · 191 casos del CdU17
- **Informe completo:** página «Informes de prueba».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 4 | 6 | 7 | 8 | 7 | 32 |

Esfuerzo: 32 horas. Coste: 640 €.

---

# Iteración 2

| Caso de uso | Responsable |
|---|---|
| CdU13 – Solicitar prueba de seguimiento periódica | Roberto |
| CdU11 – Consultar prueba de seguimiento periódica | Lucas |
| CdU12 – Solicitar prueba diagnóstica | David |
| CdU18 – Consultar informe | Carlos |
| CdU02 – Confirmar cita | Alejandro |

---

## CdU13 – Solicitar prueba de seguimiento periódica (RF-08)

**Responsable:** Roberto · **Iteración:** 2 (elaboración) · **Versión:** 0.8.0 · **Prioridad:** 1 · **Rama:** `feature/CdU13-solicitar-prueba-seguimiento` · **Issue:** #58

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

---

## CdU11 – Consultar prueba de seguimiento periódica (RF-06)

**Responsable:** Lucas · **Iteración:** 2 (elaboración) · **Versión del módulo:** servidor 0.13.0 · cliente 0.13.0 · **Prioridad:** 1 · **Rama:** `feature/CdU11-consultar-prueba-seguimiento` · **Issue:** #64 (#62 servidor, #63 cliente)

El usuario de historial consulta las pruebas de seguimiento periódicas de un paciente (las que prescribe un médico con el CdU13): qué prueba es, cada cuánto se repite, cuándo toca la próxima, cuántas repeticiones están ya citadas y si el seguimiento sigue en curso o ha terminado.

### 1. Requisitos
- **RF-06:** «El sistema debe permitir a los pacientes acceder a información sobre pruebas de seguimiento y revisiones periódicas.»
- **Actor:** usuario de historial (paciente o médico)
- **Precondiciones:** el paciente está registrado. Las pruebas de seguimiento las ha prescrito un médico con el CdU13.
- **Flujo principal:**
  1. El usuario abre «CdU11 · Consultar prueba de seguimiento periódica», escribe el DNI del paciente y pulsa «Consultar».
  2. El cliente envía la consulta al servidor (`GET /seguimientos?dniPaciente=`).
  3. El servidor valida el DNI y busca las pruebas de seguimiento del paciente (las del CdU13).
  4. De cada una calcula la próxima fecha, la fecha de fin, cuántas repeticiones están citadas, el estado (en curso o finalizado) y la periodicidad en texto («Cada 2 semanas»).
  5. El cliente muestra los seguimientos, primero los que están en curso, y las repeticiones del seleccionado.
- **Flujos alternativos:**
  - DNI vacío o en blanco → el cliente avisa sin llamar al servidor; si llega al servidor, este lo rechaza (400).
  - El paciente no tiene pruebas de seguimiento → se informa con un mensaje y las tablas quedan vacías.
  - Falla la base de datos → error genérico, sin detalles internos.
  - No hay conexión, o la respuesta está vacía o mal formada → se muestra un error de conexión.
- **Postcondiciones:** no se modifica ningún dato (es una consulta).

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaConsultarSeguimientos | Interfaz (boundary) | Recoger el DNI y mostrar los seguimientos y sus repeticiones |
| ControladorConsultarSeguimientos | Control | Enviar la consulta y decidir qué muestra la vista |
| ControladorConsultaSeguimientos | Control | Recibir la petición y traducir el resultado o los errores en un mensaje |
| ServicioConsultaSeguimiento | Control | Validar el DNI, resumir cada seguimiento y ordenarlos |
| ServicioSolicitudSeguimiento (CdU13) | Control | Dar las pruebas de seguimiento del paciente |
| SolicitudSeguimiento (CdU13) | Entidad | La prueba de seguimiento con su periodicidad y repeticiones |
| SeguimientoPeriodico | Entidad | Resumen para la consulta: próxima fecha, fin, citadas, estado y periodicidad |

**Modelo de análisis**

<img width="2591" height="282" alt="CdU11-analisis" src="https://github.com/user-attachments/assets/b432229f-5dc5-4136-b402-22088fbbc351" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009).
- **Paquetes:** `prueba` (modelo, compartido con el CdU13), `controlador`, `vista`.
- **API REST:** `GET /seguimientos?dniPaciente=` → **200** con la lista (aunque esté vacía), **400** si el DNI se rechaza. Comparte ruta con el `POST /seguimientos` del CdU13.
- **Comunicación por interfaces:** `ServicioConsultaSeguimiento`, `ServicioSolicitudSeguimiento`, `ClienteConsultaSeguimientos`, `ControladorConsultarSeguimientos`, `VistaConsultarSeguimientos`.
- **Reutilización (D-015):** no crea entidades ni repositorios: usa el bloque `prueba` del CdU13 y su `ServicioSolicitudSeguimiento.buscarPorPaciente`, y en el cliente añade `consultarSeguimientos` a `ClienteSeguimientosHttp`. Del CdU10 reutiliza `DniPacienteInvalidoException` y el mensaje de sin conexión. El reloj se inyecta (`Clock`) para poder probar con cualquier fecha.

**Modelo de diseño**

<img width="3404" height="1056" alt="CdU11-diseno" src="https://github.com/user-attachments/assets/59189f6e-ac84-455d-b79b-b85b2c93ecd1" />

**Diagrama de secuencia**

<img width="2102" height="1089" alt="CdU11-secuencia" src="https://github.com/user-attachments/assets/dd3cbaf1-6ae0-4cc3-a356-aa4cab1df4f6" />

### 4. Implementación
- **Servidor:**
  - `prueba/`: `ServicioConsultaSeguimientoImpl`, `ServicioConsultaSeguimiento`, `SeguimientoPeriodico`, `ResultadoConsultaSeguimientos`.
  - `controlador/`: `ControladorConsultaSeguimientos`, `RutasConsultaSeguimientos`.
- **Cliente:**
  - `prueba/`: `ClienteConsultaSeguimientos`, `SeguimientoPeriodico`, `ResultadoConsultaSeguimientos`; método `consultarSeguimientos` en `ClienteSeguimientosHttp` (CdU13).
  - `controlador/`: `ControladorConsultarSeguimientosImpl`.
  - `vista/`: `VentanaConsultarSeguimientos` (JavaFX), arrancada desde `AplicacionCliente`.
- **Rama y PR:** `feature/CdU11-consultar-prueba-seguimiento` · PR #92 · issues #64 (#62 servidor, #63 cliente)
- **Versión del módulo:** servidor 0.13.0 · cliente 0.13.0
- **Datos de prueba:** DNI `12345678Z`, inicio `31/01/2027` (ficticios).

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (variante pesada) y conjetura de errores, combinadas con each use y pairwise (comprobado con PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU11-diseno-pruebas.md`, más el modelo PICT `CdU11-SS`.
- **Clases de prueba:**
  - Servidor: `ServicioConsultaSeguimientoImplCdU11Test`, `ControladorConsultaSeguimientosCdU11Test` y la prueba de integración `RutasConsultaSeguimientosTest`.
  - Cliente: `ControladorConsultarSeguimientosImplCdU11Test`, `ClienteSeguimientosHttpConsultaCdU11Test`, `VentanaConsultarSeguimientosCdU11Test`.
- **Fallos encontrados:**
  - **Corregidos:** PF-1 (cuerpo `null` del servidor), PF-2 (URL no válida que escapaba como `IllegalArgumentException`), PF-3 (DNI null en el controlador del servidor), PF-4 (respuesta vacía en el controlador del cliente). Además, una regresión en el CdU13 que causaba el CU11 (C.4 del diseño), también corregida.
  - **Pendientes del equipo:** ninguno.
- **Resultado:** `mvn verify` → BUILD SUCCESS · servidor 963 tests · cliente 817 tests · 170 casos del CdU11, todos correctos.
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 3 | 4 | 5 | 4 | 18 |

Esfuerzo: 18 horas. Coste: 360 €.

---

## CdU12 – Solicitar prueba diagnóstica (RF-6)

**Responsable:** David · **Iteración:** 2 · **Versión:** 0.4.0-SNAPSHOT (pre-reversionado) · **Prioridad:** 1 · **Rama:** `feature/CU12-solicitar-prueba-diagnostica` · **Issue:** #75 (#77 servidor, #76 cliente)

Se registra una solicitud de prueba diagnóstica asociada a un paciente y a una prueba del catálogo (radiografía, ecografía, mamografía, TAC o resonancia magnética), con una prioridad (urgente, preferente u ordinaria). La solicitud queda en estado pendiente, a la espera de que se le asigne cita (CdU25).

### 1. Requisitos

- **RF-6:** el sistema debe permitir registrar una solicitud de prueba diagnóstica asociada a un paciente y a una prueba seleccionada. *(El código RF definitivo debe contrastarse con el documento de requisitos; la issue #75 no lo indica.)*
- **Actor:** Médico
- **Precondiciones:** existe un paciente dado de alta (CdU22) con sesión HTTP que permite identificarlo por su DNI. El catálogo de pruebas está accesible y el servidor disponible.
- **Flujo principal:**
  1. El usuario abre «CU12 · Solicitar prueba diagnóstica». El cliente pide el catálogo (`GET /pruebas-disponibles`) y la ventana muestra las opciones.
  2. El usuario elige el tipo de prueba y la prioridad y pulsa «Solicitar prueba».
  3. El controlador comprueba que ambos están seleccionados y bloquea el envío para evitar solicitudes duplicadas.
  4. El cliente envía la solicitud (`POST /solicitudes`, con `tipoPrueba` y `prioridad` en JSON).
  5. El servidor obtiene el DNI de la sesión; el servicio valida los datos y que la prueba esté en el catálogo.
  6. El servicio crea la solicitud (identificador con prefijo `SOL-`, estado `PENDIENTE`) y el repositorio la guarda.
  7. El servidor responde **201** con el resultado y el cliente muestra el identificador y el estado, y vuelve a habilitar el envío.
- **Flujos alternativos:**
  * No se puede cargar el catálogo → error de comunicación.
  * No se ha elegido tipo de prueba o prioridad → el cliente avisa y no envía nada.
  * No hay sesión autenticada → **401**.
  * Petición mal formada, datos obligatorios ausentes o prueba no disponible → **400** con el mensaje del error.
  * Falla la persistencia → **500** y el cliente informa de que no se pudo registrar.
  * El servidor no responde → error de comunicación; no se presenta como registrada.
  * Se intenta enviar otra solicitud con un envío en curso → el controlador ignora la segunda invocación.
- **Postcondiciones:** si termina bien, la solicitud queda guardada, asociada al paciente y a la prueba, en estado `PENDIENTE`. Si se rechaza, no se muestra confirmación de éxito.
- **Reglas de validación:** el DNI sale de la sesión, no del cuerpo JSON; no puede ser nulo, vacío ni solo espacios; los datos de la solicitud son obligatorios; el tipo de prueba debe estar en el catálogo; la prioridad debe estar informada y ser válida; el identificador lo genera el servidor.

### 2. Análisis

| Clase de análisis              | Tipo                                | Responsabilidad                                                                   |
| ------------------------------ | ----------------------------------- | --------------------------------------------------------------------------------- |
| VentanaSolicitarPrueba         | Interfaz (boundary)                 | Mostrar las pruebas, permitir elegir tipo y prioridad y pedir el envío            |
| ControladorSolicitarPruebaImpl | Control                             | Cargar las pruebas, validar las selecciones y coordinar el envío sin duplicados   |
| ClienteSolicitudesHttp         | Interfaz de comunicación (boundary) | Consultar el catálogo y enviar las solicitudes por la API REST                    |
| RutasSolicitudes               | Control                             | Recibir las peticiones, identificar al paciente por la sesión y gestionar respuestas |
| ControladorSolicitudes         | Control                             | Coordinar la consulta del catálogo y el registro de solicitudes                   |
| ServicioSolicitudesImpl        | Control                             | Validar, comprobar la prueba, crear la solicitud y pedir su persistencia          |
| CatalogoPruebas                | Entidad                             | Dar la lista de pruebas disponibles y comprobar si una puede solicitarse          |
| SolicitudRepositorio           | Entidad                             | Definir la persistencia y consulta de solicitudes                                 |
| SolicitudRepositorioMySql      | Entidad                             | Guardar y consultar solicitudes en MySQL                                          |
| SolicitudRepositorioEnMemoria  | Entidad                             | Guardar y consultar solicitudes en memoria                                        |
| SolicitudPrueba                | Entidad                             | Solicitud con identificador, paciente, prueba, prioridad y estado                 |
| DatosSolicitudPrueba           | Datos de transferencia              | Llevar el tipo de prueba y la prioridad del cliente al servidor                   |
| ResultadoSolicitud             | Datos de respuesta                  | Resultado de la operación: mensaje, identificador y estado                        |

**Modelo de análisis**

<img width="1642" height="372" alt="image" src="https://github.com/user-attachments/assets/b13fee50-8b91-46cb-92e4-842d9c721257" />

### 3. Diseño

- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia en MySQL, o en memoria si no está definida `MYSQL_URL` (D-010).
- **Paquetes:** `solicitud` (modelo), `controlador`, `vista`.
- **API REST:**
  * `GET /pruebas-disponibles` → catálogo de pruebas disponibles.
  * `POST /solicitudes` → **201** si se registra, **400** si la petición está mal formada o los datos no son válidos, **401** si el paciente no está autenticado, **500** si hay un error interno o de persistencia.
  * El cuerpo contiene `tipoPrueba` y `prioridad`; el DNI se obtiene del atributo de sesión `dniPaciente`.
- **Comunicación por interfaces:**
  * `ClienteSolicitudes`: `obtenerPruebasDisponibles()` y `solicitar(DatosSolicitudPrueba)`.
  * `ControladorSolicitarPrueba`: `cargarPruebas()` y `solicitar()`.
  * `VistaSolicitarPrueba`: `mostrarPruebas(List<String>)`, `obtenerTipoPrueba()`, `obtenerPrioridad()`, `establecerEnviando(boolean)`, `mostrarExito(String)` y `mostrarError(String)`.
  * `ServicioSolicitudes`: `listarPruebasDisponibles()` y `solicitar(String dniPaciente, DatosSolicitudPrueba)`.
  * `SolicitudRepositorio.guardar(SolicitudPrueba)`.
- **Modelo de datos:** `SolicitudPrueba` (`id`, `dniPaciente`, `tipoPrueba`, `prioridad`, `estado`). Estados: `PENDIENTE` y `CITADA`. Prioridades: `URGENTE`, `PREFERENTE` y `ORDINARIO`.
- **Persistencia:** tabla `solicitud`, con clave primaria `id` y clave externa `dni_paciente` hacia `paciente(dni)`.
- **Reutilización:** el servidor comparte `SolicitudRepositorio` con el CdU25 (que recoge las solicitudes pendientes) y con el CdU10.

**Modelo de diseño**

**Cliente**

<img width="867" height="838" alt="image" src="https://github.com/user-attachments/assets/40871415-0b7b-490f-9383-c3f452c5a7cd" />

**Servidor**

<img width="1703" height="723" alt="image" src="https://github.com/user-attachments/assets/a31d1a73-9a64-4fe2-93c7-a93cd77dc2fd" />

**Diagrama de secuencia**

<img width="941" height="667" alt="image" src="https://github.com/user-attachments/assets/59068de5-71a7-42e5-9bea-e43e5e9fb97e" />

### 4. Implementación

- **Servidor:**
  * `solicitud/`: `SolicitudPrueba`, `DatosSolicitudPrueba`, `ResultadoSolicitud`, `EstadoSolicitud`, `PrioridadSolicitud`, `CatalogoPruebas`, `DatosSolicitudInvalidosException`, `ServicioSolicitudes`, `ServicioSolicitudesImpl`, `SolicitudRepositorio`, `SolicitudRepositorioMySql`, `SolicitudRepositorioEnMemoria`.
  * `controlador/`: `ControladorSolicitudes`, `RutasSolicitudes`.
  * `schema.sql`: tabla `solicitud` (identificador, DNI del paciente, tipo de prueba, prioridad y estado inicial).
  * `Servidor`: registra `RutasSolicitudes` junto con las rutas del resto de casos de uso.
- **Cliente:**
  * `solicitud/`: `ClienteSolicitudes`, `ClienteSolicitudesHttp`, `DatosSolicitudPrueba`, `ResultadoSolicitud`, `ErrorComunicacionException`.
  * `controlador/`: `ControladorSolicitarPrueba`, `ControladorSolicitarPruebaImpl`.
  * `vista/`: `VistaSolicitarPrueba`, `VentanaSolicitarPrueba` (JavaFX), arrancada desde `AplicacionCliente` (opción «CU12 · Solicitar prueba diagnóstica»).
- **Catálogo implementado:** Radiografía, Ecografía, Mamografía, TAC y Resonancia magnética.
- **Rama y PR:** `feature/CU12-solicitar-prueba-diagnostica` · PR #78 (integrado en `develop`). Rediseño de pruebas: PR #97 (pendiente de revisión e integración).
- **Issues:** #75 (grupo funcional), #77 (servidor), #76 (cliente).
- **Versión del módulo:** servidor `0.4.0-SNAPSHOT` · cliente `0.4.0-SNAPSHOT` (padre `0.3.0-SNAPSHOT`)
- **Datos de prueba:** tipos de prueba del catálogo, las tres prioridades, DNI ficticio de paciente autenticado y solicitudes con estado inicial `PENDIENTE`.
- **Pendiente de integración:** el inicio de sesión debe establecer la sesión que usa `RutasSolicitudes` para recuperar `dniPaciente`, y el cliente HTTP debe compartir las cookies de sesión con el Login.

### 5. Pruebas

- **Técnicas (T.4):** clases de equivalencia, valores límite (variante ligera), conjetura de errores, each use y pairwise, y cobertura de decisiones. Se usan JUnit 5 (`@Nested`, `@ParameterizedTest`, `@CsvFileSource`), dobles manuales y un servidor HTTP local.
- **Diseño de pruebas:** `docs/testing/CdU12-diseno-pruebas.md`, más el modelo PICT `CdU12-SP` y su semilla.
- **Clases de prueba:**
  * Servidor: `ServicioSolicitudesImplCdU12Test`, `ControladorSolicitudesCdU12Test`, `SolicitudRepositorioMySqlCdU12Test`, `SolicitudRepositorioEnMemoriaCdU12Test`.
  * Cliente: `ControladorSolicitarPruebaImplCdU12Test`, `ClienteSolicitudesHttpCdU12Test`, `VentanaSolicitarPruebaCdU12Test`.
- **Datos de prueba:** ficheros CSV en `servidor/src/test/resources/cdu12/` y `cliente/src/test/resources/cdu12/`.
- **Fallos encontrados:**
  * **Corregidos:** PX-1 (al actualizar el catálogo, la ventana conservaba una prueba seleccionada que ya no estaba disponible; ahora se limpia también el valor del `ComboBox` en `mostrarPruebas`).
  * **Pendientes del equipo:** ninguno.
- **Cobertura:** las comprobaciones de JaCoCo pasan. Global: servidor 85,4 % de líneas y 70,3 % de ramas; cliente 80,1 % de líneas y 85,8 % de ramas. La cobertura agregada de `SolicitudRepositorioMySql` incluye métodos de búsqueda compartidos que no son del CdU12.
- **Resultado:** `mvn verify` → BUILD SUCCESS · 50 tests nuevos del CdU12 (servidor 31, cliente 19) · servidor 873 tests (866 pasan, 7 omitidos preexistentes) · cliente 725 tests.
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo

| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
| ---------- | -------- | ------ | -------------- | ------- | ----- |
| 3          | 4        | 5      | 6              | 5       | 23    |

Esfuerzo: 23 horas. Coste: 460 €.

---

## CdU18 – Consultar informe (RF-12)

**Responsable:** Carlos · **Fase:** Elaboración · **Iteración:** 2 · **Issue:** #65 · **PR:** #82 · cierra #66 y #81

### 1. Requisitos

- **RF-12:** el sistema debe permitir a los médicos y pacientes consultar los informes e imagenes de sus pacientes. Este caso de uso cubre el listado y el detalle de los informes.
- **Actor:** Usuario de Historial (Médico y Paciente).
- **Precondiciones:**
  - El usuario actúa está identificado (Actualmente no, se dará cuando se implemente el inicio de sesión.
  - Existe un historial clínico accesible para recuperar los informes.
  - El servidor está accesible.
- **Flujo principal:**
  1. El usuario abre la ventana “Consultar informe” desde el menú del cliente.
  2. Introduce el DNI del paciente y pulsa “Consultar informes”.
  3. El cliente envía `GET /informes?dniPaciente=…`.
  4. El servidor valida el parámetro y consulta en el historial clínico, y devuelve la lista de resúmenes de informes.
  5. El cliente muestra la tabla con información breve de cada informe.
  6. El médico selecciona una fila de la tabla.
  7. El cliente envía `GET /informes/{idInforme}`.
  8. El servidor valida el identificador, obtiene el informe del historial clínico y devuelve un informe con todos sus datos.
  9. El cliente muestra el detalle completo del informe y el botón “Volver a la lista”.
- **Flujos alternativos:**
  - A1. Ningún informe seleccionado o no incluye DNI del paciente: No se realiza la petición.
  - A2. Identificador no válido o no se encuentra el informe: el servidor informa del error
  - A3. Historial clínico no disponible: Se informa.
  - A4. No hay conexión con el servidor: Se informa.
- **Postcondiciones:** el historial clínico no se modifica. El médico obtiene el listado de informes del paciente y, si selecciona uno, el detalle completo del informe.
- **Reglas de validación:**
  - `dniPaciente`: obligatorio y no vacío; el controlador cliente lo recorta antes de enviarlo.
  - `idInforme`: debe ser numérico, mayor que cero y existente.

### 2. Análisis

| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| `VentanaConsultarInforme` | Interfaz (boundary) | Recoger el DNI y la fila seleccionada; mostrar la tabla, el detalle y los mensajes |
| `ControladorConsultarInforme` | Control | Validar la entrada local, pedir los datos al cliente y decidir qué muestra la vista |
| `ControladorInforme` | Control | Recibir la petición REST, delegar en el servicio y traducir los errores a resultados HTTP |
| `ServicioInforme` | Control | Validar DNI e identificador y coordinar la consulta con el historial clínico |
| `Informe` | Entidad | Datos del informe |
| `InformeResumido` | Entidad | Resumen del informe para pode identificar un informe |
| `HistorialClinico` | Actor (sistema externo) | Proporcionar los informes de un paciente y el informe concreto por su id |

**Modelo de análisis**

<img width="1214" height="288" alt="Diagrama Analisis It2" src="https://github.com/user-attachments/assets/36d8f107-171a-45c6-bbc2-6973fd66fdb6" />


### 3. Diseño

- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Los informes se leen del historial clínico externo simulado, no de MySQL: `HistorialClinicoSimulado` usa `servidor/src/main/resources/HistorialClinicoBBDD.csv`. D-010 no aplica a este CU porque los informes los gestiona un actor externo.
- **Paquetes:** `cliente` con `vista`, `controlador` e `informe`; `servidor` con `informe`, `controlador` y `sistemasexternos`.
- **API REST:**
  - `GET /informes?dniPaciente=…` → 200 con una lista de `InformeResumen { id, especialidad, fecha }`; 400 si falta el parámetro; 503 si el historial clínico no está disponible.
  - `GET /informes/{idInforme}` → 200 con `InformeRespuesta` (los 14 campos del informe); 400 si el id no es válido; 404 si no existe; 503 si el historial clínico no está disponible.
- **Comunicación por interfaces:** `VistaConsultarInforme`, `ControladorConsultarInforme`, `ClienteInformes`, `ServicioInforme`, `HistorialClinico` y `Rutas`. Las implementaciones se inyectan por constructor.

**Modelo de diseño**

  **Cliente**

<img width="1179" height="702" alt="Diagrama Clases It2 Cliente" src="https://github.com/user-attachments/assets/975b7ca0-0116-4a08-82d0-e1942a4f3b3b" />

  **Servidor**

<img width="1153" height="814" alt="Diagrama Clases It2 Servidor" src="https://github.com/user-attachments/assets/91267021-35e3-4ed9-9761-614f694f9b21" />


**Diagrama de secuencia**

<img width="3107" height="2607" alt="Diagrama Secuencia It2" src="https://github.com/user-attachments/assets/6a857bbf-c8b5-422f-a119-19cd0209dff7" />


### 4. Implementación

- **Servidor:**
  - `informe/`: `ServicioInforme`, `ServicioInformeImpl`, `Informe`, `InformeResumen`, `InformeRespuesta`, `InformeNoEncontradoException`, `DniPacienteInvalidoException`, `DatosInformeInvalidosException`, `HistorialClinicoNoDisponibleException`.
  - `sistemasexternos/`: `HistorialClinico`, `HistorialClinicoSimulado` (persistencia en `HistorialClinicoBBDD.csv`; `getInformes` filtra por DNI y `getInforme` busca por id).
  - `controlador/`: `Rutas`, `RutasInforme`, `ControladorInforme`. `registrar()` añade `GET /informes` y `GET /informes/{idInforme}` a los ya existentes del CdU16.
  - `Servidor`: arranque; monta `new RutasInforme(new ControladorInforme(new ServicioInformeImpl(new HistorialClinicoSimulado())))`.
- **Cliente:**
  - `informe/`: `ClienteInformes`, `ClienteInformesHttp`, `InformeResumen`, `InformeRespuesta`, `ErrorComunicacionException`.
  - `controlador/`: `ControladorConsultarInforme`, `ControladorConsultarInformeImpl`.
  - `vista/`: `VistaConsultarInforme`, `VentanaConsultarInforme` (tabla con ID, Especialidad y Fecha; detalle en `TextArea` no editables; botón “Volver a la lista”).
  - `AplicacionCliente`: menú “CU18 · Consultar informe” y método `abrirConsultarInforme`, que conecta `alPulsarListar(controlador::listarInformes)` y `alSeleccionarInforme(controlador::obtenerInforme)` con `ClienteInformesHttp` usando `SERVIDOR_URL` (por defecto `http://localhost:7070`).

### 5. Pruebas
Las pruebas se diseñaron conforme a las técnicas de T.4, siguiendo el diseño de `CdU18-diseno-pruebas.md`. Se aplicaron **clases de equivalencia, valores límite, each use, MC/DC y conjetura de errores**. No se usó pairwise, ya que las unidades consideradas no requerían combinar más de dos variables independientes. Los getters y setters se excluyeron como unidades de prueba.

| Clase de pruebas | Casos ejecutados | Fallos |
|---|---:|---:|
| `ServicioInformeImplCdU18Test` | 9 | 0 |
| `ControladorInformeCdU18Test` | 5 | 0 |
| `RutasInformeCdU18Test` | 8 | 0 |
| `HistorialClinicoSimuladoCdU18Test` | 4 | 0 |
| `ClienteInformesHttpCdU18Test` | 12 | 0 |
| `ControladorConsultarInformeImplCdU18Test` | 9 | 0 |
| `VentanaConsultarInformeCdU18Test` | 4 | 0 |
| **Total** | **51** | **0** |

No se encontraron fallos PX; no hay fallos corregidos ni pendientes. La ejecución de `mvn verify` finalizó con **BUILD SUCCESS**.

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 2 | 2 | 3 | 2 | 11 |

Esfuerzo: 11 horas. Coste: 220 €.

---

## CdU02 – Confirmar cita (RF-02)

**Responsable:** Alejandro · **Iteración:** 2 (elaboración) · **Versión del módulo:** servidor 0.13.5-SNAPSHOT · cliente 0.13.5-SNAPSHOT · **Prioridad:** 2 · **Rama:** `feature/CU2-confirmar-cita` · **Issue:** #37 (#38, #39)

El paciente confirma que acudirá a una cita que le han asignado. Solo puede confirmar sus propias citas, que estén asignadas y que no hayan pasado.

### 1. Requisitos
- **RF-02:** el sistema debe permitir a los pacientes consultar y gestionar sus citas programadas (confirmación, solicitud de cambio o cancelación).
- **Actor:** paciente.
- **Relación:** Confirmar cita es `<<include>>` de Consultar cita (CdU01).
- **Precondiciones:** el paciente tiene una cita asignada (CdU25).
- **Flujo principal:**
  1. El paciente abre la ventana «Confirmar cita» y escribe el código de la cita y su DNI.
  2. El cliente envía la confirmación al servidor (`POST /citas/{idCita}/confirmacion`).
  3. El servidor busca la cita, comprueba que es del paciente, que está ASIGNADA y que no ha pasado, y la guarda como CONFIRMADA.
  4. El cliente muestra la confirmación con la fecha y la sala.
- **Flujos alternativos:**
  - Falta el código o el DNI → se rechaza con un mensaje.
  - La cita no existe o es de otro paciente → «No existe la cita ... para este paciente» (no se revelan citas ajenas).
  - La cita ya está confirmada o ya ha pasado → se rechaza.
  - Falla la base de datos → se muestra un error interno, sin detalles.
  - No hay conexión con el servidor → se muestra un error de conexión.
- **Postcondiciones:** la cita queda en estado CONFIRMADA.
- **Reglas:** el DNI se compara sin distinguir mayúsculas; los espacios del principio y del final del código y del DNI se ignoran.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaConfirmarCita | Interfaz (boundary) | Recoger el código y el DNI y mostrar el resultado |
| ControladorConfirmarCita | Control | Enviar la confirmación y decidir qué muestra la vista |
| ControladorConfirmacionCitas | Control | Recibir la petición y traducir los errores en un resultado |
| ServicioConfirmacionCitas | Control | Comprobar que la cita se puede confirmar y cambiar su estado |
| Cita | Entidad | Datos de la cita y su estado |
| CitaRepositorio | Entidad | Buscar y actualizar citas |

**Modelo de análisis**

<img width="1732" height="118" alt="CdU2-analisis" src="https://github.com/user-attachments/assets/29eb1a84-1b23-4753-b613-a52ea99787a1" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia en MySQL, o en memoria si no está definida `MYSQL_URL` (D-010).
- **Paquetes:** `cita` (modelo), `controlador`, `vista`.
- **API REST:** `POST /citas/{idCita}/confirmacion` → **200** si se confirma, **400** si se rechaza (con un mensaje en `ResultadoConfirmacion`).
- **Comunicación por interfaces:** `ServicioConfirmacionCitas`, `CitaRepositorio`, `ClienteConfirmacionCitas`, `ControladorConfirmarCita`, `VistaConfirmarCita`.

**Modelo de diseño**

<img width="2347" height="995" alt="CdU2-diseno" src="https://github.com/user-attachments/assets/0404610d-8733-4830-9e22-0c179946c8c0" />

**Diagrama de secuencia**

<img width="1794" height="885" alt="CdU2-secuencia" src="https://github.com/user-attachments/assets/80825fbc-87e0-4ff5-a4e1-73c2f899defa" />

### 4. Implementación
- **Servidor:**
  - `cita/`: `ServicioConfirmacionCitasImpl`, `Cita`, `EstadoCita`, `CitaRepositorioMySql` y `CitaRepositorioEnMemoria` (métodos `buscarPorId` y `actualizar`), `DatosConfirmacionInvalidosException`, `CitaNoEncontradaException`, `CitaNoConfirmableException`.
  - `controlador/`: `ControladorConfirmacionCitas`, `RutasConfirmacionCitas`.
- **Cliente:**
  - `cita/`: `ClienteConfirmacionCitasHttp`, `DatosConfirmacionCita`, `ResultadoConfirmacion`, `ErrorComunicacionException`.
  - `controlador/`: `ControladorConfirmarCitaImpl`.
  - `vista/`: `VentanaConfirmarCita`, arrancada desde `AplicacionCliente`.
- **Ramas y PR:** `feature/CU2-confirmar-cita` · PR #50; pruebas y correcciones: `bugfix/CdU17-CdU2-pruebas-y-correcciones` · PR #106 · issue #105
- **Versión del módulo:** servidor 0.13.5-SNAPSHOT · cliente 0.13.5-SNAPSHOT (incluido en la release v0.1.0)
- **Datos de prueba:** cita `CITA-SOL-001`, DNI `12345678Z`, sala `SALA-RX-1` (ficticios).

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (variante ligera) y conjetura de errores, combinadas con each use y pairwise (comprobado con PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU2-diseno-pruebas.md`, más el modelo PICT `CdU2-SC`.
- **Clases de prueba:**
  - Servidor: `ServicioConfirmacionCitasImplCdU2Test`, `CitaRepositorioEnMemoriaCdU2Test`, `CitaRepositorioMySqlCdU2Test`, `ControladorConfirmacionCitasCdU2Test`.
  - Cliente: `ControladorConfirmarCitaImplCdU2Test`, `ClienteConfirmacionCitasHttpCdU2Test`, `VentanaConfirmarCitaCdU2Test`.
- **Fallos encontrados:**
  - **Corregidos:** PF-1 (fallo de la base de datos en el controlador), PF-3 (citas pasadas), PF-8 (respuesta `null`), PF-9 (código con espacios), PF-10 (cita sin DNI), PF-11 (estado desconocido en MySQL), PF-12 (URL no válida), PF-13 (`actualizar(null)`).
  - **Pendientes del equipo:** PF-2 (cuerpo `null` en `RutasConfirmacionCitas`, fuera de las unidades probadas).
- **Resultado:** `mvn verify` → BUILD SUCCESS · 153 casos del CdU2
- **Informe completo:** página «Informes de prueba».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 2 | 2 | 3 | 2 | 11 |

Esfuerzo: 11 horas. Coste: 220 €.

---

## CdU19 – Consultar imagen (Req10)

### 1. Requisitos
- **Req10:** el médico debe poder consultar las imágenes de las pruebas de sus pacientes.
- **Actor:** médico
- **Precondiciones:** el médico está identificado en el cliente (hasta que exista el inicio de sesión, se indica con la variable `MEDICO`; por defecto `MED-001`). Las imágenes se han creado antes con el CdU17 · Crear imagen.
- **Flujo principal:**
  1. El médico escribe el DNI del paciente y pulsa «Buscar imágenes» (`GET /pacientes/{dni}/imagenes`, cabecera `X-Medico`).
  2. El servidor devuelve las imágenes de ese paciente que ha creado ese médico, de la más reciente a la más antigua, sin el contenido.
  3. El médico elige una imagen y pulsa «Ver imagen» (`GET /imagenes/{id}`).
  4. El servidor comprueba que la imagen existe y que es del médico, y la devuelve con su contenido (Base64).
  5. El cliente muestra sus datos y, si es PNG o JPG, una vista previa.
- **Flujos alternativos:**
  - El DNI está vacío o no hay ninguna imagen seleccionada → el cliente avisa y no llama al servidor.
  - Falta el médico, el DNI o el id → se rechaza con un mensaje.
  - El paciente no tiene imágenes de ese médico → lista vacía con un aviso.
  - La imagen no existe o es de otro médico → se rechaza.
  - Falla la base de datos → se rechaza con un mensaje genérico.
  - No hay conexión o la respuesta no es válida → se muestra un error de conexión.
  - La imagen es DICOM u otro formato → se muestran los datos sin vista previa.
- **Postcondiciones:** ninguna: consultar no modifica nada.
- **Reglas:** el médico, el DNI y el id son obligatorios (se recortan los espacios); un médico solo ve las imágenes que ha creado él.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaConsultarImagen | Interfaz (boundary) | Recoger el DNI, mostrar el listado, la imagen elegida y su vista previa |
| ControladorConsultarImagen | Control | Pedir el listado y la imagen y decidir qué muestra la vista |
| ControladorImagenes | Control | Recibir la petición y traducir los errores en un resultado |
| ServicioImagenes | Control | Validar los datos, filtrar por médico, ordenar y comprobar el acceso |
| ImagenRepositorio | Entidad | Buscar imágenes por paciente y por id |
| Imagen | Entidad | Imagen de una prueba: informe, paciente, médico, fichero, contenido, fecha y referencia RIS/PACS |

**Modelo de análisis**
<img width="1635" height="124" alt="CdU19-analisis" src="https://github.com/user-attachments/assets/de3ddb39-de1f-410c-b543-127da5178c77" />


### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia en MySQL, o en memoria si no está definida `MYSQL_URL` (D-010).
- **Paquetes:** `informe` (modelo, compartido con el CdU17), `controlador`, `vista`.
- **API REST:**
  - `GET /pacientes/{dni}/imagenes` (cabecera `X-Medico`) → **200** con la lista (sin contenido), **400** si se rechaza.
  - `GET /imagenes/{id}` (cabecera `X-Medico`) → **200** con la imagen y su contenido en Base64, **400** si se rechaza.
- **Comunicación por interfaces:** `ServicioImagenes`, `ImagenRepositorio`, `ClienteConsultaImagenes` (separada de la del CdU17), `ControladorConsultarImagen`, `VistaConsultarImagen`.
- **Listado ligero:** el listado no lleva el contenido (`ResumenImagen`); el contenido solo viaja al abrir una imagen.
- **Fuentes de los diagramas:** `docs/diseno/CdU19/` (PlantUML).

**Modelo de diseño**

<img width="3658" height="923" alt="CdU19-diseno" src="https://github.com/user-attachments/assets/51d2e9f8-c948-4d54-b928-ae354cb7cbbd" />

**Diagrama de secuencia**
<img width="2169" height="1374" alt="CdU19-secuencia" src="https://github.com/user-attachments/assets/195a492e-c914-41d2-9578-1aa8b9fa517c" />


### 4. Implementación
- **Servidor:**
  - `informe/`: `ServicioImagenesImpl` (`listarImagenesPaciente`, `consultarImagen`), `Imagen`, `ImagenRepositorioEnMemoria`, `ImagenRepositorioMySql`, `ResumenImagen`, `RespuestaListadoImagenes`, `ResultadoListadoImagenes`, `ResultadoConsultaImagen`, `ImagenNoEncontradaException`, `AccesoDenegadoException`.
  - `controlador/`: `ControladorImagenes`, `RutasImagenes`.
- **Cliente:**
  - `informe/`: `ClienteConsultaImagenesHttp`, `ResumenImagen`, `ImagenConsultada`, `RespuestaListadoImagenes`, `RespuestaConsultaImagen`.
  - `controlador/`: `ControladorConsultarImagenImpl`.
  - `vista/`: `VentanaConsultarImagen`, arrancada desde `AplicacionCliente` (botón «CdU19 · Consultar imagen»).
- **Rama y PR:** PR #54 · Correcciones y pruebas: `bugfix/CdU19-pruebas-y-correcciones` · PR #___ (issue #107)
- **Versión del módulo:** servidor `0.13.8-SNAPSHOT` · cliente `0.13.8-SNAPSHOT` (padre `0.1.0`)

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite y conjetura de errores, combinadas con each use y pairwise (comprobado con PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU19-diseno-pruebas.md`, más los modelos PICT `CdU19-SL` y `CdU19-SI`.
- **Clases de prueba:**
  - Servidor: `ServicioImagenesImplCdU19Test`, `ControladorImagenesCdU19Test`, `ImagenRepositorioEnMemoriaCdU19Test`, `RespuestaListadoImagenesCdU19Test`.
  - Cliente: `ControladorConsultarImagenImplCdU19Test`, `ClienteConsultaImagenesHttpCdU19Test`, `VentanaConsultarImagenCdU19Test`.
- **Fallos encontrados:**
  - **Corregidos:** PF-1 (no se recortaban los espacios del médico, el DNI y el id), PF-4 (respuesta `null` o incompleta del servidor), PF-5 (URL del servidor no válida), PF-6 (ver imagen con un id vacío llamaba al servidor).
  - **Pendientes del equipo (`@Disabled`):** PF-2 (si el médico distingue mayúsculas), PF-3 (si se valida el formato del DNI).
- **Cobertura:** métodos del CdU19 al 100 % de líneas y ramas; `VentanaConsultarImagen` 94 % de líneas (detalle en el diseño de pruebas, anexo C).
- **Resultado:** `mvn verify` → BUILD SUCCESS · 291 tests nuevos (187 servidor, 104 cliente) · 0 fallos
- **Informe completo:** página «Informes de pruebas».

---

# Iteración 3

| Caso de uso | Responsable |
|---|---|
| CU3 - Solicitar cambio de cita | Carlos |
| CdU27 – Cancelar cita solicitada | Lucas |
| CdU26 – Reprogramar cita | Roberto |
| CdU20 – Registrar realización de prueba | David |
| CdU04 – Cancelar cita | Alejandro |

---

## CU3 – Solicitar cambio de cita (RF-2)

**Responsable:** Carlos · **Iteración:** 3 · **Fase:** Construcción · **Versión:** v0.18.0  · **Prioridad:** 2 · **Rama:** `feature/CU3-solicitar-cambio-cita` · **Issue:** #85

### 1. Requisitos

- **RF-2:** El sistema debe permitir a los pacientes consultar y gestionar sus citas programadas (confirmación, solicitud de cambio o cancelación).
- **Actor:** paciente.
- **Precondiciones:**
  - El paciente proporciona su DNI. En este flujo el DNI se envía explícitamente; no se presupone que haya inicio de sesión.
  - La cita existe, pertenece al paciente y está en el futuro, con estado `ASIGNADA` o `CONFIRMADA`.
- **Flujo principal:**
  1. El paciente abre «Solicitar cambio de cita» desde el menú.
  2. Introduce el DNI y solicita cargar sus citas.
  3. El cliente consulta `GET /citas?dni=...` al servidor.
  4. El cliente muestra las citas futuras `ASIGNADA` o `CONFIRMADA`.
  5. El paciente elige una cita, introduce fecha/hora propuesta y motivo.
  6. El cliente envía `POST /citas/{idCita}/cambios` con la solicitud de cambio al servidor.
  7. El servidor valida los datos de la solicitud.
  8. El servidor registra una solicitud `PENDIENTE`, sin modificar la cita.
  9. El cliente muestra el resultado y el identificador de la solicitud.
- **Flujos alternativos:**
  - A1. DNI vacío al cargar: se informa al paciente y no se consulta al servidor.
  - A2. Datos incompletos o fecha propuesta no futura: se rechaza la solicitud.
  - A3. Cita inexistente, cita pasada, perteneciente a otra persona: se rechaza la solicitud.
  - A4. Fallo al guardar o al conectar con el servidor: se informa del error; no se confirma la creación.
- **Postcondiciones:** si la solicitud se acepta, queda registrada como `PENDIENTE`; la cita original permanece intacta.
- **Reglas de validación:**
  - DNI, identificador de cita, motivo y fecha/hora propuesta son obligatorios.
  - La fecha propuesta y la fecha actual de la cita deben ser futuras.
  - La cita debe pertenecer al DNI indicado.
  - Solo se admiten citas `ASIGNADA` o `CONFIRMADA`.

### 2. Análisis

| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| `VentanaSolicitarCambioCita` | Interfaz (boundary) | Recoger el DNI, la cita, la fecha/hora y el motivo; mostrar el resultado. |
| `ControladorSolicitarCambioCita` | Control | Cargar y filtrar citas; validar datos de vista y coordinar la solicitud |
| `ControladorCambioCitas` | Control | Invocar el servicio y traducir errores a `ResultadoCambioCita`. |
| `ServicioCambioCitas` | Control de negocio | Validar la cita y registrar el cambio pendiente. |
| `Cita` | Entidad | Representar la cita que se solicita cambiar, sin alterarla. |
| `SolicitudCambioCita` | Entidad | Registrar los datos de la solicitud y el estado `PENDIENTE`. |
| `SolicitudCambioCitaRepositorio` | Control | Guardar solicitudes y buscar las existentes por cita. |

**Modelo de análisis**

<img width="1233" height="242" alt="Diagrama Analisis It3" src="https://github.com/user-attachments/assets/094df5ef-63f2-4e26-9ee9-a1f03b27312a" />


### 3. Diseño

- **Arquitectura:** cliente-servidor, MVC en cliente, JavaFX para la interfaz y API REST Javalin con JSON/Jackson.
- **Identificación para consultas:** `GET /citas` sin parámetro conserva el flujo autenticado de CU1 y obtiene el DNI de la sesión. `GET /citas?dni=...` permite consultar las citas del DNI indicado, según el flujo de CU3.
- **API REST:**
  - `GET /citas?dni=...` → `200` con las citas del DNI; `400` si el parámetro está presente pero vacío.
  - `GET /citas` → `200` con las citas de la sesión; `401` si no hay sesión.
  - `POST /citas/{idCita}/cambios` → `201` con `ResultadoCambioCita` si se registra; `400` si se rechaza o el cuerpo no es válido.
- **Comunicación por interfaces:** `ClienteCitas`, `ClienteCambioCitas`, `VistaSolicitarCambioCita`, `ServicioCambioCitas` y `SolicitudCambioCitaRepositorio`. Las implementaciones se conectan por constructor en los composition roots.
- **Persistencia:** repositorio en memoria si no está configurado `MYSQL_URL`; repositorio MySQL en caso contrario. El esquema añade `solicitud_cambio_cita`.
- **DNI:** el flujo de CU3 confía en el DNI declarado por el cliente y lo contrasta con el de la cita; no equivale a autenticación. La ruta de consulta por DNI permite indicar una identidad explícita.

**Modelo de diseño**

  **Cliente**

<img width="2444" height="1124" alt="Diagrama Clases It3 Cliente" src="https://github.com/user-attachments/assets/4025c4f4-7291-47d8-a41c-6689d924a5f2" />

  **Servidor**

<img width="1913" height="1514" alt="Diagrama Clases It3 Servidor" src="https://github.com/user-attachments/assets/0df4cf2d-c597-4559-b34c-21f8db4db0d2" />


**Diagrama de secuencia**

  **Cargar citas**
  (Solo está representado la secuencia de lo añadido, lo reutilizado no se representa)

<img width="1629" height="800" alt="Diagrama Secuencia It3 Cargar citas" src="https://github.com/user-attachments/assets/d19dee7e-45d1-44d1-a167-166c56e60b8e" />

  **Solicitar cambio**
  (Una vez están las citas cargadas)

<img width="2303" height="1147" alt="Diagrama Secuencia It3 Solicitar cambio" src="https://github.com/user-attachments/assets/0de75fbb-bbe8-4b07-bb8d-d11d3991ab8a" />

### 4. Implementación

- **Servidor:**
  - `cita/`: `SolicitudCambioCita`, `EstadoSolicitudCambio`, `DatosCambioCita`, `ResultadoCambioCita`, excepciones, `ServicioCambioCitas` y su implementación.
  - Persistencia: `SolicitudCambioCitaRepositorio` con implementaciones en memoria y MySQL.
  - `controlador/`: `ControladorCambioCitas` y `RutasCambioCitas`.
  - `RutasCitas`: mantiene la consulta autenticada sin parámetro y admite la consulta explícita `?dni=...`.
  - `Servidor`: crea el repositorio y registra la ruta de cambios.
  - `schema.sql`: tabla `solicitud_cambio_cita`.
- **Cliente:**
  - `cita/`: `ClienteCambioCitas`, `ClienteCambioCitasHttp`, y DTOs.
  - `controlador/`: `ControladorSolicitarCambioCita` y su implementación.
  - `vista/`: `VistaSolicitarCambioCita` y `VentanaSolicitarCambioCita`.
  - `AplicacionCliente`: opción de menú y cableado de la ventana.
  - El controlador filtra las citas recibidas por fecha futura y estado antes de mostrarlas.

Las rutas se encuentran en `RutasCitas.java` y `RutasCambioCitas.java`; la lógica de negocio, en `ServicioCambioCitasImpl.java`.

### 5. Pruebas

**Alcance:** pruebas unitarias de `solicitarCambio` y `cargarCitas`. Para `cargarCitas` se verificó solo la lógica nueva de validación, filtrado y presentación; no se repitieron las pruebas de la consulta reutilizada.

**Técnicas:** clases de equivalencia (*each use*), *pairwise* con semillas PICT, valores límite, conjetura de errores, constructores y decisiones/MC/DC. Se usaron dobles para aislar dependencias y un reloj fijo para los casos temporales.

**Casos CdU3 por clase:**

| Módulo | Clase de test | Casos |
|---|---|---:|
| Servidor | `ServicioCambioCitasImplCdU3Test.java` | 35 |
| Servidor | `SolicitudCambioCitaRepositorioEnMemoriaCdU3Test.java` | 4 |
| Servidor | `SolicitudCambioCitaRepositorioMySqlCdU3Test.java` | 7 |
| Servidor | `ControladorCambioCitasCdU3Test.java` | 17 |
| Cliente | `ClienteCambioCitasHttpCdU3Test.java` | 21 |
| Cliente | `ControladorSolicitarCambioCitaImplCdU3Test.java` | 34 |
| Cliente | `VentanaSolicitarCambioCitaCdU3Test.java` | 21 |
| **Total CdU3** | **7 clases** | **139** |

**Fallos:** PX-1, que conservaba la cita anterior al actualizar la lista de la ventana, se corrigió poniendo a `null` el valor del `ComboBox`; su prueba de regresión pasa. También se corrigió el matcher del mock en `CitaRepositorioMySqlCdU01Test.java` para que coincidiera con la consulta SQL actual. No quedan PX pendientes.

**Resultado de `mvn verify`:** PASS. Servidor: 1.318 tests, 0 fallos, 0 errores y 10 omitidos. Cliente: 1.175 tests, 0 fallos, 0 errores y 0 omitidos. Los 139 tests CdU3 pasan.

**Cobertura:** se ejecutaron los casos diseñados para las unidades incluidas y sus técnicas. No hay porcentaje JaCoCo disponible: no se generaron `jacoco.exec` ni `jacoco.xml`, así que no se informa cobertura de líneas o ramas.

**Dudas de especificación pendientes, no defectos PX:** plazo mínimo/máximo de la propuesta; si el límite de 500 caracteres del motivo es requisito funcional; autenticación/autorización para personal administrativo; y estados de cita permitidos en futuras ampliaciones.

### 6. Esfuerzo

| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 3 | 4 | 5 | 4 | 18 |

Esfuerzo: 18 horas. Coste: 360 €.
---

## CdU27 – Cancelar cita solicitada (RF-18)

**Responsable:** Lucas · **Iteración:** 3 (construcción) · **Versión del módulo:** servidor 0.15.0-SNAPSHOT · cliente 0.15.0-SNAPSHOT · **Prioridad:** 1 · **Rama:** `feature/CdU27-cancelar-cita` · **Issue:** #110 (#111 servidor, #112 cliente)

El personal administrativo cancela una cita que ya estaba asignada, indicando el motivo. La cita no se borra: queda como cancelada para los informes de cancelaciones (RF-23) y la sala queda libre a esa hora.

### 1. Requisitos
- **RF-18:** «El sistema debe permitir al personal administrativo la asignación, reprogramación y cancelación de citas de las pruebas solicitadas por los médicos.» El CdU27 es la parte de cancelación.
- **Actor:** personal administrativo
- **Precondiciones:** la cita existe (CdU25), está `ASIGNADA` o `CONFIRMADA` y todavía no ha pasado.
- **Flujo principal:**
  1. El administrativo abre «CdU27 · Cancelar cita solicitada», escribe el código de la cita y el motivo, y pulsa «Cancelar cita».
  2. El cliente pide confirmación («¿Seguro que quiere cancelar la cita…? No se puede deshacer»).
  3. El cliente envía `POST /citas/{idCita}/cancelacion` con el motivo.
  4. El servidor comprueba los datos, que la cita existe, que está `ASIGNADA` o `CONFIRMADA` y que no ha pasado.
  5. La cita y su solicitud pasan a `CANCELADA` y se guarda el motivo con la fecha de la cancelación.
  6. El cliente muestra la confirmación y limpia el formulario.
- **Flujos alternativos:**
  - Falta el código o el motivo → el cliente avisa sin llamar al servidor; si llega así al servidor, responde 400.
  - Motivo de más de 200 caracteres, cita inexistente, ya cancelada, ya realizada (CdU20) o ya pasada → se rechaza con un mensaje.
  - El administrativo no confirma → no se envía nada.
  - Falla la base de datos → mensaje genérico, sin detalles internos, y no cambia nada.
  - No hay conexión o la respuesta no es válida → error de comunicación.
- **Postcondiciones:** la cita y su solicitud quedan `CANCELADA`, el motivo queda registrado y la sala queda libre. Si algo falla, no cambia nada (todo o nada).
- **Reglas de validación:** código y motivo obligatorios (se recortan los espacios); motivo de 200 caracteres como máximo; solo se cancelan citas `ASIGNADA` o `CONFIRMADA` futuras.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaCancelarCita | Interfaz (boundary) | Recoger el código y el motivo, pedir confirmación y mostrar el resultado |
| ControladorCancelarCita (cliente) | Control | Enviar la cancelación y decidir qué muestra la vista |
| ControladorCancelacionCitas (servidor) | Control | Recibir la petición y traducir el resultado o los errores en un mensaje |
| ServicioCancelacionCitas | Control | Validar, comprobar el estado y la fecha, y cancelar cita y solicitud (todo o nada) |
| Cita (CdU25) | Entidad | La cita que se cancela |
| SolicitudPrueba (CdU25) | Entidad | La solicitud de la prueba de esa cita |
| Cancelacion | Entidad | Registro de la cancelación: cita, motivo y fecha |

**Modelo de análisis**

<img width="2457" height="467" alt="CdU27-analisis" src="https://github.com/user-attachments/assets/354c002c-b98a-4e77-a555-3e063330dfcb" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Citas y solicitudes en MySQL o en memoria (D-010); el registro de cancelaciones, en memoria.
- **Paquetes:** `cita` y `solicitud` (modelo, compartidos con el CdU25), `controlador`, `vista`.
- **API REST:** `POST /citas/{idCita}/cancelacion` con `{"motivo"}` → **200** si se cancela, **400** si se rechaza (con el mensaje en `ResultadoCancelacion`).
- **Comunicación por interfaces:** `ServicioCancelacionCitas`, `CitaRepositorio`, `SolicitudRepositorio`, `CancelacionRepositorio`, `ClienteCancelacionCitas`, `ControladorCancelarCita`, `VistaCancelarCita`.
- **Reutilización y decisiones (D-016):** usa las mismas citas y solicitudes que el CdU25. Añade `CANCELADA` a `EstadoCita` y `EstadoSolicitud`; `existeCitaEn` ya no cuenta las citas canceladas. Reloj inyectado (`Clock`) para probar el límite «la cita es ahora». Integrado con el CdU20: una cita `REALIZADA` no se puede cancelar.

**Modelo de diseño**

  **Cliente**
<img width="2084" height="579" alt="CdU27-diseno-cliente" src="https://github.com/user-attachments/assets/3be599cc-a5e7-4edf-95ac-5ad343fa1dad" />

  **Servidor**
<img width="2262" height="760" alt="CdU27-diseno-servidor" src="https://github.com/user-attachments/assets/e714f725-5599-4abd-a812-d17d4bc5f5a8" />

**Diagrama de secuencia**

<img width="3088" height="1593" alt="CdU27-secuencia" src="https://github.com/user-attachments/assets/f7cf0038-cfca-4309-abb0-c89610366982" />

### 4. Implementación
- **Servidor:**
  - `cita/`: `ServicioCancelacionCitas`, `ServicioCancelacionCitasImpl`, `Cancelacion`, `CancelacionRepositorio`, `CancelacionRepositorioEnMemoria`, `DatosCancelacionCita`, `ResultadoCancelacion`, `CitaNoCancelableException`, `DatosCancelacionInvalidosException`. Cambios: `EstadoCita` (+`CANCELADA`) y `CitaRepositorio.existeCitaEn` (en memoria y MySQL).
  - `solicitud/`: `EstadoSolicitud` (+`CANCELADA`).
  - `controlador/`: `ControladorCancelacionCitas`, `RutasCancelacionCitas`.
- **Cliente:**
  - `cita/`: `ClienteCancelacionCitas`, `ClienteCancelacionCitasHttp`, `DatosCancelacionCita`, `ResultadoCancelacion`.
  - `controlador/`: `ControladorCancelarCita`, `ControladorCancelarCitaImpl`.
  - `vista/`: `VistaCancelarCita`, `VentanaCancelarCita` (JavaFX), arrancada desde `AplicacionCliente` (botón «CdU27 · Cancelar cita solicitada»).
- **Rama y PR:** `feature/CdU27-cancelar-cita` · PR #113 · decisión D-016 en `docs/D-016-cu27`
- **Versión del módulo:** servidor 0.15.0-SNAPSHOT · cliente 0.15.0-SNAPSHOT
- **Datos de prueba:** cita `CITA-SOL-001`, DNI `12345678Z` (ficticios).

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (variante pesada) y conjetura de errores, combinadas con each use y pairwise (comprobado con PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU27-diseno-pruebas.md`, más los modelos PICT `CdU27-SN` y `CdU27-HN`.
- **Clases de prueba:**
  - Servidor: `ServicioCancelacionCitasImplCdU27Test`, `ControladorCancelacionCitasCdU27Test` y la prueba de integración `RutasCancelacionCitasTest`.
  - Cliente: `ClienteCancelacionCitasHttpCdU27Test`, `ControladorCancelarCitaImplCdU27Test`, `VentanaCancelarCitaCdU27Test`.
- **Fallos encontrados:**
  - **Corregidos:** PF-1 (si fallaba guardar el registro, la cita quedaba cancelada sin motivo), PF-2 (el cliente HTTP con datos o código `null` lanzaba `NullPointerException`), PF-3 (un error inesperado devolvía un 500 sin mensaje). Además, al integrar el CdU20 se podía cancelar una cita `REALIZADA` (corregido), y se arregló un test del CdU2 que usaba `CANCELADA` como estado desconocido.
  - **Pendientes del equipo (`@Disabled`):** PX-1 (si el límite de 200 caracteres cuenta los emojis como uno).
- **Cobertura:** servidor 88 % de instrucciones y 78 % de ramas; cliente 84 % de instrucciones y 87 % de ramas (proyecto completo).
- **Resultado:** `mvn verify` → BUILD SUCCESS · 168 casos del CdU27 (1 omitido, PX-1).
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 2 | 2 | 3 | 2 | 11 |

Esfuerzo: 11 horas. Coste: 220 €.


## CdU5 – Notificar (Req2)

### 1. Requisitos
- **Req2:** el sistema debe poder enviar notificaciones a los pacientes y guardar su historial.
- **Actor:** personal sanitario o administrativo.
- **Precondiciones:** el paciente está dado de alta (CdU22). Para enviar un SMS, el paciente tiene teléfono.
- **Flujo principal:**
  1. El usuario escribe el DNI del paciente, elige el canal (SMS o aplicación), y escribe el asunto y el mensaje.
  2. El cliente envía la notificación (`POST /notificaciones`).
  3. El servidor valida los datos, busca al paciente, decide el destino (su teléfono o su DNI en la aplicación), la entrega a través de la pasarela y la guarda con un número `NOT-nnn` y la fecha de envío.
  4. El cliente muestra la confirmación, vacía el asunto y el mensaje y recarga el historial del paciente (`GET /pacientes/{dni}/notificaciones`), de la más reciente a la más antigua.
- **Flujos alternativos:** sin canal → aviso sin llamar al servidor; falta el DNI, el asunto o el mensaje, o son demasiado largos → rechazo con el motivo; el paciente no existe → rechazo; SMS a un paciente sin teléfono → rechazo; pasarela no disponible → rechazo y no se guarda; fallo de la base de datos → mensaje genérico; sin conexión o respuesta no válida → error de conexión.
- **Postcondiciones:** la notificación queda entregada y guardada en el historial del paciente.
- **Reglas:** DNI, canal, asunto (máx. 100) y mensaje (máx. 500) obligatorios; se recortan los espacios y el DNI se pasa a mayúsculas.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaNotificar | Interfaz (boundary) | Recoger los datos, mostrar el resultado y el historial |
| ControladorNotificar | Control | Enviar la notificación, recargar el historial y decidir qué muestra la vista |
| ControladorNotificaciones | Control | Recibir la petición y traducir los errores en un resultado |
| ServicioNotificaciones | Control | Validar, buscar al paciente, decidir el destino, entregar y guardar |
| PasarelaNotificaciones | Interfaz con un sistema externo | Entregar el SMS o el aviso en la aplicación |
| Paciente | Entidad | DNI y teléfono del destinatario |
| Notificacion / NotificacionRepositorio | Entidad | Notificación enviada y su historial |

**Modelo de análisis**

<img width="1735" height="310" alt="CdU5-analisis" src="https://github.com/user-attachments/assets/c653e2ee-8d4e-45c4-b6a1-2ede3fd1b28f" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). MySQL, o en memoria si no está definida `MYSQL_URL` (D-010).
- **Paquetes:** `notificacion` (modelo), `controlador`, `vista`.
- **API REST:** `POST /notificaciones` → 201 si se envía / 400 si se rechaza; `GET /pacientes/{dni}/notificaciones` → 200 con el historial / 400.
- **Comunicación por interfaces:** `ServicioNotificaciones`, `NotificacionRepositorio`, `PasarelaNotificaciones`, `ClienteNotificaciones`, `ControladorNotificar`, `VistaNotificar`.
- **Reutilización:** `TipoNotificacion` (GENERAL, CITA, INFORME) permite que el CdU6 y el CdU7 usen el mismo servicio.
- **Reloj inyectado** (`Clock`) para conocer la fecha de envío en las pruebas.
- **Fuentes de los diagramas:** `docs/diseno/CdU5/` (PlantUML).

**Modelo de diseño**
<img width="3249" height="1112" alt="CdU5-diseno" src="https://github.com/user-attachments/assets/5f2ffda5-b0d9-4d66-b828-d6e35f7b5bee" />


**Diagrama de secuencia**
<img width="2066" height="1431" alt="CdU5-secuencia" src="https://github.com/user-attachments/assets/308a3567-769b-429b-a861-0c7000946ebc" />


### 4. Implementación
- **Servidor:** `notificacion/` (`ServicioNotificacionesImpl`, `Notificacion`, `DatosNotificacion`, `CanalNotificacion`, `TipoNotificacion`, `NotificacionRepositorioEnMemoria`, `NotificacionRepositorioMySql`, `PasarelaNotificacionesSimulada`, excepciones) y `controlador/` (`ControladorNotificaciones`, `RutasNotificaciones`). Tabla `notificacion` en `schema.sql`.
- **Cliente:** `notificacion/ClienteNotificacionesHttp`, `controlador/ControladorNotificarImpl`, `vista/VentanaNotificar` (botón «CdU5 · Notificar»).
- **Rama y PR:** `feature/CdU5-notificar` · PR #___ (issues #55, #56, #57 y #118)
- **Versión del módulo:** servidor `0.17.0-SNAPSHOT` · cliente `0.17.0-SNAPSHOT` (padre `0.1.0`)

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (pesada), conjetura de errores, each use, pairwise (PICT), cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU5-diseno-pruebas.md` y modelo PICT `CdU5-SN`.
- **Fallos:** corregidos PF-2, PF-5 y PF-6; pendiente del equipo PF-1 (`@Disabled`).
- **Resultado:** `mvn verify` → BUILD SUCCESS · 245 tests nuevos (150 servidor, 95 cliente) · 0 fallos. Informe completo en «Informes de pruebas».

## CdU26 – Reprogramar cita (RF-18)

**Responsable:** Roberto · **Iteración:** 3 (construcción) · **Versión del módulo:** servidor 0.16.0-SNAPSHOT · cliente 0.16.0-SNAPSHOT · **Prioridad:** 2 · **Rama:** `feature/CdU26-Reprogramar-cita` · **Issue:** #___

El personal administrativo busca una cita por su código o por el DNI del paciente y la cambia a otra fecha y hora, indicando el motivo. La cita se queda en la misma sala, vuelve a ASIGNADA para que el paciente confirme la nueva fecha (CdU2) y guarda el historial de cambios.

### 1. Requisitos
- **RF-18:** «El sistema debe permitir al personal administrativo la asignación, reprogramación y cancelación de citas de las pruebas solicitadas por los médicos.» El CdU26 es la parte de reprogramación.
- **Actor:** personal administrativo
- **Precondiciones:** la cita existe (CdU25) y está `ASIGNADA` o `CONFIRMADA`.
- **Flujo principal:**
  1. El administrativo abre «CdU26 · Reprogramar cita», escribe el código de la cita o el DNI del paciente y pulsa «Buscar».
  2. El cliente envía `GET /citas/busqueda?texto=` y muestra las citas encontradas en una tabla.
  3. El administrativo elige una cita, escribe la nueva fecha, la hora y el motivo, y pulsa «Reprogramar».
  4. El cliente envía `POST /citas/{idCita}/reprogramacion` con la nueva fecha y el motivo.
  5. El servidor comprueba los datos, que la cita existe y se puede reprogramar, que la nueva fecha es futura y distinta de la actual, que cabe en el horario del servicio y que la sala está libre.
  6. La cita pasa a la nueva fecha, vuelve a `ASIGNADA`, guarda el motivo y suma una reprogramación.
  7. El cliente muestra la confirmación y vuelve a cargar la tabla.
- **Flujos alternativos:**
  - Búsqueda vacía o sin resultados → el cliente avisa.
  - No hay cita seleccionada, o la fecha, la hora o el motivo están vacíos o mal escritos (31/02, 24:00) → el cliente avisa sin llamar al servidor.
  - Falta el motivo, el código o la fecha, o la fecha no es futura o es la misma que ya tenía → se rechaza con un mensaje.
  - La cita no existe o está en un estado que no se puede reprogramar (`REALIZADA`, `CANCELADA`) → se rechaza.
  - La cita no cabe en el horario (08:00–20:00) o se solapa con otra cita no cancelada de la sala → se rechaza.
  - Falla la base de datos → mensaje genérico, sin detalles internos, y no cambia nada.
  - No hay conexión o la respuesta no es válida → error de comunicación.
- **Postcondiciones:** la cita queda con la nueva fecha, en estado `ASIGNADA`, con el motivo del cambio y el contador de reprogramaciones actualizado. La sala y la solicitud no cambian.
- **Reglas de validación:** motivo, código y fecha obligatorios (el motivo se recorta); solo se reprograman citas `ASIGNADA` o `CONFIRMADA`; la fecha nueva debe ser futura y distinta de la actual; la cita dura 30 minutos y debe empezar y terminar entre las 08:00 y las 20:00 (D-011); no puede solaparse con otra cita no cancelada de la misma sala.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaReprogramarCita | Interfaz (boundary) | Buscar citas, recoger la nueva fecha, hora y motivo y mostrar el resultado |
| ControladorReprogramarCita (cliente) | Control | Enviar la búsqueda y la reprogramación y decidir qué muestra la vista |
| ControladorReprogramacionCitas (servidor) | Control | Recibir la petición y traducir el resultado o los errores en un mensaje |
| ServicioReprogramacionCitas | Control | Validar los datos, el estado, la fecha, el horario y el solape, y reprogramar |
| Cita (CdU25) | Entidad | La cita que se reprograma, con su historial de cambios |
| EstadoCita | Entidad | Estados de la cita: solo `ASIGNADA` y `CONFIRMADA` se pueden reprogramar |
| CitaRepositorio | Entidad | Buscar citas, comprobar solapes y guardar la cita reprogramada |

**Modelo de análisis**

<img width="2365" height="1056" alt="image" src="https://github.com/user-attachments/assets/7a5c2031-b900-400d-9e0d-19e10c527bc6" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia en MySQL, o en memoria si no está definida `MYSQL_URL` (D-010).
- **Paquetes:** `cita` (modelo, compartido con el CdU25, el CdU2, el CdU20 y el CdU27), `controlador`, `vista`.
- **API REST:**
  - `GET /citas/busqueda?texto=` → **200** con la lista de citas (por código o por DNI), **500** si falla la consulta.
  - `POST /citas/{idCita}/reprogramacion` con `{"nuevaFechaHora", "motivo"}` → **200** si se reprograma, **400** si se rechaza (con el mensaje en `ResultadoReprogramacion`).
- **Comunicación por interfaces:** `ServicioReprogramacionCitas`, `CitaRepositorio`, `ClienteReprogramacionCitas`, `ControladorReprogramarCita`, `VistaReprogramarCita`.
- **Decisiones:**
  - D-011: duración de 30 minutos y horario de 08:00 a 20:00, como constantes de `Cita`.
  - D-012: lista blanca de estados reprogramables; la cita vuelve a `ASIGNADA` y guarda su historial (`motivoCambio`, `numReprogramaciones`), que `actualizar` no puede perder.
- **Reloj inyectado** (`Clock`) en el servicio, para probar «fecha futura» con instantes exactos.
- **Integración:** `existeSolapamiento` no cuenta las citas canceladas (CdU27). `RutasReprogramacionCitas` se registra antes que `RutasRealizacionPrueba` (CdU20), porque `GET /citas/{idCita}` también encaja con `/citas/busqueda`.

**Modelo de diseño**

<img width="1316" height="897" alt="image" src="https://github.com/user-attachments/assets/5e59602f-7a88-4553-877f-04627b99fe9d" />
**Diagrama de secuencia**

<img width="1176" height="1009" alt="image" src="https://github.com/user-attachments/assets/dd54d2b8-d8ce-4664-b7ab-1c5b7eafd6cb" />
### 4. Implementación
- **Servidor:**
  - `cita/`: `ServicioReprogramacionCitas`, `ServicioReprogramacionCitasImpl`, `DatosReprogramacionCita`, `ResultadoReprogramacion`, `DatosReprogramacionInvalidosException`, `CitaNoReprogramableException`, `FueraDeHorarioException`. Cambios: `Cita` (historial, `reprogramar` y constantes), `CitaRepositorio` (`existeSolapamiento`, y `actualizar` conserva el historial) en memoria y en MySQL, y `schema.sql` (columnas `motivo_cambio` y `num_reprogramaciones`).
  - `controlador/`: `ControladorReprogramacionCitas`, `RutasReprogramacionCitas`.
- **Cliente:**
  - `cita/`: `ClienteReprogramacionCitas`, `ClienteReprogramacionCitasHttp`, `DatosReprogramacionCita`, `ResultadoReprogramacion`.
  - `controlador/`: `ControladorReprogramarCita`, `ControladorReprogramarCitaImpl`.
  - `vista/`: `VistaReprogramarCita`, `VentanaReprogramarCita` (JavaFX), arrancada desde `AplicacionCliente` (botón «CdU26 · Reprogramar cita»).
- **Rama y PR:** `feature/CdU26-Reprogramar-cita` · PR #___
- **Versión del módulo:** servidor 0.16.0-SNAPSHOT · cliente 0.16.0-SNAPSHOT
- **Datos de prueba:** cita `CITA-SOL-001`, paciente `FICTICIO-001`, sala `SALA-RX-1` (ficticios).
- **Antes de probarlo con MySQL:** si la tabla `cita` ya existía, hay que ejecutar el `ALTER TABLE` comentado en `schema.sql`.

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (variante pesada en las fechas y el horario, ligera en el solape) y conjetura de errores, combinadas con each use y pairwise (algoritmo IPO, modelos PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU26-diseno-pruebas.md` (600 casos), más los modelos PICT `CdU26-SR`, `CdU26-VA`, `CdU26-CA` y `CdU26-MS`.
- **Clases de prueba:**
  - Servidor: `ServicioReprogramacionCitasImplCdU26Test`, `CitaCdU26Test`, `CitaRepositorioEnMemoriaDisenoCdU26Test`, `CitaRepositorioMySqlDisenoCdU26Test`, `ControladorReprogramacionCitasCdU26Test`.
  - Cliente: `ControladorReprogramarCitaImplCdU26Test`, `ClienteReprogramacionCitasHttpCdU26Test`, `VentanaReprogramarCitaCdU26Test`.
- **Fallos encontrados:**
  - **Corregidos:** PX-1 (fechas inexistentes en la ventana), PX-2 (motivo con solo caracteres de control), PX-3 (respuesta vacía del servidor), PX-4 (URL sin `http://`), PX-5 (desbordamiento con la fecha máxima), PX-6 (solape sin cita excluida distinto en MySQL y en memoria), PX-8 (la hora 24:00 se aceptaba como las 00:00, encontrado al ejecutar). Además, al integrar el CdU27, las citas canceladas ya no bloquean la reprogramación.
  - **Pendientes del equipo (`@Disabled`):** PX-7 (longitud máxima del motivo).
- **Cobertura:** `ServicioReprogramacionCitasImpl` 100 % de líneas y ramas; controladores, cliente HTTP y `ConversorFecha` 100 %; `VentanaReprogramarCita` 89 % de líneas y 92 % de ramas (sin los diálogos).
- **Resultado:** `mvn verify` → BUILD SUCCESS · servidor 2.250 tests (16 omitidos) · cliente 1.664 tests.
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 3 | 4 | 5 | 6 | 5 | 23 |

Esfuerzo: 23 horas. Coste: 460 €.

---

## CdU20 – Registrar realización de prueba (RF-11)

Responsable: David Iteración: 3 (fase de construcción) Versión: 0.14.0 Prioridad: 4 Requisito: RF-11 Rama: `feature/CdU20-registrar-realizacion-prueba` Issue: #101 (#102 servidor, #103 cliente)

### 1. Requisitos

- **RF-11:** el sistema debe permitir al médico consultar una cita existente y registrar que la prueba diagnóstica asociada se ha realizado, guardando las incidencias que se hayan producido y pasando la cita al estado `REALIZADA`.
- **Actor:** médico (el paciente es el beneficiario: la realización queda asociada a su cita y a su prueba)
- **Precondiciones:** la cita existe y el médico conoce su identificador. Para registrar la realización, la cita está en estado `ASIGNADA` o `CONFIRMADA`. La autenticación del médico queda fuera de este caso de uso.
- **Flujo principal:**
  1. El médico abre «CdU20 · Registrar realización de prueba», escribe el identificador de la cita y pulsa «Buscar cita».
  2. El cliente pide la cita al servidor (`GET /citas/{idCita}`).
  3. El servidor comprueba que existe y la devuelve; el cliente muestra el paciente, el tipo de prueba, la fecha, la sala y el estado.
  4. El médico escribe las incidencias, si las hay, y pulsa «Registrar realización».
  5. El cliente envía los datos al servidor (`POST /citas/{idCita}/realizacion`).
  6. El servidor comprueba que la cita existe y que su estado lo permite, guarda la realización con sus incidencias y pasa la cita a `REALIZADA`.
  7. El cliente muestra la cita con su nuevo estado y la confirmación.
- **Flujos alternativos:**
  * El identificador está vacío → el cliente avisa sin llamar al servidor.
  * La cita no existe → el servidor responde 404 y el cliente informa de que no se ha encontrado.
  * La cita no está `ASIGNADA` ni `CONFIRMADA`, o ya está `REALIZADA` → se rechaza y no se crea un segundo registro.
  * La petición está mal formada o los datos no son válidos → el servidor responde 400.
  * Falla la persistencia → el servidor responde 500 y no se confirma el registro.
  * No hay conexión con el servidor o la respuesta no se puede interpretar → se muestra un error y no se informa de un registro correcto.
- **Postcondiciones:** la realización queda guardada, asociada a la cita, con sus incidencias si las hay, y la cita pasa a `REALIZADA`. Si falla algo, la cita no queda a medio actualizar.
- **Reglas de validación:** solo se registra la realización de citas `ASIGNADA` o `CONFIRMADA`; una cita inexistente no se puede modificar; no se registra dos veces la misma cita; las incidencias son opcionales y se guardan como texto; el registro y el cambio de estado se hacen juntos en MySQL.
- **Fuera de alcance:** citas en estado `REPROGRAMADA` (pendiente de integrar el CdU26).

### 2. Análisis

| Clase de análisis         | Tipo                | Responsabilidad                                                       |
| ------------------------- | ------------------- | --------------------------------------------------------------------- |
| VentanaRealizarPrueba     | Interfaz (boundary) | Recoger el identificador y las incidencias y mostrar la cita o el error |
| ControladorRealizarPrueba (cliente) | Control   | Buscar la cita, enviar el registro y decidir qué muestra la vista     |
| ControladorRealizacionPrueba (servidor) | Control | Recibir la petición y delegar en el servicio                      |
| ServicioRealizacionPrueba | Control             | Validar el estado de la cita y registrar la realización               |
| Cita                      | Entidad             | Cita de una prueba diagnóstica y su estado                            |
| RealizacionPrueba         | Entidad             | Realización registrada y sus incidencias                              |
| CitaRepositorio           | Entidad             | Buscar citas y guardar la realización junto con el cambio de estado   |

**Modelo de análisis**

<img width="890" height="362" alt="image" src="https://github.com/user-attachments/assets/d398af00-717f-45c4-8e6f-ddc4c28fdbd8" />


### 3. Diseño

- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia en MySQL, o en memoria si no está definida `MYSQL_URL` (D-010).
- **Paquetes:** `cita` (modelo), `controlador`, `vista`.
- **API REST:**
  * `GET /citas/{idCita}` → **200** con los datos de la cita, **404** si no existe.
  * `POST /citas/{idCita}/realizacion` → **201** si se registra, **400** si el JSON o el estado no son válidos, **404** si no existe la cita, **500** si falla la persistencia. El cuerpo lleva `incidencias` (puede ser `null`).
- **Comunicación por interfaces:** `ServicioRealizacionPrueba`, `CitaRepositorio`, `ClienteRealizacionPrueba`, `ControladorRealizarPrueba`, `VistaRealizarPrueba`.
- **Persistencia:** tabla `realizacion_prueba`, con el identificador de la cita como clave primaria y clave externa hacia `cita(id)` (como mucho una realización por cita). En MySQL se hace en una transacción: se actualiza el estado de la cita comprobando que está en un estado permitido y después se inserta la realización; si algo falla, se hace `rollback`.
- **Reutilización:** usa `Cita`, `EstadoCita` y `CitaRepositorio` del modelo de citas (CdU25) y `CitaPaciente` en el cliente.

**Modelo de diseño**

**Cliente**

<img width="910" height="863" alt="image" src="https://github.com/user-attachments/assets/be338ded-da80-4cf5-af9b-0a817f967726" />

**Servidor**

<img width="1152" height="841" alt="image" src="https://github.com/user-attachments/assets/89bda410-0c05-43b8-8f48-7f2a1b819068" />

**Diagrama de secuencia**

<img width="1091" height="740" alt="image" src="https://github.com/user-attachments/assets/c397b3f5-53ee-437b-b3ec-7051eeb5c1c0" />


### 4. Implementación

- **Servidor:**
  * `cita/`: `ServicioRealizacionPruebaImpl`, `ServicioRealizacionPrueba`, `RealizacionPrueba`, `DatosRealizacionPrueba`; amplían `CitaRepositorio`, `CitaRepositorioMySql` y `CitaRepositorioEnMemoria`.
  * `controlador/`: `ControladorRealizacionPrueba`, `RutasRealizacionPrueba`.
  * `schema.sql`: nueva tabla `realizacion_prueba`. Las instalaciones de MySQL que ya existan deben aplicar el cambio.
- **Cliente:**
  * `cita/`: `ClienteRealizacionPruebaHttp`, `ClienteRealizacionPrueba`, `DatosRealizacionPrueba`, `CitaPaciente`.
  * `controlador/`: `ControladorRealizarPruebaImpl`, `ControladorRealizarPrueba`.
  * `vista/`: `VentanaRealizarPrueba` (JavaFX), arrancada desde `AplicacionCliente` (opción «CdU20 · Registrar realización de prueba»).
- **Rama y PR:** `feature/CdU20-registrar-realizacion-prueba` · PR #109 · issues #101 (#102 servidor, #103 cliente)
- **Versión del módulo:** servidor `0.14.0-SNAPSHOT` · cliente `0.14.0-SNAPSHOT`

### 5. Pruebas

- **Técnicas (T.4):** clases de equivalencia, valores límite (variante ligera) y conjetura de errores, combinadas con each use y pairwise (con modelos PICT y semillas). Se separan las pruebas unitarias de las de integración HTTP con servidor local.
- **Diseño de pruebas:** `docs/testing/CdU20-diseno-pruebas.md`, más los modelos PICT y semillas de la carpeta `docs/testing/`.
- **Clases de prueba:**
  * Servidor: `ServicioRealizacionPruebaImplCdU20Test`, `CitaRepositorioMySqlCdU20Test`, `CitaRepositorioEnMemoriaCdU20Test`, `RutasRealizacionPruebaCdU20Test`.
  * Cliente: `ControladorRealizarPruebaImplCdU20Test`, `ClienteRealizacionPruebaHttpCdU20Test`, `VentanaRealizarPruebaCdU20Test`.
  * El controlador del servidor no tiene prueba unitaria propia (solo delega en el servicio); lo cubren las pruebas de rutas.
- **Fallos encontrados:** ninguno funcional (no hay PF/PX de CdU20).
  * **Pendiente del equipo:** el repositorio en memoria no comprueba que la cita recibida llegue como `REALIZADA` y el de MySQL sí. El servicio siempre la envía así, por lo que el flujo normal no lo muestra, pero hay que decidir si ambos deben aplicar la misma regla.
- **Cobertura:** los controles de JaCoCo del servidor se cumplen. En el cliente hay una advertencia porque la cobertura global de líneas (42 %) queda por debajo del 75 % configurado; es la del módulo completo, no la de las clases del CdU20.
- **Resultado:** `mvn clean verify` → BUILD SUCCESS · 134 tests del CdU20 en local (servidor 65, cliente 69), todos correctos · servidor 1822 tests (13 omitidos de otras suites) · cliente 798 tests. En GitHub Actions `VentanaRealizarPruebaCdU20Test` (12 tests) no se ejecuta porque el entorno no puede arrancar JavaFX; en local pasan todos.
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo

| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
| ---------- | -------- | ------ | -------------- | ------- | ----- |
| 2          | 3        | 4      | 5              | 4       | 18    |

Esfuerzo: 18 horas. Coste: 340 €.

El desarrollo se hace en la rama `feature/CdU20-registrar-realizacion-prueba`, creada desde `develop`, y entra por pull request con al menos una revisión aprobada.

---

## CdU04 – Cancelar cita (RF-02)

**Responsable:** Alejandro · **Iteración:** 3 (construcción) · **Versión del módulo:** servidor 0.18.0-SNAPSHOT · cliente 0.18.0-SNAPSHOT · **Prioridad:** 2 · **Rama:** `feature/CdU4-cancelar-cita` · **Issue:** #73 (#125 servidor, #74 cliente)

El paciente cancela una de sus citas indicando el motivo. Se aplican las mismas reglas que cuando cancela el personal administrativo (CdU27, D-016): la cita no se borra, queda cancelada para los informes de cancelaciones (RF-23) y la sala queda libre.

### 1. Requisitos
- **RF-02:** el sistema debe permitir a los pacientes consultar y gestionar sus citas programadas (confirmación, solicitud de cambio o cancelación).
- **Actor:** paciente.
- **Relación:** Cancelar cita es `<<include>>` de Consultar cita (CdU01).
- **Precondiciones:** el paciente tiene una cita asignada (CdU25), ASIGNADA o CONFIRMADA, que todavía no ha pasado.
- **Flujo principal:**
  1. El paciente abre «CdU4 · Cancelar mi cita» y escribe el código de la cita, su DNI y el motivo.
  2. El cliente pide confirmación («¿Seguro que quiere cancelar su cita…? No se puede deshacer»).
  3. El cliente envía `POST /citas/{idCita}/cancelacion-paciente` con el DNI y el motivo.
  4. El servidor comprueba los datos y que la cita es del paciente, y la cancela con el servicio del CdU27.
  5. La cita y su solicitud quedan CANCELADA y se registra el motivo con la fecha.
  6. El cliente muestra la confirmación y limpia el formulario.
- **Flujos alternativos:**
  - Falta un dato → el cliente avisa sin llamar al servidor; si llega así al servidor, responde 400.
  - El paciente no confirma → no se envía nada.
  - La cita no existe o es de otro paciente → «No existe la cita ... para este paciente» (no se revelan citas ajenas).
  - Motivo de más de 200 caracteres, cita ya cancelada, realizada o pasada → se rechaza con un mensaje.
  - Falla la base de datos → mensaje genérico, sin detalles, y no cambia nada (todo o nada).
  - No hay conexión o la respuesta no es válida → error de comunicación.
- **Postcondiciones:** la cita y su solicitud quedan CANCELADA y la cancelación queda registrada.
- **Reglas:** código, DNI y motivo obligatorios (se ignoran los espacios de los extremos); el DNI se compara sin distinguir mayúsculas; motivo de 200 caracteres como máximo.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaCancelarCitaPaciente | Interfaz (boundary) | Recoger código, DNI y motivo, pedir confirmación y mostrar el resultado |
| ControladorCancelarCitaPaciente (cliente) | Control | Enviar la cancelación y decidir qué muestra la vista |
| ControladorCancelacionCitasPaciente (servidor) | Control | Recibir la petición y traducir el resultado o los errores en un mensaje |
| ServicioCancelacionCitasPaciente | Control | Comprobar que la cita es del paciente y delegar la cancelación |
| ServicioCancelacionCitas (CdU27) | Control | Cancelar la cita y su solicitud y registrar el motivo (todo o nada) |
| Cita, SolicitudPrueba (CdU25) | Entidad | La cita que se cancela y su solicitud |
| Cancelacion (CdU27) | Entidad | Registro de la cancelación: cita, motivo y fecha |

**Modelo de análisis**

<img width="2141" height="261" alt="CdU4-analisis" src="https://github.com/user-attachments/assets/c1283ffa-26c7-4ebf-8c1a-a833d91070e0" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Citas y solicitudes en MySQL o en memoria (D-010).
- **Paquetes:** `cita` (modelo, compartido con el CdU25 y el CdU27), `controlador`, `vista`.
- **API REST:** `POST /citas/{idCita}/cancelacion-paciente` con `{"dniPaciente", "motivo"}` → **200** si se cancela, **400** si se rechaza (con el mensaje en `ResultadoCancelacion`).
- **Comunicación por interfaces:** `ServicioCancelacionCitasPaciente`, `ServicioCancelacionCitas`, `CitaRepositorio`, `ClienteCancelacionCitasPaciente`, `ControladorCancelarCitaPaciente`, `VistaCancelarCitaPaciente`.
- **Reutilización (D-016):** el CdU4 delega en el servicio del CdU27, y en `Servidor` los dos usan la misma instancia. Así las dos cancelaciones siguen las mismas reglas y quedan en el mismo registro.

**Modelo de diseño**

<img width="2513" height="837" alt="CdU4-diseno" src="https://github.com/user-attachments/assets/cdd17e2a-c096-4147-8986-adb96b7b2c52" />

**Diagrama de secuencia**

<img width="2135" height="976" alt="CdU4-secuencia" src="https://github.com/user-attachments/assets/dda3926e-b4ed-4311-92a9-3067fcf30582" />

### 4. Implementación
- **Servidor:**
  - `cita/`: `ServicioCancelacionCitasPaciente`, `ServicioCancelacionCitasPacienteImpl`, `DatosCancelacionCitaPaciente`.
  - `controlador/`: `ControladorCancelacionCitasPaciente`, `RutasCancelacionCitasPaciente`.
  - `Servidor`: un único servicio de cancelación para el CdU27 y el CdU4.
- **Cliente:**
  - `cita/`: `ClienteCancelacionCitasPaciente`, `ClienteCancelacionCitasPacienteHttp`, `DatosCancelacionCitaPaciente`.
  - `controlador/`: `ControladorCancelarCitaPaciente`, `ControladorCancelarCitaPacienteImpl`.
  - `vista/`: `VistaCancelarCitaPaciente`, `VentanaCancelarCitaPaciente`, arrancada desde `AplicacionCliente`.
- **Rama y PR:** `feature/CdU4-cancelar-cita` · PR #126 · issues #73 (#125, #74)
- **Versión del módulo:** servidor 0.18.0-SNAPSHOT · cliente 0.18.0-SNAPSHOT
- **Datos de prueba:** cita `CITA-SOL-001`, DNI `12345678Z`, sala `SALA-RX-1` (ficticios).

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (variante pesada para el motivo y límite «ahora» para la fecha) y conjetura de errores, combinadas con each use y pairwise (comprobado con PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU4-diseno-pruebas.md`, más los modelos PICT `CdU4-SP` y `CdU4-VA`.
- **Clases de prueba:**
  - Servidor: `ServicioCancelacionCitasPacienteImplCdU4Test`, `ControladorCancelacionCitasPacienteCdU4Test`, `RutasCancelacionCitasPacienteTest` (integración).
  - Cliente: `ClienteCancelacionCitasPacienteHttpCdU4Test`, `ControladorCancelarCitaPacienteImplCdU4Test`, `VentanaCancelarCitaPacienteCdU4Test`.
- **Fallos encontrados:** ninguno.
- **Resultado:** `mvn verify` → BUILD SUCCESS · 210 casos del CdU4 · cobertura: servidor 90 % · cliente 87 %
- **Informe completo:** página «Informes de prueba».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 2 | 2 | 3 | 2 | 11 |

Esfuerzo: 11 horas. Coste: 220 €.

---

# Iteración 4

| Caso de Uso | Responsable |
|---|---|
| CU29 - Gestionar lista de espera | Carlos |
| CdU14 – Consultar estado de solicitudes y agenda | Roberto |
| CdU15 – Gestionar estado de solicitudes y agenda | David |
| CdU23 – Modificar paciente | Alejandro |

---

## CU29 – Gestionar lista de espera (RF-20)

**Responsable:** Carlos · **Iteración:** 4 · **Fase:** Construcción · **Versión:**  · **Prioridad:** 3 · **Rama:** `feature/CU29-gestionar-lista-espera` · **Issue:** #127

### 1. Requisitos

- **Requisito:** RF-20: El sistema debe permitir al personal administrativo gestionar listas de espera, prioridades y huecos de agenda.
- **Precondiciones:**
  - El servidor está disponible.
  - El usuario se ha autentifiado como personal administrativo.
- **Flujo principal:**
  1. El cliente pide al servidor las solicitudes pendientes con `GET /solicitudes/pendientes`.
  2. Se muetra un listado con resumenes de solicitudes tanto de pruebas de diagnóstico como de seguimiento.
  3. El personal administrativo selecciona una solicitud.
  4. El personal administrativo selecciona una nueva prioridad.
  5. Se envía al servidor la nueva prioridad con `POST /solicitudes/prioridad`.
  6. El servidor hace el cambio persistente

- **Flujos alternativos:**
  - A1. La prioridad elegida coincide con la actual o no se ha elegido una solicitud o una nueva prioridad: no se envía petición y se informa al usuario.
  - A2. La solicitud no existe o los datos son inválidos: se informa del error.
  - A3. El servidor no está disponible: el cliente informa del error de conexión.

- **Postcondiciones:** si la operación se acepta, la prioridad de la solicitud queda actualizada; la lista se recarga.
- **Reglas de validación:**
  - Son obligatorios el tipo de solicitud, el identificador y la nueva prioridad.
  - Si la prioridad no cambia, no se escribe en el repositorio.

### 2. Análisis

| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| `VentantaGestionarListaEspera` | Interfaz | Mostrar solicitudes, leer la selección y comunicar resultados. |
| `ControladorGestionarListaEspera` | Control | Coordinar la carga, selección, cambio de prioridad desde el cliente y comunicación con servidor |
| `ControladorListaEspera` | Control | Invocar el servicio y traducir errores a resultados para la API. |
| `ServicioListaEspera` | Control | Definir la consulta unificada y el cambio de prioridad. |
| `ServicioSolicitudes` / `ServicioSolicitudSeguimiento` | Control | Consultar y actualizar las solicitudes de cada tipo. |
| `ResumenSolicitud` | Entidad | Representar ambos tipos de solicitud con un formato uniforme. |

**Modelo de Análisis**

<img width="1354" height="342" alt="Diagrama Analisis It4" src="https://github.com/user-attachments/assets/5e073279-c10d-4626-a16d-6b26540b5915" />


### 3. Diseño

- **Arquitectura:** cliente-servidor, MVC en el cliente, JavaFX, API REST con Javalin y JSON/Jackson.
- **Modelo uniforme:** `ResumenSolicitud` incluye tipo, identificador, DNI, tipo de prueba y prioridad. `TipoSolicitud` distingue `DIAGNOSTICA` y `SEGUIMIENTO`.
- **API REST:**
  - `GET /solicitudes/resumenes` → `200` con la lista unificada.
  - `POST /solicitudes/prioridad` → `200` si se actualiza; `400` ante datos inválidos o solicitud inexistente; `500` si no se puede guardar.
- **Comunicación por interfaces:** `ClienteListaEspera`, `VistaGestionarListaEspera` y `ServicioListaEspera`. Las implementaciones se conectan por constructor.
- **Reglas de la lista:** las solicitudes diagnósticas deben estar `PENDIENTE`; un seguimiento aparece si alguna repetición está `PENDIENTE_CITA`. El orden es prioridad → tipo → identificador.
- **Prioridad de seguimiento:** se modifica la solicitud padre, por lo que el cambio afecta al plan completo.
- **Persistencia:** se reutilizan los repositorios existentes; no se modifica el esquema.
- **Clases reutilizadas:** Se `ServicioListaEspera` delega la búsqueda y el actualizado de solicitudes a las clases ya existentes `ServicioSoliitudes` y `ServicioSolicitudSeguimiento.

**Diagrama de clases**
  
  **Cliente**

<img width="1535" height="1462" alt="Diagrama Clases It4 Cliente" src="https://github.com/user-attachments/assets/1274da33-4759-4547-a9c5-a7a9040a5df8" />

  **Servidor**

<img width="1765" height="1882" alt="Diagrama Clases It4 Servidor" src="https://github.com/user-attachments/assets/a0969646-9d20-4c7f-a255-ab5b4ed30e94" />

**Diagrama de Secuencia**

<img width="2146" height="2289" alt="Diagrama Secuencia It4" src="https://github.com/user-attachments/assets/077c9976-b332-4139-90ec-a0bba9a6f260" />

No se incluye el flujo a partir de `ServicioSolicitud` y `ServicioSolicitudSeguimiento` porque son clases reutilizadas.

### 4. Implementación

- **Servidor:**
  - `ServicioListaEsperaImpl` implementa `ServicioListaEspera` y coordina los servicios de solicitudes y seguimientos.
  - `RutasListaEspera` implementa `Rutas`; `ControladorListaEspera` adapta el servicio al contrato HTTP.
  - **Interfaces y funcionalidades extendidas en componentes reutilizados:**
    - `ServicioSolicitudes` amplía su contrato con `listarSolicitudesPendientes()` y `setPrioridad(...)`; `ServicioSolicitudesImpl` implementa ambas operaciones.
    - `ServicioSolicitudSeguimiento` incorpora esas operaciones para seguimientos; `ServicioSolicitudSeguimientoImpl` filtra los planes con repeticiones pendientes y actualiza la prioridad.
    - `SolicitudSeguimientoRepositorio` añade `buscarTodas()` para permitir el filtrado de seguimientos pendientes; lo implementa `SolicitudSeguimientoRepositorioEnMemoria`.
    - Las entidades reutilizadas `SolicitudPrueba` y `SolicitudSeguimiento` añaden `conPrioridad(...)`, que genera la entidad actualizada sin mutar la original.
  - `Servidor` comparte las instancias de los servicios con los casos de uso existentes y registra las nuevas rutas.

- **Cliente:**
  - `ClienteListaEsperaHttp` implementa `ClienteListaEspera`.
  - `VentanaGestionarListaEspera` implementa `VistaGestionarListaEspera`; `ControladorGestionarListaEsperaImpl` implementa `ControladorGestionarListaEspera`.
  - Se reutiliza `ErrorComunicacionException` del paquete `solicitud`; no se añade otra excepción de comunicación.
  - `AplicacionCliente` incorpora la opción de menú y conecta las implementaciones mediante sus interfaces.

### 5. Pruebas

Se diseñaron y ejecutaron **46 casos unitarios JUnit 5** para el CdU29: 26 en servidor y 20 en cliente. Se aplicaron pruebas de **each use**, **pairwise**, clases de equivalencia y conjeturas de errores, incluyendo entradas nulas o en blanco, solicitudes inexistentes y respuestas HTTP vacías, mal formadas o fallidas. La vista JavaFX también se probó en su hilo de aplicación.

| Módulo | Clase de prueba | Casos | Fallos |
|---|---|---:|---:|
| Servidor | `ControladorListaEsperaCdU29Test` | 6 | 0 |
| Servidor | `ServicioSolicitudSeguimientoCdU29Test` | 5 | 0 |
| Servidor | `ServicioListaEsperaImplCdU29Test` | 11 | 0 |
| Servidor | `ServicioSolicitudesCdU29Test` | 4 | 0 |
| Cliente | `ControladorGestionarListaEsperaImplCdU29Test` | 9 | 0 |
| Cliente | `ClienteListaEsperaHttpCdU29Test` | 10 | 0 |
| Cliente | `VentanaGestionarListaEsperaCdU29Test` | 1 | 0 |

**Fallos encontrados:** no se identificaron defectos de producción; no hay fallos PX corregidos ni pendientes. Durante la preparación se corrigieron errores en los propios tests antes de la ejecución final.

**Resultado de `mvn verify`:** `BUILD SUCCESS`. Servidor: 2655 tests, 0 fallos, 0 errores y 17 omitidos. Cliente: 1978 tests, 0 fallos y 0 errores.

### 6. Esfuerzo 

| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 3 | 5 | 7 | 8 | 7 | 30 |

Esfuerzo: 30 horas. Coste: 600 €.

---

## CdU14 – Consultar estado de solicitudes y agenda (RF-10)

**Responsable:** Roberto · **Iteración:** 4 (construcción) · **Versión del módulo:** servidor 0.20.0-SNAPSHOT · cliente 0.20.0-SNAPSHOT · **Prioridad:** 3 · **Rama:** `feature/CdU14-Consultar-estado-solicitudes-agenda` · **Issue:** #___

El médico consulta el estado de sus solicitudes de pruebas y la agenda de realización de un periodo. Es solo de consulta: no cambia ningún dato.

### 1. Requisitos
- **RF-10:** «El sistema debe permitir a los médicos consultar el estado de sus solicitudes y de las agendas de realización disponibles.»
- **Actor:** médico
- **Precondiciones:** el médico está registrado (`RegistroMedicos`).
- **Flujo principal (solicitudes):**
  1. El médico abre «CdU14 · Consultar estado y agenda», escribe su DNI, elige un estado (o «Todos») y pulsa «Consultar solicitudes».
  2. El cliente envía `GET /medicos/{dniMedico}/solicitudes?estado=`.
  3. El servidor comprueba que el DNI es de un médico y devuelve sus solicitudes con su estado, ordenadas por fecha prevista.
  4. El cliente las muestra en una tabla.
- **Flujo principal (agenda):**
  1. El médico escribe las fechas desde y hasta (dd/mm/aaaa) y pulsa «Consultar agenda».
  2. El cliente envía `GET /agenda?desde=&hasta=`.
  3. El servidor devuelve las citas `ASIGNADA` y `CONFIRMADA` de ese periodo, ordenadas por fecha y hora.
  4. El cliente las muestra en una tabla.
- **Flujos alternativos:**
  - DNI vacío, fecha vacía o mal escrita (31/02), o «hasta» anterior a «desde» → el cliente avisa sin llamar al servidor.
  - El DNI no es de un médico → se rechaza con un mensaje.
  - Sin resultados → tabla vacía y un aviso informativo.
  - Falla la base de datos → mensaje genérico, sin detalles internos.
  - No hay conexión o la respuesta no es válida → error de comunicación.
- **Postcondiciones:** no cambia ningún dato.
- **Reglas de validación:** DNI obligatorio y de un médico; las dos fechas son obligatorias y «hasta» debe ser igual o posterior a «desde». La agenda puede empezar en el pasado y no se filtra por médico (D-019).

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaConsultarEstado | Interfaz (boundary) | Recoger el DNI, el estado y las fechas, y mostrar las dos tablas |
| ControladorConsultarEstado (cliente) | Control | Validar lo que puede, enviar las consultas y decidir qué muestra la vista |
| ControladorConsultaEstado (servidor) | Control | Recibir la petición y traducir el resultado o los errores en un mensaje |
| ServicioConsultaEstado | Control | Comprobar el médico, resumir las solicitudes y filtrar la agenda |
| SolicitudSeguimientoRepositorio (CdU13) | Entidad | Buscar las solicitudes de seguimiento del médico |
| RegistroMedicos (CdU13) | Entidad | Saber si un DNI es de un médico |
| CitaRepositorio / Cita | Entidad | Buscar las citas entre dos fechas |

**Modelo de análisis**

<img width="1568" height="687" alt="CdU14-analisis" src="https://github.com/user-attachments/assets/f2aabbb1-ca28-43e8-a9e9-6e339fe176f4" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia en MySQL, o en memoria si no está definida `MYSQL_URL` (D-010).
- **Paquetes:** `cita` (modelo, compartido con los casos de uso de citas), `controlador`, `vista`. Reutiliza el bloque `prueba` del CdU13.
- **API REST:**
  - `GET /medicos/{dniMedico}/solicitudes?estado=` → **200** con `{"correcto", "mensaje", "solicitudes"}`, **400** si se rechaza, **500** si falla la base de datos.
  - `GET /agenda?desde=aaaa-mm-dd&hasta=aaaa-mm-dd` → **200** con `{"correcto", "mensaje", "citas"}`, **400** si se rechaza, **500** si falla la base de datos.
- **Comunicación por interfaces:** `ServicioConsultaEstado`, `SolicitudSeguimientoRepositorio`, `CitaRepositorio`, `RegistroMedicos`, `ClienteConsultaEstado`, `ControladorConsultarEstado`, `VistaConsultarEstado`.
- **Decisiones:**
  - D-019: solo se muestran las solicitudes de seguimiento (CdU13), una por repetición (PENDIENTE_CITA → PENDIENTE, CITADA → CITADA). Las diagnósticas del CdU12 no guardan el médico; queda un `TODO(CdU12)`. No se cambia el esquema.
  - Lista blanca de estados en la agenda (`ASIGNADA`, `CONFIRMADA`), como en el CdU26.
- **Integración:** en `Servidor.main` el repositorio de seguimientos se crea una sola vez y lo comparten el CdU13, el CdU11 y el CdU14. Las rutas no empiezan por `/citas/`, así que no dependen del orden de registro respecto al CdU20.

**Modelo de diseño**

<img width="1164" height="1036" alt="CdU14-diseno" src="https://github.com/user-attachments/assets/08fc02ee-0c7c-42ec-aebf-64fc28648140" />

**Diagrama de secuencia**

<img width="1208" height="980" alt="CdU14-secuencia" src="https://github.com/user-attachments/assets/ba28b050-b5d6-4c19-a9f4-3a4cce1486a7" />

### 4. Implementación
- **Servidor:**
  - `cita/`: `ServicioConsultaEstado`, `ServicioConsultaEstadoImpl`, `SolicitudMedico`, `ResultadoConsultaSolicitudes`, `ResultadoConsultaAgenda`, `DatosConsultaInvalidosException`. Cambios: `CitaRepositorio.buscarEntreFechas` (en memoria y MySQL).
  - `prueba/`: `SolicitudSeguimientoRepositorio.buscarPorMedico` (en memoria).
  - `controlador/`: `ControladorConsultaEstado`, `RutasConsultaEstado`.
- **Cliente:**
  - `cita/`: `ClienteConsultaEstado`, `ClienteConsultaEstadoHttp`, `SolicitudMedico`, `ResultadoConsultaSolicitudes`, `ResultadoConsultaAgenda`.
  - `controlador/`: `ControladorConsultarEstado`, `ControladorConsultarEstadoImpl`.
  - `vista/`: `VistaConsultarEstado`, `VentanaConsultarEstado` (JavaFX), arrancada desde `AplicacionCliente` (botón «CdU14 · Consultar estado y agenda»).
- **Rama y PR:** `feature/CdU14-Consultar-estado-solicitudes-agenda` · PR #___
- **Versión del módulo:** servidor 0.20.0-SNAPSHOT · cliente 0.20.0-SNAPSHOT
- **Datos de prueba:** médicos ficticios `00000001R` y `00000002W`, pacientes `FICTICIO-001`…

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (variante pesada en las fechas de la agenda, ligera en el DNI y en las fechas de la ventana) y conjetura de errores, combinadas con each use y pairwise (algoritmo IPO, modelos PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU14-diseno-pruebas.md` (411 casos, 306 implementados), más los modelos PICT `CdU14-SS`, `CdU14-SA`, `CdU14-CS`, `CdU14-CA` y `CdU14-HS`.
- **Clases de prueba:**
  - Servidor: `ServicioConsultaEstadoImplCdU14Test`, `CitaRepositorioEnMemoriaCdU14Test`, `CitaRepositorioMySqlCdU14Test`, `SolicitudSeguimientoRepositorioEnMemoriaCdU14Test`, `ControladorConsultaEstadoCdU14Test` y `RutasConsultaEstadoTest` (integración).
  - Cliente: `ControladorConsultarEstadoImplCdU14Test`, `ClienteConsultaEstadoHttpCdU14Test`, `VentanaConsultarEstadoCdU14Test`.
- **Fallos encontrados:** PX-1 (la agenda en MySQL enviaba fechas erróneas con `LocalDate.MIN` y `MAX`), corregido.
- **Cobertura:** servicio y controladores 100 % de líneas y ramas; cliente HTTP 94 % / 100 %; ventana 90 % / 86 % (sin los diálogos).
- **Resultado:** `mvn verify` → BUILD SUCCESS · servidor 2.776 tests (17 omitidos, de otros casos de uso) · cliente 2.128 tests · 317 tests del CdU14.
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 3 | 4 | 5 | 4 | 18 |

Esfuerzo: 18 horas. Coste: 360 €.

---

## CdU15

**Gestionar estado de solicitudes y agenda (RF-10)** · [PR #135](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/pull/135) · Diseño: `docs/testing/CdU15-diseno-pruebas.md`

## CdU15 – Gestionar estado de solicitudes y agenda (RF-10)

**Responsable:** David  
**Iteración:** 4 (fase de construcción)  
**Versión:** 0.21.0-SNAPSHOT  
**Prioridad:** 3  
**Requisito:** RF-10  
**Rama:** `feature/CU15-gestionar-estado-de-solicitudes-y-agenda`  
**Issue:** #130 (#132 servidor, #133 cliente)  
**PR:** [#135](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/pull/135) (integrada en `develop`)

### 1. Requisitos

**RF-10:** el sistema debe permitir al médico gestionar sus propias solicitudes y consultar su estado y agenda, permitiendo cancelar aquellas solicitudes que todavía estén pendientes de cita.

**Actor:** médico.

**Precondiciones:** el médico está registrado en `RegistroMedicos` y dispone de su DNI. La solicitud existe y pertenece al médico. Para solicitudes diagnósticas, su estado debe ser `PENDIENTE`. Para solicitudes de seguimiento, la repetición seleccionada debe estar en estado `PENDIENTE_CITA`. La autenticación completa del médico queda fuera del alcance de este caso de uso.

**Flujo principal:**

1. El médico accede a «CdU14 · Consultar estado» desde el menú principal, reutilizando la ventana de consulta del CdU14.
2. El cliente consulta y muestra las solicitudes del médico.
3. El médico selecciona una solicitud pendiente de cita.
4. El cliente habilita la acción «Cancelar solicitud seleccionada» y solicita confirmación antes de realizar la operación.
5. El controlador identifica si la solicitud seleccionada es diagnóstica o corresponde a una repetición de seguimiento.
6. Para una solicitud diagnóstica, el cliente envía `POST /medicos/{dniMedico}/solicitudes/{idSolicitud}/cancelacion`.
7. Para una repetición de seguimiento, el cliente envía `POST /medicos/{dniMedico}/seguimientos/{idSeguimiento}/repeticiones/{idRepeticion}/cancelacion`.
8. El servidor comprueba que el médico está registrado, que la solicitud le pertenece y que su estado permite la cancelación.
9. Si se trata de una solicitud diagnóstica, el servidor cambia su estado de `PENDIENTE` a `CANCELADA`. Si se trata de una repetición de seguimiento, cambia únicamente la repetición seleccionada de `PENDIENTE_CITA` a `CANCELADA`.
10. El servidor conserva el registro y devuelve la confirmación de la operación.
11. El cliente muestra el resultado y actualiza el listado de solicitudes.

**Flujos alternativos:**

- No se proporciona el DNI del médico o algún identificador obligatorio está vacío → se rechaza la operación con un error de validación.
- El DNI no corresponde a un médico registrado → el servidor responde 403.
- La solicitud o el seguimiento no existen, o no se encuentra la repetición indicada → el servidor responde 404.
- La solicitud pertenece a otro médico o no tiene un propietario conocido → el servidor responde 403.
- La solicitud está en estado `CITADA` o `CANCELADA`, o la repetición no está en `PENDIENTE_CITA` → el servidor responde 409.
- La petición contiene datos inválidos → el servidor responde 400.
- Falla la persistencia o se produce un error interno → el servidor responde 500 sin comunicar una cancelación satisfactoria.
- No hay conexión, la respuesta está vacía o mal formada, o el servidor devuelve un resultado incorrecto → el cliente muestra un error y conserva el listado sin presentar la operación como completada.
- El médico no confirma la cancelación → no se envía ninguna petición.

**Postcondiciones:** la solicitud diagnóstica o repetición seleccionada queda en estado `CANCELADA`, conservando su información histórica. Las demás repeticiones y la solicitud de seguimiento completa permanecen sin cambios. Tras una cancelación correcta, el cliente actualiza el listado.

**Reglas de validación:**

- Solo se cancelan solicitudes propias y pendientes de cita.
- El médico debe estar registrado en `RegistroMedicos`.
- Las solicitudes diagnósticas solo permiten la transición `PENDIENTE → CANCELADA`.
- Las repeticiones de seguimiento solo permiten la transición `PENDIENTE_CITA → CANCELADA`.
- Una repetición se cancela de forma independiente, sin modificar las demás.
- Las solicitudes canceladas no se eliminan físicamente.
- Los registros históricos cuyo médico responsable no se conoce permanecen sin propietario (`dni_medico = NULL`).
- La cancelación no modifica citas existentes, prioridades ni agendas.

**Fuera de alcance:** modificación de prioridades de la lista de espera (CdU29), asignación de citas (CdU25), reprogramación o cancelación de citas (CdU26, CdU27 y CdU4), modificación de horarios o disponibilidad de agendas e implementación de autenticación completa.

### 2. Análisis

| Clase de análisis                | Tipo                    | Responsabilidad                                                                  |
| -------------------------------- | ----------------------- | -------------------------------------------------------------------------------- |
| VentanaConsultarEstado           | Interfaz (boundary)     | Mostrar las solicitudes y permitir iniciar la cancelación de una solicitud seleccionada |
| ControladorGestionarSolicitudes  | Control                 | Comprobar el estado, solicitar confirmación y coordinar la operación de cancelación |
| ClienteGestionSolicitudes        | Control                 | Definir las operaciones de comunicación con el servidor                          |
| ClienteGestionSolicitudesHttp    | Control                 | Enviar las peticiones HTTP de cancelación y tratar las respuestas                |
| ControladorGestionSolicitudes    | Control                 | Recibir las peticiones y delegar la operación en el servicio                     |
| ServicioGestionSolicitudes       | Control                 | Validar médico, propiedad, existencia y estado, y ejecutar la cancelación        |
| SolicitudPrueba                  | Entidad                 | Representar una solicitud diagnóstica y su estado                                |
| SolicitudSeguimiento             | Entidad                 | Representar una solicitud de seguimiento y sus repeticiones                      |
| RepeticionSeguimiento            | Entidad                 | Representar una repetición individual y su estado                                |
| SolicitudRepositorio             | Entidad                 | Consultar solicitudes diagnósticas y cancelar las pendientes                     |
| SolicitudSeguimientoRepositorio  | Entidad                 | Consultar y guardar las solicitudes de seguimiento                               |
| RegistroMedicos                  | Servicio de validación  | Comprobar que el DNI corresponde a un médico registrado                          |

**Modelo de análisis**

<img width="1436" height="312" alt="image" src="https://github.com/user-attachments/assets/df3a093e-5706-4a13-8c9b-dd6dfd94dd19" />


### 3. Diseño

- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia MySQL para las solicitudes diagnósticas y repositorio en memoria para las solicitudes de seguimiento, según la implementación existente (D-010).
- **Paquetes:** `solicitud`, `prueba`, `cita`, `controlador` y `vista`, reutilizando los bloques funcionales existentes.
- **API REST:**
  * `POST /medicos/{dniMedico}/solicitudes/{idSolicitud}/cancelacion` → **200** si se cancela la solicitud diagnóstica, **400** si los datos son inválidos, **403** si el médico no está autorizado o la solicitud es ajena, **404** si no existe la solicitud, **409** si su estado no permite cancelarla y **500** si se produce un error interno o de persistencia.
  * `POST /medicos/{dniMedico}/seguimientos/{idSeguimiento}/repeticiones/{idRepeticion}/cancelacion` → **200** si se cancela la repetición, **400** si los datos son inválidos, **403** si el médico no está autorizado o el seguimiento es ajeno, **404** si no existe el seguimiento o la repetición, **409** si el estado no permite cancelarla y **500** si se produce un error interno o de persistencia.
  * Las respuestas se devuelven en JSON mediante `ResultadoGestionSolicitudes`, con el indicador de éxito y el mensaje correspondiente.
- **Comunicación por interfaces:** `ServicioGestionSolicitudes`, `SolicitudRepositorio`, `SolicitudSeguimientoRepositorio`, `ClienteGestionSolicitudes`, `ControladorGestionarSolicitudes` y `VistaGestionarSolicitudes`.
- **Persistencia:**
  * En solicitudes diagnósticas se incorpora `dni_medico` a la tabla `solicitud`, permitiendo valores `NULL` para conservar los registros históricos cuyo propietario no se conoce.
  * El repositorio MySQL realiza una actualización condicional que verifica el identificador, el médico propietario y el estado pendiente antes de cambiar el estado a `CANCELADA`.
  * El repositorio en memoria aplica la misma condición de propiedad y estado para las solicitudes diagnósticas.
  * Para las solicitudes de seguimiento se reutiliza el repositorio en memoria existente. La operación actualiza únicamente la repetición seleccionada y conserva las restantes.
  * Las repeticiones canceladas se mantienen en el historial, pero dejan de contar como pendientes y no determinan la siguiente fecha prevista.
  * Las instalaciones MySQL existentes deben aplicar la migración:

    ```sql
    ALTER TABLE solicitud ADD COLUMN dni_medico VARCHAR(255) NULL;
    ```
- **Validación y seguridad:** se reutiliza `RegistroMedicos` para comprobar que el DNI corresponde a un médico registrado y para verificar la propiedad de la solicitud. Esta comprobación no sustituye a un sistema de autenticación completo.
- **Reutilización:** se emplean `SolicitudSeguimiento`, `RepeticionSeguimiento` y `RegistroMedicos` del CdU13, y se amplían los modelos y servicios de solicitudes diagnósticas del CdU12. La consulta y la interfaz se integran en el CdU14 sin crear una segunda ventana.

**Modelo de diseño**

*Cliente*

<img width="1565" height="861" alt="image" src="https://github.com/user-attachments/assets/f47cbf63-d636-47a3-a3e1-34ccd1f4c5ca" />


*Servidor*

El diagrama es demasiado grande para introducirlo en una imagen


**Diagrama de secuencia**

<img width="1577" height="522" alt="image" src="https://github.com/user-attachments/assets/83faf682-ebec-482b-8807-80a9dc78acab" />


### 4. Implementación

- **Servidor:**
  * `solicitud/`: `ServicioGestionSolicitudes`, `ServicioGestionSolicitudesImpl`, `ResultadoGestionSolicitudes` y las excepciones específicas para datos inválidos, médico no autorizado, solicitud ajena, recurso inexistente y estado no cancelable.
  * `solicitud/`: adaptación de `SolicitudPrueba`, `DatosSolicitudPrueba`, `SolicitudRepositorio`, `SolicitudRepositorioEnMemoria`, `SolicitudRepositorioMySql` y `ServicioSolicitudesImpl` para asociar las nuevas solicitudes diagnósticas con el médico responsable.
  * `prueba/`: incorporación del estado `CANCELADA` en `EstadoRepeticionSeguimiento` y adaptación de `RepeticionSeguimiento` y `ServicioConsultaSeguimientoImpl`.
  * `controlador/`: `ControladorGestionSolicitudes` y `RutasGestionSolicitudes`, con las dos operaciones REST de cancelación.
  * `schema.sql`: incorporación de la columna `dni_medico` a la tabla `solicitud`. Las bases de datos MySQL existentes deben aplicar manualmente la migración documentada.
  * Las solicitudes de seguimiento continúan utilizando `SolicitudSeguimientoRepositorioEnMemoria`; no se incorpora un repositorio MySQL nuevo para este tipo de solicitudes.
- **Cliente:**
  * `solicitud/`: `ClienteGestionSolicitudes`, `ClienteGestionSolicitudesHttp` y `ResultadoGestionSolicitudes`.
  * `controlador/`: `ControladorGestionarSolicitudes` y `ControladorGestionarSolicitudesImpl`, responsables de confirmar la operación, enviar la petición, mostrar el resultado y actualizar el listado.
  * `vista/`: ampliación de `VistaGestionarSolicitudes` y `VentanaConsultarEstado` para incorporar la acción «Cancelar solicitud seleccionada».
  * `cita/`: adaptación de `SolicitudMedico` para representar los datos que se muestran en la consulta.
  * `AplicacionCliente`: integración con la entrada de menú del CdU14, reutilizando la ventana existente.
  * `VistaSolicitarPrueba` y `VentanaSolicitarPrueba`: adaptación del flujo del CdU12 para enviar el DNI del médico responsable de la solicitud diagnóstica.
- **Integración con CdU14:** se mantiene una única ventana de consulta. La cancelación se habilita para solicitudes pendientes, se solicita confirmación y el listado se refresca tras una respuesta satisfactoria. Los errores no provocan que se presente una cancelación como completada.
- **Rama y PR:** `feature/CU15-gestionar-estado-de-solicitudes-y-agenda` · PR #135 · issues #130 (#132 servidor, #133 cliente). La PR se integró en `develop` el 03/12/2026.
- **Versión de los módulos:** servidor `0.21.0-SNAPSHOT` · cliente `0.21.0-SNAPSHOT`.

### 5. Pruebas

- **Técnicas de prueba:** clases de equivalencia, conjetura de errores y each use, complementadas con pruebas de integración HTTP. No se aplican valores límite porque no se han definido límites numéricos para DNIs o identificadores. El diseño no aplica pairwise, al tratarse de combinaciones restringidas por las reglas de propiedad y estado.
- **Diseño de pruebas:** `docs/testing/CdU15-diseno-pruebas.md`. También se adaptan los diseños y pruebas de regresión de `docs/testing/CdU12-diseno-pruebas.md` y `docs/testing/CdU14-diseno-pruebas.md`.
- **Clases de prueba:**
  * Servidor: `ServicioGestionSolicitudesImplCdU15Test`, `SolicitudRepositorioEnMemoriaCdU15Test`, `RutasGestionSolicitudesCdU15Test` y `ServicioConsultaSeguimientoCdU15Test`.
  * Cliente: `ClienteGestionSolicitudesHttpCdU15Test`, `ControladorGestionarSolicitudesImplCdU15Test`, `VentanaConsultarEstadoCdU14Test` y `AplicacionClienteCdU15Test`.
  * Regresión y adaptación del CdU12: `ServicioSolicitudesImplCdU12Test`, `SolicitudRepositorioMySqlCdU12Test`, `ControladorSolicitarPruebaImplCdU12Test`, `ClienteSolicitudesHttpCdU12Test`, `DatosSolicitudPruebaCdU12Test` y `VentanaSolicitarPruebaCdU12Test`.
  * Regresión del CdU14: `ServicioConsultaEstadoImplCdU14Test`, `ClienteConsultaEstadoHttpCdU14Test`, `RutasConsultaEstadoTest` y `VentanaConsultarEstadoCdU14Test`.
- **Fallos encontrados:** no se documentan fallos funcionales PF/PX específicos pendientes de CdU15. Las pruebas de validación contemplan médico desconocido, solicitud ajena, identificadores inválidos, recursos inexistentes, estados no cancelables, errores de persistencia y fallos de comunicación.
- **Limitaciones conocidas:** el DNI del médico se valida mediante `RegistroMedicos`, pero no se implementa autenticación completa. El repositorio de solicitudes de seguimiento disponible es en memoria; no existe persistencia MySQL para ese bloque en la implementación actual.
- **Resultado:** `mvn clean verify` → BUILD SUCCESS. En la ejecución de GitHub Actions posterior a la integración: servidor 2.799 tests (0 fallos, 0 errores, 17 omitidos) y cliente 1.323 tests (0 fallos, 0 errores). Las comprobaciones de cobertura del servidor se superaron.
- **Cobertura:** en GitHub Actions, JaCoCo muestra un 45 % de cobertura global de líneas del cliente, por debajo del 75 % configurado. El control global está configurado con `haltOnFailure=false`, por lo que la advertencia no impide BUILD SUCCESS. En la ejecución local documentada el 03/12/2026, el cliente obtuvo un 87,16 % (2.675 de 3.069 líneas), con 2.159 tests ejecutados sin fallos, errores ni omisiones. Estos porcentajes corresponden al módulo completo, no exclusivamente al CdU15.
- **Pruebas JavaFX en CI:** las pruebas que necesitan iniciar JavaFX no se ejecutan en el runner sin pantalla. En particular, `AplicacionClienteCdU15Test` aparece con cero tests ejecutados en GitHub Actions. En local las pruebas de interfaz sí se ejecutaron. Por tanto, el resultado satisfactorio del pipeline no acredita por sí solo la ejecución de todos los casos de prueba de interfaz.

### 6. Esfuerzo

| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
| ---------- | -------- | ------ | -------------- | ------- | ----- |
| 3          | 5        | 6      | 7              | 6       | 27    |

**Estimación inicial:** 27 horas sin agente, según el issue #130.


El desarrollo se realizó en la rama `feature/CU15-gestionar-estado-de-solicitudes-y-agenda`, creada desde `develop`, y se integró mediante la pull request #135.


---


<!-- 1) En la tabla de «# Iteración 4» añade esta fila (si no existe la tabla, créala como la de la Iteración 3): -->
| CdU28 – Gestionar agenda médico | Lucas |

<!-- 2) Pega todo lo de abajo al final de la página, empezando por la línea --- -->

---

## CdU28 – Gestionar agenda médico (RF-19)

**Responsable:** Lucas · **Iteración:** 4 · **Fase:** Construcción · **Versión del módulo:** servidor 0.22.0-SNAPSHOT · cliente 0.22.0-SNAPSHOT · **Prioridad:** 3 · **Rama:** `feature/CdU28-gestionar-agenda-medico` · **PR:** #[141] · **Issues:** #138 (#139 servidor, #140 cliente)

### Índice
1. Requisitos (descripción, actores, flujos).
2. Análisis.
3. Diseño (modelo de diseño y diagrama de secuencia).
4. Implementación.
5. Pruebas.
6. Esfuerzo.

### 1. Requisitos
- **RF-19:** «El sistema debe permitir al personal administrativo gestionar las agendas de los médicos para cada día.»
- **Descripción:** el personal administrativo define para un médico y un día su franja de trabajo (hora de inicio y de fin) y la sala; puede consultarla con las citas que caen dentro, modificarla o cerrarla (D-021).
- **Actor:** personal administrativo.
- **Precondiciones:** el médico está registrado (`RegistroMedicos`, CdU13). Para modificar o cerrar, el día no ha pasado.
- **Flujo principal (definir):**
  1. El administrativo abre «CdU28 · Gestionar agenda médico», escribe el DNI del médico, el día (dd/mm/aaaa), la hora de inicio, la de fin y la sala, y pulsa «Guardar agenda».
  2. El cliente envía `PUT /medicos/{dni}/agenda/{aaaa-mm-dd}` con `{"horaInicio","horaFin","sala"}`.
  3. El servidor comprueba que es médico, que el día no ha pasado, que la franja está entre las 08:00 y las 20:00 en tramos de 30 min, la sala, que ningún otro médico tiene esa sala solapada ese día y, si ya había agenda, que no deja fuera citas asignadas o confirmadas.
  4. Guarda la agenda y devuelve la agenda con las citas que ya caen en ella.
  5. El cliente muestra la agenda, la tabla de citas y el mensaje de confirmación.
- **Flujos alternativos:**
  - A1. Consultar: «Consultar agenda» (`GET`) muestra la franja, la sala y las citas no canceladas, ordenadas por hora. Se pueden consultar días pasados.
  - A2. Cerrar: «Cerrar agenda del día» pide confirmación y envía `DELETE`. No se puede cerrar si tiene citas asignadas o confirmadas.
  - A3. Falta algún dato o la fecha no es válida → el cliente avisa sin llamar al servidor; si llega así al servidor, responde 400.
  - A4. No es médico → 403. No tiene agenda ese día → 404. Otro médico tiene la sala solapada, o la nueva franja deja fuera citas → 409.
  - A5. Falla el servidor o no responde → mensaje de error sin detalles internos.
- **Postcondiciones:** el médico tiene (o deja de tener) agenda ese día; las citas no cambian.
- **Reglas de validación:** DNI obligatorio (sin espacios, en mayúsculas); fecha `aaaa-mm-dd` y no pasada para definir y cerrar; horas `HH:mm`, inicio < fin, entre 08:00 y 20:00 y en tramos de 30 min; sala obligatoria de 50 caracteres como máximo.

| Elemento | Descripción |
|---|---|
| Actor principal | Personal administrativo |
| Precondiciones | El médico está registrado; el día no ha pasado (para definir o cerrar). |
| Postcondiciones | Agenda guardada, modificada o cerrada; las citas no cambian. |

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaGestionarAgenda | Interfaz (boundary) | Recoger médico, día, franja y sala; mostrar la agenda y sus citas |
| ControladorGestionarAgenda (cliente) | Control | Enviar la consulta, el guardado o el cierre y decidir qué muestra la vista |
| ControladorAgendaMedico (servidor) | Control | Leer fecha y horas y traducir el resultado o los errores en un código HTTP y un mensaje |
| ServicioAgendaMedico | Control | Validar, comprobar solapamientos y citas, y guardar, consultar o cerrar la agenda |
| AgendaMedico | Entidad | Médico, día, franja y sala |
| Cita (CdU25) | Entidad | Las citas que caen dentro de la agenda |
| RegistroMedicos (CdU13) | Entidad | Saber si un DNI es de un médico |

**Modelo de análisis**

<img width="2735" alt="CdU28-analisis" src="https://github.com/user-attachments/assets/461fbccd-a42c-4738-91d3-fb9ced0e391b" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009).
- **Paquetes:** `cita` (modelo, junto a las citas del CdU25), `prueba` (`RegistroMedicos`), `controlador`, `vista`.
- **API REST:** `GET`, `PUT` y `DELETE /medicos/{dniMedico}/agenda/{fecha}` → **200**, **400**, **403**, **404**, **409** o **500**, siempre con `{"correcto","mensaje","agenda","citas"}` (como el CdU15, D-020).
- **Comunicación por interfaces:** `ServicioAgendaMedico`, `AgendaMedicoRepositorio`, `CitaRepositorio`, `RegistroMedicos`, `ClienteAgendaMedico`, `ControladorGestionarAgenda`, `VistaGestionarAgenda`.
- **Reutilización y decisiones (D-021):** horario y duración de la cita del CdU26 (`Cita.HORA_APERTURA`, `HORA_CIERRE`, `DURACION`, `FueraDeHorarioException`), `CitaRepositorio.buscarEntreFechas` del CdU14, `RegistroMedicos` y `UsuarioNoMedicoException` del CdU13, `CitaPaciente` del CdU1 en el cliente. El reloj se inyecta (`Clock`) para probar el límite «hoy».
- **Persistencia:** las agendas, en memoria (`AgendaMedicoRepositorioEnMemoria`); las citas, en MySQL o en memoria (D-010), las mismas que el resto de casos de uso.

**Modelo de diseño**

**Cliente**

<img width="2195" alt="CdU28-diseno-cliente" src="https://github.com/user-attachments/assets/67f45bf1-c366-4771-8168-ee7b4aac1fff" />

**Servidor**

<img width="2463" alt="CdU28-diseno-servidor" src="https://github.com/user-attachments/assets/4807d471-3d31-40b0-a883-bb7f38a98c8a" />

**Diagrama de secuencia (guardar la agenda)**

<img width="3001" alt="CdU28-secuencia" src="https://github.com/user-attachments/assets/82145e1f-e0fe-44d0-9acc-9d06ed2b4696" />

### 4. Implementación
- **Servidor:**
  - `cita/`: `AgendaMedico`, `AgendaDia`, `AgendaMedicoRepositorio`, `AgendaMedicoRepositorioEnMemoria`, `ServicioAgendaMedico`, `ServicioAgendaMedicoImpl`, `DatosAgendaMedico`, `ResultadoAgendaMedico`, `DatosAgendaInvalidosException`, `AgendaNoEncontradaException`, `AgendaEnConflictoException`.
  - `controlador/`: `ControladorAgendaMedico`, `RutasAgendaMedico`.
  - `Servidor`: registra las rutas con el mismo repositorio de citas que el resto de casos de uso.
- **Cliente:**
  - `cita/`: `ClienteAgendaMedico`, `ClienteAgendaMedicoHttp`, `AgendaMedico`, `DatosAgendaMedico`, `ResultadoAgendaMedico`.
  - `controlador/`: `ControladorGestionarAgenda`, `ControladorGestionarAgendaImpl`.
  - `vista/`: `VistaGestionarAgenda`, `VentanaGestionarAgenda` (JavaFX), con el botón «CdU28 · Gestionar agenda médico» en `AplicacionCliente`.
- **Rama y PR:** `feature/CdU28-gestionar-agenda-medico` · PR #[141] · decisión D-021.
- **Versión del módulo:** servidor 0.22.0-SNAPSHOT · cliente 0.22.0-SNAPSHOT
- **Datos de prueba:** médicos `00000001R` y `00000002W`, sala `SALA-1` (ficticios).

| Módulo | Elemento | Descripción |
|---|---|---|
| Servidor | Modelo | `ServicioAgendaMedicoImpl` y `AgendaMedico` (`contiene`, `seSolapaCon`) |
| Servidor | Controlador | Lee fecha y horas y traduce los errores en 400/403/404/409/500 |
| Servidor | Ruta | `GET`, `PUT` y `DELETE /medicos/{dniMedico}/agenda/{fecha}` |
| Servidor | Pruebas | Unitarias, T.4 y de rutas |
| Cliente | Pantalla | Formulario y tabla de citas (JavaFX) |
| Cliente | Controlador | Consulta, guarda y cierra (con confirmación) |
| Cliente | Cliente HTTP | Envía las tres peticiones |
| Cliente | Pruebas | Cliente HTTP, controlador y ventana |

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (variante pesada) y conjetura de errores, combinadas con each use y pairwise (comprobado con PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU28-diseno-pruebas.md`, más los modelos PICT `CdU28-SD` y `CdU28-HA`.
- **Clases de prueba:**
  - Servidor: `ServicioAgendaMedicoImplCdU28Test`, `AgendaMedicoCdU28Test`, `ControladorAgendaMedicoCdU28Test` y la prueba de integración `RutasAgendaMedicoTest`.
  - Cliente: `ClienteAgendaMedicoHttpCdU28Test`, `ControladorGestionarAgendaImplCdU28Test`, `VentanaGestionarAgendaCdU28Test`.
- **Fallos encontrados:** PF-1, en la prueba de integración de rutas (esperaba la hora `09:00` y el servidor envía `09:00:00`); se corrigió la prueba, el código estaba bien. **Pendientes del equipo:** PX-1 (dos guardados a la vez de agendas solapadas), PX-2 (guardar las agendas en MySQL), PX-3 (que el CdU25 y el CdU26 comprueben la agenda de la sala).
- **Cobertura:** servidor 90 % de instrucciones y 81 % de ramas; cliente 87 % de instrucciones y 88 % de ramas (proyecto completo).
- **Resultado:** `mvn verify` → BUILD SUCCESS · servidor 2964 tests · cliente 2234 tests · 0 fallos · 236 casos del CdU28 + 4 de integración.
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 3 | 6 | 8 | 9 | 8 | 34 |

Esfuerzo previsto: 34 horas. Coste: 680 €.

El desarrollo se hace en la rama `feature/CdU28-gestionar-agenda-medico`, creada desde `develop`, y entra por pull request con al menos una revisión aprobada.


## CdU7 – Notificar informe (Req2)

### 1. Requisitos
- **Req2:** el sistema debe avisar al paciente cuando su informe está disponible.
- **Actor:** personal sanitario.
- **Precondiciones:** el informe existe en el historial clínico y su paciente está dado de alta (CdU22). Para SMS, el paciente tiene teléfono.
- **Flujo principal:**
  1. El usuario escribe el número del informe y elige el canal (SMS o aplicación).
  2. El cliente pide el aviso (`POST /informes/{id}/notificaciones`).
  3. El servidor obtiene el informe, prepara el aviso «Informe disponible» con la especialidad, la fecha y el número, y lo envía con el servicio de notificaciones del CdU5 (tipo INFORME).
  4. El cliente muestra la confirmación y vacía el número de informe.
- **Flujos alternativos:** número vacío, no numérico o ≤ 0, o sin canal → aviso sin llamar al servidor; el informe no existe o el historial no responde → rechazo; el paciente no existe o no tiene teléfono para SMS → rechazo; pasarela caída → rechazo y no se guarda; fallo de la base de datos → mensaje genérico; sin conexión o respuesta no válida → error de conexión.
- **Postcondiciones:** el aviso queda entregado y guardado en el historial de notificaciones del paciente (visible en el CdU5).
- **Reglas:** el aviso cumple las del CdU5 (mensaje de 500 caracteres como máximo); la especialidad se corta a 60 caracteres.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaNotificarInforme | Interfaz (boundary) | Recoger el número de informe y el canal, mostrar el resultado |
| ControladorNotificarInforme | Control | Validar el número y el canal, pedir el aviso y decidir qué muestra la vista |
| ControladorNotificacionInforme | Control | Recibir la petición y traducir los errores en un resultado |
| ServicioNotificacionInforme | Control | Obtener el informe, preparar el aviso y enviarlo |
| ServicioInforme / Historial clínico | Control / sistema externo | Dar el informe con su paciente, especialidad y fecha |
| ServicioNotificaciones (CdU5) + Pasarela | Control / sistema externo | Entregar y guardar el aviso |
| Informe, Paciente, Notificacion | Entidad | Datos del informe, destinatario y aviso enviado |

**Modelo de análisis**
<img width="2092" height="506" alt="CdU7-analisis" src="https://github.com/user-attachments/assets/4ac30814-e8ad-4f02-95ad-9665fd906e12" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009).
- **Paquetes:** `notificacion` (modelo), `controlador`, `vista`.
- **API REST:** `POST /informes/{idInforme}/notificaciones` → 201 si se avisa / 400 si se rechaza.
- **Reutilización:** no repite reglas: usa `ServicioNotificaciones` (CdU5) con `TipoNotificacion.INFORME` y `ServicioInforme.obtenerInforme`. `Servidor` comparte la misma instancia de cada servicio.
- **Comunicación por interfaces:** `ServicioNotificacionInforme`, `ClienteNotificacionInforme`, `ControladorNotificarInforme`, `VistaNotificarInforme`.
- **Fuentes de los diagramas:** `docs/diseno/CdU7/` (PlantUML).

**Modelo de diseño**

<img width="2743" height="878" alt="CdU7-diseno" src="https://github.com/user-attachments/assets/680664f9-48d0-49c0-8457-441c511f7222" />

**Diagrama de secuencia**

<img width="2216" height="912" alt="CdU7-secuencia" src="https://github.com/user-attachments/assets/e111fbbd-8107-4ede-aaf6-e3552177c881" />

### 4. Implementación
- **Servidor:** `notificacion/` (`ServicioNotificacionInforme`, `ServicioNotificacionInformeImpl`, `PeticionNotificacionInforme`) y `controlador/` (`ControladorNotificacionInforme`, `RutasNotificacionInforme`).
- **Cliente:** `notificacion/ClienteNotificacionInformeHttp`, `controlador/ControladorNotificarInformeImpl`, `vista/VentanaNotificarInforme` (botón «CdU7 · Notificar informe»).
- **Rama y PR:** `feature/CdU7-notificar-informe` · PR #___ (issues #142, #143, #144)
- **Versión del módulo:** servidor `0.23.0-SNAPSHOT` · cliente `0.23.0-SNAPSHOT` (padre `0.1.0`)

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (pesada), conjetura de errores, each use, pairwise (PICT), cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU7-diseno-pruebas.md` y modelo PICT `CdU7-SI`.
- **Fallos:** corregidos PF-1 a PF-4; ninguno pendiente.
- **Resultado:** `mvn verify` → BUILD SUCCESS · 154 tests nuevos (94 servidor, 60 cliente) · 0 fallos. Informe completo en «Informes de prueba».

---

## CdU23 – Modificar paciente (RF-16)

**Responsable:** Alejandro · **Iteración:** 4 (construcción) · **Versión del módulo:** servidor 0.24.0-SNAPSHOT · cliente 0.24.0-SNAPSHOT · **Prioridad:** 3 · **Rama:** `feature/CdU23-modificar-paciente` · **Issue:** #149 (#150 servidor, #151 cliente)

El personal administrativo corrige o actualiza los datos de un paciente ya dado de alta: nombre, apellidos, fecha de nacimiento y teléfono. El DNI identifica al paciente y no se puede modificar.

### 1. Requisitos
- **RF-16:** el sistema debe permitir al personal administrativo modificar pacientes (dentro de RF-15: alta, modificación y baja).
- **Actor:** personal administrativo.
- **Precondiciones:** el paciente está dado de alta (CdU22).
- **Flujo principal:**
  1. El administrativo abre «CdU23 · Modificar paciente», escribe el DNI y pulsa **Buscar**.
  2. El cliente pide el paciente (`GET /pacientes/{dni}`) y la ventana muestra sus datos actuales.
  3. El administrativo cambia los datos y pulsa **Guardar cambios**.
  4. El cliente envía los datos nuevos (`PUT /pacientes/{dni}`).
  5. El servidor los valida con las reglas del alta, comprueba que el paciente existe y lo actualiza.
  6. El cliente muestra la confirmación.
- **Flujos alternativos:**
  - El paciente no existe → «No existe ningún paciente con el DNI ...» (404).
  - Falta el nombre, los apellidos o la fecha; la fecha es posterior a hoy; o el teléfono no tiene 9 dígitos → se rechaza con un mensaje (400).
  - Se intenta guardar sin haber buscado, o con otro DNI escrito → la ventana avisa sin llamar al servidor.
  - La fecha no tiene el formato dd/mm/aaaa → la ventana avisa sin llamar al servidor.
  - Falla la base de datos → mensaje genérico, sin detalles.
  - No hay conexión → error de comunicación.
- **Postcondiciones:** el paciente queda guardado con los datos nuevos y el mismo DNI.
- **Reglas (las del CdU22):** nombre, apellidos y fecha de nacimiento obligatorios; fecha no posterior a hoy; teléfono opcional de 9 dígitos; se ignoran los espacios de los extremos.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaModificarPaciente | Interfaz (boundary) | Pedir el DNI, mostrar los datos actuales y recoger los nuevos |
| ControladorModificarPaciente (cliente) | Control | Buscar el paciente, recordar cuál se ha buscado y enviar los cambios |
| ControladorModificacionPacientes (servidor) | Control | Traducir el resultado o los errores en un mensaje |
| ServicioModificacionPacientes | Control | Validar los datos, comprobar que el paciente existe y actualizarlo |
| Paciente (CdU22) | Entidad | Datos del paciente |
| PacienteRepositorio | Entidad | Buscar y actualizar pacientes |

**Modelo de análisis**

<img width="2000" height="118" alt="CdU23-analisis" src="https://github.com/user-attachments/assets/1259e237-2230-4b7b-b18b-6eca0a2fbd56" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Pacientes en MySQL o en memoria (D-010).
- **Paquetes:** `paciente` (modelo, compartido con el CdU22), `controlador`, `vista`.
- **API REST:**
  - `GET /pacientes/{dni}` → **200** con el paciente, **404** si no existe.
  - `PUT /pacientes/{dni}` con `{"nombre", "apellidos", "fechaNacimiento", "telefono"}` → **200** si se modifica, **400** si los datos no son válidos, **404** si no existe.
  - Las dos responden con un `ResultadoPaciente` (`correcto`, `noEncontrado`, `mensaje`, `paciente`).
- **Reutilización:** las reglas y los mensajes son los del alta (CdU22). `PacienteRepositorio` gana el método `actualizar`. El servicio del CdU23 es aparte (`ServicioModificacionPacientes`), así no se toca el del CdU22.

**Modelo de diseño**

<img width="2298" height="866" alt="CdU23-diseno" src="https://github.com/user-attachments/assets/df66a915-9555-454d-a388-4b370aca4ae8" />

**Diagrama de secuencia**

<img width="2002" height="1226" alt="CdU23-secuencia" src="https://github.com/user-attachments/assets/760e7bee-a0fc-4bcb-8d47-27946b676b35" />

### 4. Implementación
- **Servidor:**
  - `paciente/`: `ServicioModificacionPacientes`, `ServicioModificacionPacientesImpl`, `DatosModificacionPaciente`, `ResultadoPaciente`, `PacienteNoEncontradoException`; `actualizar` en `PacienteRepositorio`, `PacienteRepositorioEnMemoria` y `PacienteRepositorioMySql`.
  - `controlador/`: `ControladorModificacionPacientes`, `RutasModificacionPacientes`.
- **Cliente:**
  - `paciente/`: `ClienteModificacionPacientes`, `ClienteModificacionPacientesHttp`, `DatosPaciente`, `DatosModificacionPaciente`, `ResultadoPaciente`.
  - `controlador/`: `ControladorModificarPaciente`, `ControladorModificarPacienteImpl`.
  - `vista/`: `VistaModificarPaciente`, `VentanaModificarPaciente`, arrancada desde `AplicacionCliente`.
- **Rama y PR:** `feature/CdU23-modificar-paciente` · PR #152 · issues #149 (#150, #151)
- **Versión del módulo:** servidor 0.24.0-SNAPSHOT · cliente 0.24.0-SNAPSHOT
- **Datos de prueba:** DNI `12345678Z`, Ana Pérez Ruiz → Lucía García López (ficticios).

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (fecha hoy/mañana; teléfono de 8, 9 y 10 dígitos), conjetura de errores, each use y pairwise (comprobado con PICT), cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU23-diseno-pruebas.md`, más los modelos PICT `CdU23-SM` y `CdU23-VM`.
- **Clases de prueba:**
  - Servidor: `ServicioModificacionPacientesImplCdU23Test`, `PacienteRepositorioCdU23Test`, `ControladorModificacionPacientesCdU23Test`, `RutasModificacionPacientesTest` (integración).
  - Cliente: `ClienteModificacionPacientesHttpCdU23Test`, `ControladorModificarPacienteImplCdU23Test`, `VentanaModificarPacienteCdU23Test`.
- **Fallos encontrados:** ninguno.
- **Resultado:** `mvn verify` → BUILD SUCCESS · 229 casos del CdU23 · cobertura de líneas: servidor 91 %, cliente 88 % (clases del CdU23: servicio, controladores y rutas al 100 %; ventana 88 %)
- **Informe completo:** página «Informes de prueba».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 2 | 2 | 3 | 2 | 11 |

Esfuerzo: 11 horas. Coste: 220 €.

---

# Iteración 5

| Caso de Uso | Responsable |
|---|---|
| CdU30 – Gestionar prioridades | Roberto |
| CdU34 – Configurar roles y permisos | Alejandro |
| CdU9 – Responder encuesta de satisfacción | Ana |
| CdU8 – Comunicar incidencia | Lucas |
| CdU6 – Notificar cita | David |
| CdU24 - Dar de baja paciente | Carlos |

---

## CdU30 – Gestionar prioridades (RF-21)

**Responsable:** Roberto · **Iteración:** 5 (construcción) · **Versión del módulo:** servidor 0.25.0-SNAPSHOT · cliente 0.25.0-SNAPSHOT (padre `0.2.0`) · **Prioridad:** 3 · **Rama:** `feature/CdU30-Gestionar-prioridades` · **Issue:** #___

El personal administrativo consulta las solicitudes diagnósticas pendientes de cita, ordenadas por prioridad y antigüedad, y cambia la prioridad de una solicitud indicando un motivo. Cada cambio queda registrado.

### 1. Requisitos
- **RF-21:** «El sistema debe permitir al personal administrativo gestionar prioridades.»
- **Actor:** personal administrativo
- **Precondiciones:** hay solicitudes diagnósticas (CdU12) pendientes de cita.
- **Flujo principal (consultar):**
  1. El administrativo abre «CdU30 · Gestionar prioridades», elige una prioridad (o «Todas») y pulsa «Consultar».
  2. El cliente envía `GET /solicitudes/prioridades?prioridad=`.
  3. El servidor devuelve las solicitudes PENDIENTES ordenadas por prioridad (URGENTE, PREFERENTE, ORDINARIO) y, con la misma prioridad, de la más antigua a la más reciente.
  4. El cliente las muestra en una tabla, con la fecha de solicitud.
- **Flujo principal (cambiar):**
  1. El administrativo selecciona una solicitud, elige la nueva prioridad, escribe el motivo y pulsa «Cambiar prioridad».
  2. El cliente envía `PUT /solicitudes/{idSolicitud}/prioridad` con `{"prioridad", "motivo"}`.
  3. El servidor comprueba los datos, que la solicitud existe y sigue PENDIENTE y que la prioridad es distinta; cambia la prioridad y registra el cambio con el motivo y la fecha.
  4. El cliente muestra la confirmación y refresca la tabla con el último filtro.
- **Flujos alternativos:**
  - Sin solicitud seleccionada, sin nueva prioridad, sin motivo o con un motivo de más de 200 caracteres → el cliente avisa sin llamar al servidor.
  - La solicitud no existe → 404.
  - La solicitud ya está citada o cancelada, o ya tiene esa prioridad → se rechaza con un mensaje (400).
  - Otra operación cita la solicitud mientras se cambia → se rechaza y no se registra nada (PX-1).
  - Falla la base de datos → mensaje genérico, sin detalles internos; la solicitud conserva su prioridad.
  - No hay conexión o la respuesta no es válida → error de comunicación.
- **Postcondiciones:** la solicitud tiene la nueva prioridad y hay un registro del cambio (solicitud, prioridad anterior y nueva, motivo, fecha). Si algo falla, no cambia nada.
- **Reglas de validación:** id, prioridad y motivo obligatorios; motivo de 200 caracteres como máximo, contado sin los espacios de los extremos; solo solicitudes PENDIENTES; la nueva prioridad tiene que ser distinta. Las solicitudes de seguimiento siguen en el CdU29 (D-021).

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaGestionarPrioridades | Interfaz (boundary) | Recoger el filtro, la solicitud, la nueva prioridad y el motivo; mostrar la tabla |
| ControladorGestionarPrioridades (cliente) | Control | Validar lo que puede, enviar la consulta y el cambio y decidir qué muestra la vista |
| ControladorGestionPrioridades (servidor) | Control | Recibir la petición y traducir el resultado o los errores en un mensaje |
| ServicioGestionPrioridades | Control | Ordenar las pendientes, validar el cambio y registrarlo |
| SolicitudPrueba / SolicitudRepositorio (CdU12) | Entidad | Solicitudes diagnósticas, su prioridad, estado y fecha |
| CambioPrioridad / CambioPrioridadRepositorio | Entidad | Registro de cada cambio con su motivo |

**Modelo de análisis**

<img width="1568" height="701" alt="image" src="https://github.com/user-attachments/assets/1691fb7a-7237-4043-9d24-83a936d2c833" />
### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia en MySQL, o en memoria si no está definida `MYSQL_URL` (D-010).
- **Paquetes:** `solicitud` (modelo, junto al CdU12 y el CdU29), `controlador`, `vista`.
- **API REST:**
  - `GET /solicitudes/prioridades?prioridad=` → **200** con `{"correcto", "mensaje", "solicitudes"}`, **400** si la prioridad no existe, **500** si falla la base de datos.
  - `PUT /solicitudes/{idSolicitud}/prioridad` con `{"prioridad", "motivo"}` → **200** si se cambia, **400** si se rechaza, **404** si no existe, **500** si falla la base de datos.
- **Comunicación por interfaces:** `ServicioGestionPrioridades`, `SolicitudRepositorio`, `CambioPrioridadRepositorio`, `ClienteGestionPrioridades`, `ControladorGestionarPrioridades`, `VistaGestionarPrioridades`.
- **Decisiones (D-021):**
  - Solo solicitudes diagnósticas PENDIENTES; el CdU29 sigue gestionando las dos sin motivo.
  - Se añade `fechaSolicitud` a `SolicitudPrueba` (columna `fecha_solicitud` NULL) para ordenar por antigüedad; las históricas sin fecha van al final.
  - Registro de cambios en la tabla nueva `cambio_prioridad`. Todo o nada, como en el CdU27.
  - `/solicitudes/pendientes` ya la usa el CdU25, por eso la consulta va en `/solicitudes/prioridades`.
- **Integración:** `Servidor.main` usa el mismo repositorio de solicitudes que el CdU12, el CdU25 y el CdU29. El cambio de prioridad es atómico (`cambiarPrioridadPendiente`), como la cancelación del CdU15.

**Modelo de diseño**

<img width="1204" height="987" alt="image" src="https://github.com/user-attachments/assets/5162d85e-fabf-43b1-8283-3b21ec19882e" />

**Diagrama de secuencia**

<img width="1232" height="978" alt="image" src="https://github.com/user-attachments/assets/a930bb4f-c935-4769-837d-2e92c41b3ae3" />

### 4. Implementación
- **Servidor:**
  - `solicitud/`: `ServicioGestionPrioridades`, `ServicioGestionPrioridadesImpl`, `CambioPrioridad`, `CambioPrioridadRepositorio`, `CambioPrioridadRepositorioEnMemoria`, `CambioPrioridadRepositorioMySql`, `DatosCambioPrioridad`, `ResultadoCambioPrioridad`, `ResultadoConsultaPrioridades`.
  - Cambios en el CdU12: `SolicitudPrueba` (`fechaSolicitud` y corrección de `conPrioridad`, que perdía el médico), `ServicioSolicitudesImpl` (fecha al solicitar, con `Clock`), `SolicitudRepositorio.cambiarPrioridadPendiente` (en memoria y MySQL).
  - `controlador/`: `ControladorGestionPrioridades`, `RutasGestionPrioridades`.
  - `schema.sql`: columna `fecha_solicitud` y tabla `cambio_prioridad`. Las instalaciones MySQL existentes deben aplicar el `ALTER TABLE` documentado.
- **Cliente:**
  - `solicitud/`: `ClienteGestionPrioridades`, `ClienteGestionPrioridadesHttp`, `SolicitudPrueba`, `DatosCambioPrioridad`, `ResultadoCambioPrioridad`, `ResultadoConsultaPrioridades`.
  - `controlador/`: `ControladorGestionarPrioridades`, `ControladorGestionarPrioridadesImpl`.
  - `vista/`: `VistaGestionarPrioridades`, `VentanaGestionarPrioridades` (JavaFX), arrancada desde `AplicacionCliente` (botón «CdU30 · Gestionar prioridades»).
- **Rama y PR:** `feature/CdU30-Gestionar-prioridades` · PR #___
- **Versión del módulo:** servidor 0.25.0-SNAPSHOT · cliente 0.25.0-SNAPSHOT
- **Datos de prueba:** solicitudes `SOL-001`…, paciente `FICTICIO-001`, médico `00000001R` (ficticios).

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (variante pesada en la longitud del motivo, 199/200/201; ligera en el orden por antigüedad) y conjetura de errores, combinadas con each use y pairwise (algoritmo IPO, modelos PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU30-diseno-pruebas.md`, más los modelos PICT `CdU30-SP`, `CdU30-CP` y `CdU30-VD`.
- **Clases de prueba:**
  - Servidor: `ServicioGestionPrioridadesImplCdU30Test`, `CambioPrioridadRepositorioEnMemoriaCdU30Test`, `CambioPrioridadRepositorioMySqlCdU30Test`, `SolicitudRepositorioEnMemoriaCdU30Test`, `SolicitudRepositorioMySqlCdU30Test`, `SolicitudPruebaCdU30Test`, `ServicioSolicitudesImplCdU30Test`, `ControladorGestionPrioridadesCdU30Test` y `RutasGestionPrioridadesTest` (integración).
  - Cliente: `ControladorGestionarPrioridadesImplCdU30Test`, `ClienteGestionPrioridadesHttpCdU30Test`, `VentanaGestionarPrioridadesCdU30Test`.
- **Fallos encontrados:** PX-1 (si otra operación citaba la solicitud mientras se cambiaba la prioridad, volvía a quedar PENDIENTE), corregido con un cambio atómico.
- **Cobertura:** servicio y controladores 100 % de líneas y ramas; cliente HTTP 95 % / 100 %; ventana 85 % / 93 % (sin los diálogos).
- **Resultado:** `mvn verify` → BUILD SUCCESS · servidor 3.279 tests (17 omitidos, de otros casos de uso) · cliente 2.449 tests · 330 tests del CdU30.
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 3 | 4 | 6 | 5 | 20 |

Esfuerzo: 20 horas. Coste: 400 €.

---

## CdU34 – Configurar roles y permisos (RF-25)

**Responsable:** Alejandro · **Iteración:** 5 (construcción) · **Versión del módulo:** servidor 0.26.0-SNAPSHOT · cliente 0.26.0-SNAPSHOT (padre `0.2.0`) · **Prioridad:** 4 · **Rama:** `feature/CdU34-configurar-roles` · **Issue:** #164 (#165 servidor, #166 cliente)

El administrador decide qué puede hacer cada tipo de usuario. Elige un rol, marca sus permisos y los guarda. También puede devolver un rol a los permisos con los que arranca el sistema.

### 1. Requisitos
- **RF-25:** «El sistema debe permitir a los administradores gestionar roles y permisos.»
- **Actor:** administrador.
- **Precondiciones:** ninguna. Cuando esté el CdU38, hará falta haber iniciado sesión como administrador.
- **Flujo principal:**
  1. El administrador abre «CdU34 · Configurar roles y permisos». El cliente pide los roles (`GET /roles`).
  2. La ventana muestra la lista de roles y una casilla por cada uno de los 17 permisos.
  3. El administrador elige un rol y la ventana marca sus permisos actuales.
  4. Marca o desmarca permisos y pulsa **Guardar permisos**.
  5. El cliente envía los permisos marcados (`PUT /roles/{rol}/permisos`).
  6. El servidor los valida, los guarda y la ventana muestra la confirmación.
- **Flujos alternativos:**
  - **Restablecer por defecto** → `DELETE /roles/{rol}/permisos`: el rol vuelve a sus permisos iniciales.
  - El rol no existe → 404.
  - Falta la lista de permisos o algún permiso no existe → 400 con un mensaje.
  - El administrador se quitaría el permiso «Gestionar roles y permisos» → 409. Si lo perdiera, nadie podría devolvérselo.
  - Se pulsa Guardar sin haber elegido rol → la ventana avisa sin llamar al servidor.
  - Error interno → mensaje genérico, sin detalles.
  - No hay conexión → error de comunicación.
- **Postcondiciones:** el rol queda con los permisos indicados. Los demás roles no cambian.
- **Reglas (D-024):**
  - Los roles son fijos: los 4 actores del diagrama de casos de uso.
  - Cada permiso agrupa un bloque de casos de uso.
  - Un rol puede quedarse sin permisos, salvo el administrador, que siempre conserva el de gestionar roles y permisos.
  - Los permisos repetidos cuentan una vez.
  - No se distinguen mayúsculas.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaConfigurarRoles | Interfaz (boundary) | Mostrar los roles y una casilla por permiso, y recoger los marcados |
| ControladorConfigurarRoles (cliente) | Control | Cargar los roles, marcar los del rol elegido y enviar los cambios |
| ControladorRoles (servidor) | Control | Traducir el resultado o los errores en un código HTTP y un mensaje |
| ServicioRoles | Control | Validar, aplicar la regla del administrador y guardar |
| Rol, Permiso | Entidad | Los 4 roles y los 17 permisos |
| RolRepositorio | Entidad | Guardar los permisos de cada rol |

**Modelo de análisis**

<img width="1817" height="118" alt="CdU34-analisis" src="https://github.com/user-attachments/assets/2741bfbe-a002-44f6-bd69-ed38fb3edd28" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Permisos en memoria, como las agendas del CdU28 (D-021, D-024).
- **Paquetes:** `rol` (modelo, en el servidor y en el cliente), `controlador`, `vista`.
- **API REST:**
  - `GET /roles` → **200** con todos los roles y el catálogo de permisos.
  - `PUT /roles/{rol}/permisos` con `{"permisos": ["CONSULTAR_CITAS", ...]}` → **200**, **400** (datos o formato), **404** (rol) o **409** (el administrador perdería la gestión de roles).
  - `DELETE /roles/{rol}/permisos` → **200** con los permisos por defecto, o **404**.
  - Todas responden con `{"correcto", "mensaje", "roles", "permisos"}`, y **500** si hay un error interno.
- **Para el CdU38:** `ServicioRoles.tienePermiso(rol, permiso)` dirá si un usuario puede entrar en cada caso de uso.

**Modelo de diseño**

<img width="2176" height="974" alt="CdU34-diseno" src="https://github.com/user-attachments/assets/ece65143-1111-4713-9b7b-9592e0cf9aca" />

**Diagrama de secuencia**

<img width="1958" height="1299" alt="CdU34-secuencia" src="https://github.com/user-attachments/assets/2773256e-5497-4753-a95f-07471b6f3b1e" />

### 4. Implementación
- **Servidor:**
  - `rol/`: `Rol`, `Permiso`, `PermisosPorDefecto`, `RolPermisos`, `PermisoDisponible`, `DatosPermisosRol`, `ResultadoRoles`, `RolRepositorio`, `RolRepositorioEnMemoria`, `ServicioRoles`, `ServicioRolesImpl` y las 3 excepciones.
  - `controlador/`: `ControladorRoles`, `RutasRoles`.
- **Cliente:**
  - `rol/`: `ClienteRoles`, `ClienteRolesHttp`, `RolPermisos`, `PermisoDisponible`, `ResultadoRoles`, `ErrorComunicacionException`.
  - `controlador/`: `ControladorConfigurarRoles`, `ControladorConfigurarRolesImpl`.
  - `vista/`: `VistaConfigurarRoles`, `VentanaConfigurarRoles`, que se abre desde `AplicacionCliente`.
- **Rama y PR:** `feature/CdU34-configurar-roles` · PR #168 · issues #164 (#165, #166)
- **Versión del módulo:** servidor 0.26.0-SNAPSHOT · cliente 0.26.0-SNAPSHOT

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite, each use, pairwise (comprobado con PICT), producto cartesiano, cobertura de decisiones, MC/DC y conjetura de errores.
- **Diseño de pruebas:** `docs/testing/CdU34-diseno-pruebas.md`, más los modelos PICT `CdU34-SR` y `CdU34-CG`.
- **Clases de prueba:**
  - Servidor: `ServicioRolesImplCdU34Test`, `RolRepositorioCdU34Test`, `ControladorRolesCdU34Test`, `RutasRolesTest` (integración).
  - Cliente: `ClienteRolesHttpCdU34Test`, `ControladorConfigurarRolesImplCdU34Test`, `VentanaConfigurarRolesCdU34Test`.
- **Fallos encontrados:** 1 (VB-1), corregido.
- **Resultado:** `mvn verify` → BUILD SUCCESS · 164 casos del CdU34 · cobertura de líneas: servidor 91 %, cliente 88 % (servicio y controladores del CdU34 al 100 %)
- **Informe completo:** página «Informes de prueba».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 3 | 5 | 7 | 8 | 7 | 30 |

Esfuerzo previsto: 30 horas. Coste: 600 €.


## CdU9 – Responder encuesta de satisfacción (RF-05)

### 1. Requisitos
- **RF-05:** el sistema debe permitir a los pacientes comunicar incidencias y responder encuestas de satisfacción.
- **Actor:** paciente.
- **Precondiciones:** la cita es del paciente y su prueba está realizada (CdU20). No ha respondido antes la encuesta de esa cita.
- **Flujo principal:**
  1. El paciente escribe el código de la cita y su DNI.
  2. Valora de 1 (muy mal) a 5 (muy bien) la atención recibida, la puntualidad, las instalaciones y la información recibida, y si quiere deja un comentario (hasta 500 caracteres).
  3. El cliente envía la encuesta (`POST /citas/{idCita}/encuesta`).
  4. El servidor comprueba los datos, que la cita es suya y está realizada, y que no la ha respondido ya; la guarda (ENC-nnn).
  5. El cliente muestra el agradecimiento y vacía el formulario (menos el DNI).
- **Flujos alternativos:** falta la cita, el DNI o alguna respuesta, o el comentario es demasiado largo → aviso sin llamar al servidor; la cita no existe o es de otro paciente → rechazo; la prueba no está realizada → rechazo; ya respondida → rechazo; fallo de la base de datos → mensaje genérico; sin conexión o respuesta no válida → error de conexión.
- **Postcondiciones:** la encuesta queda guardada, una por cita, para las estadísticas (CdU21).

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaResponderEncuesta | Interfaz (boundary) | Recoger la cita, el DNI, las valoraciones y el comentario; mostrar el resultado |
| ControladorResponderEncuesta | Control | Comprobar que la encuesta está completa, enviarla y decidir qué muestra la vista |
| ControladorEncuestas | Control | Recibir la petición y traducir los errores en un resultado |
| ServicioEncuestas | Control | Validar la encuesta, comprobar la cita y guardarla una sola vez |
| Cita (CdU20) | Entidad | Cita del paciente y su estado (REALIZADA) |
| Encuesta | Entidad | Respuestas del paciente y su media |

**Modelo de análisis**
<img width="1666" height="194" alt="CdU9-analisis" src="https://github.com/user-attachments/assets/b720f800-b9ce-49c0-83c8-732c347d73ab" />


### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). MySQL o memoria (D-010).
- **Paquetes:** `encuesta` (modelo, en servidor y cliente), `controlador`, `vista`.
- **API REST:** `POST /citas/{idCita}/encuesta` → 201 si se guarda / 400 si se rechaza.
- **Persistencia:** tabla `encuesta` (`UNIQUE id_cita`, valoraciones entre 1 y 5, comentario `VARCHAR(500)`).
- **Reutilización:** `CitaRepositorio` y `EstadoCita.REALIZADA` (CdU20); una cita de otro paciente se trata como inexistente, como en el CdU4.
- **Fuentes de los diagramas:** `docs/diseno/CdU9/` (PlantUML).

**Modelo de diseño**
<img width="2972" height="868" alt="CdU9-diseno" src="https://github.com/user-attachments/assets/96f2f998-2c34-46c8-a49c-ed1908acac29" />


**Diagrama de secuencia**
<img width="1939" height="969" alt="CdU9-secuencia" src="https://github.com/user-attachments/assets/1e775141-56f6-4319-8ce4-5e0352616f58" />


### 4. Implementación
- **Servidor:** paquete `encuesta/` (`ServicioEncuestasImpl`, `Encuesta`, repositorios en memoria y MySQL) y `controlador/` (`ControladorEncuestas`, `RutasEncuestas`).
- **Cliente:** `encuesta/ClienteEncuestasHttp`, `controlador/ControladorResponderEncuestaImpl`, `vista/VentanaResponderEncuesta` (botón «CdU9 · Responder encuesta de satisfacción»).
- **Rama y PR:** `feature/CdU9-responder-encuesta` · PR #176 (issues #173, #174, #175)
- **Versión del módulo:** servidor `0.26.0-SNAPSHOT` · cliente `0.26.0-SNAPSHOT` (padre `0.2.0`)

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (pesada), conjetura de errores, each use, pairwise (PICT), cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU9-diseno-pruebas.md` y modelo PICT `CdU9-SE`.
- **Fallos:** corregidos PF-1 a PF-5; ninguno pendiente.
- **Resultado:** `mvn verify` → BUILD SUCCESS · 182 tests nuevos (125 servidor, 57 cliente) · 0 fallos. Informe completo en «Informes de prueba».
---


---

## CdU8 – Comunicar incidencia (RF-05)

**Responsable:** Lucas · **Iteración:** 5 · **Fase:** Construcción · **Versión del módulo:** servidor 0.27.0-SNAPSHOT · cliente 0.27.0-SNAPSHOT · **Prioridad:** 4 · **Rama:** `feature/CdU8-comunicar-incidencia` · **PR:** #172 · **Issues:** #169 (#170 servidor, #171 cliente)

### Índice
1. Requisitos (descripción, actores, flujos).
2. Análisis.
3. Diseño (modelo de diseño y diagrama de secuencia).
4. Implementación.
5. Pruebas.
6. Esfuerzo.

### 1. Requisitos
- **RF-05:** «El sistema debe permitir a los pacientes comunicar incidencias y responder encuestas de satisfacción.» El CdU8 es la parte de las incidencias (las encuestas son el CdU9).
- **Descripción:** el paciente comunica una incidencia indicando su DNI, el tipo (cita, prueba, atención u otra), una descripción y, si quiere, la cita a la que se refiere. Puede ver las incidencias que ha comunicado (D-023).
- **Actor:** paciente.
- **Precondiciones:** el paciente está dado de alta (CdU22). Si indica una cita, existe y es suya (CdU25).
- **Flujo principal:**
  1. El paciente abre «CdU8 · Comunicar incidencia», escribe su DNI, elige el tipo, escribe la descripción y, si quiere, el código de la cita, y pulsa «Enviar incidencia».
  2. El cliente envía `POST /pacientes/{dni}/incidencias` con `{"tipo","descripcion","idCita"}`.
  3. El servidor comprueba los datos, que el paciente existe y, si hay cita, que es suya.
  4. Guarda la incidencia con un código `INC-n`, la fecha y el estado `ABIERTA`.
  5. El cliente muestra «Incidencia INC-n registrada. El personal del servicio la revisará.» y limpia el formulario.
- **Flujos alternativos:**
  - A1. Ver mis incidencias: «Ver mis incidencias» (`GET`) muestra la tabla de incidencias del paciente, de la más reciente a la más antigua.
  - A2. Falta el DNI, el tipo o la descripción → el cliente avisa sin llamar al servidor; si llega así al servidor, responde 400.
  - A3. Tipo no admitido, descripción de más de 500 caracteres o tipo CITA sin código de cita → 400.
  - A4. El paciente no existe, o la cita no existe o es de otro paciente → 404.
  - A5. Falla el servidor o no responde → mensaje de error sin detalles internos.
- **Postcondiciones:** la incidencia queda registrada como `ABIERTA`.
- **Reglas de validación:** DNI obligatorio (sin espacios, en mayúsculas); tipo `CITA`, `PRUEBA`, `ATENCION` u `OTRA`; descripción obligatoria de 500 caracteres como máximo; código de cita obligatorio solo para el tipo `CITA`.

| Elemento | Descripción |
|---|---|
| Actor principal | Paciente |
| Precondiciones | El paciente está dado de alta; la cita indicada (si la hay) es suya. |
| Postcondiciones | Incidencia registrada con código INC-n y estado ABIERTA. |

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaComunicarIncidencia | Interfaz (boundary) | Recoger los datos de la incidencia y mostrar la lista del paciente |
| ControladorComunicarIncidencia (cliente) | Control | Enviar la incidencia o pedir la lista y decidir qué muestra la vista |
| ControladorIncidencias (servidor) | Control | Traducir el resultado o los errores en un código HTTP y un mensaje |
| ServicioIncidencias | Control | Validar, comprobar paciente y cita, y guardar o listar incidencias |
| Incidencia | Entidad | Código, paciente, tipo, descripción, cita, fecha y estado |
| Paciente (CdU22) | Entidad | El paciente que comunica la incidencia |
| Cita (CdU25) | Entidad | La cita a la que se refiere la incidencia |

**Modelo de análisis**

<img width="2476" alt="CdU8-analisis" src="https://github.com/user-attachments/assets/74122de7-251e-47f9-b63c-3084bfc328f8" />


### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009).
- **Paquetes:** `incidencia` (nuevo, en servidor y cliente), `controlador`, `vista`.
- **API REST:** `POST` y `GET /pacientes/{dniPaciente}/incidencias` → **200**, **400**, **404** o **500**, siempre con `{"correcto","mensaje","incidencias"}` (como el CdU15 y el CdU28).
- **Comunicación por interfaces:** `ServicioIncidencias`, `IncidenciaRepositorio`, `PacienteRepositorio`, `CitaRepositorio`, `ClienteIncidencias`, `ControladorComunicarIncidencia`, `VistaComunicarIncidencia`.
- **Reutilización y decisiones (D-023):** pacientes del CdU22 y `PacienteNoEncontradoException` del CdU23; citas del CdU25 y `CitaNoEncontradaException` del CdU27, con la misma regla del CdU2 y el CdU4 (una cita de otro paciente se trata como si no existiera). Primero se validan los datos y después el paciente y la cita, para no revelar si un DNI está registrado. El reloj se inyecta (`Clock`).
- **Persistencia:** las incidencias, en memoria (`IncidenciaRepositorioEnMemoria`), como las cancelaciones del CdU27 y las agendas del CdU28.

**Modelo de diseño**

**Cliente**

<img width="2057" alt="CdU8-diseno-cliente" src="https://github.com/user-attachments/assets/d1d181f3-3186-41fe-beb7-171d326893ae" />

**Servidor**

<img width="2103" alt="CdU8-diseno-servidor" src="https://github.com/user-attachments/assets/57d9fe0d-92d0-4da6-b8d5-36c4773eb5bb" />

**Diagrama de secuencia (comunicar una incidencia)**

<img width="3138" alt="CdU8-secuencia" src="https://github.com/user-attachments/assets/ae8be626-7d34-46a9-9d97-7ddb6f8b5011" />

### 4. Implementación
- **Servidor:**
  - `incidencia/` (nuevo): `Incidencia`, `TipoIncidencia`, `EstadoIncidencia`, `IncidenciaRepositorio`, `IncidenciaRepositorioEnMemoria`, `ServicioIncidencias`, `ServicioIncidenciasImpl`, `DatosIncidencia`, `ResultadoIncidencias`, `DatosIncidenciaInvalidosException`.
  - `controlador/`: `ControladorIncidencias`, `RutasIncidencias`.
  - `Servidor`: registra las rutas con los mismos pacientes y citas que el resto de casos de uso.
- **Cliente:**
  - `incidencia/` (nuevo): `ClienteIncidencias`, `ClienteIncidenciasHttp`, `Incidencia`, `DatosIncidencia`, `ResultadoIncidencias`, `ErrorComunicacionException`.
  - `controlador/`: `ControladorComunicarIncidencia`, `ControladorComunicarIncidenciaImpl`.
  - `vista/`: `VistaComunicarIncidencia`, `VentanaComunicarIncidencia` (JavaFX), con el botón «CdU8 · Comunicar incidencia» en `AplicacionCliente`.
- **Rama y PR:** `feature/CdU8-comunicar-incidencia` · PR #172 · decisión D-023.
- **Versión del módulo:** servidor 0.27.0-SNAPSHOT · cliente 0.27.0-SNAPSHOT
- **Datos de prueba:** pacientes `12345678Z` y `00000001R`, citas `CITA-1` y `CITA-2` (ficticios).

| Módulo | Elemento | Descripción |
|---|---|---|
| Servidor | Modelo | `ServicioIncidenciasImpl` e `Incidencia` |
| Servidor | Controlador | Traduce los errores en 400/404/500 |
| Servidor | Ruta | `POST` y `GET /pacientes/{dniPaciente}/incidencias` |
| Servidor | Pruebas | T.4 y de integración de rutas |
| Cliente | Pantalla | Formulario y tabla de incidencias (JavaFX) |
| Cliente | Controlador | Envía la incidencia y muestra la lista |
| Cliente | Cliente HTTP | Envía las dos peticiones |
| Cliente | Pruebas | Cliente HTTP, controlador y ventana |

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (variante pesada) y conjetura de errores, combinadas con each use y pairwise (comprobado con PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU8-diseno-pruebas.md`, más los modelos PICT `CdU8-SI` y `CdU8-HI`.
- **Clases de prueba:**
  - Servidor: `ServicioIncidenciasImplCdU8Test`, `ControladorIncidenciasCdU8Test` y la prueba de integración `RutasIncidenciasCdU8Test`.
  - Cliente: `ClienteIncidenciasHttpCdU8Test`, `ControladorComunicarIncidenciaImplCdU8Test`, `VentanaComunicarIncidenciaCdU8Test`.
- **Fallos encontrados:** ninguno. **Pendientes del equipo:** PX-1 (guardar las incidencias en MySQL) y PX-2 (que el personal pueda revisarlas y cerrarlas).
- **Cobertura del paquete `incidencia`:** servidor 99 % de instrucciones y 96 % de ramas; cliente 96 % y 85 %.
- **Resultado:** `mvn verify` → BUILD SUCCESS · 141 casos del CdU8 + 3 de integración.
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 2 | 2 | 3 | 2 | 11 |

Esfuerzo previsto: 11 horas. Coste: 220 €.

El desarrollo se hace en la rama `feature/CdU8-comunicar-incidencia`, creada desde `develop`, y entra por pull request con al menos una revisión aprobada.


## CdU6 – Notificar cita (RF-2)

**Responsable:** David · **Iteración:** 5 (Construcción) · **Versión:** 0.29.0-SNAPSHOT · **Prioridad:** 3 · **Rama:** `feature/CdU6-notificar-cita` · **Issue:** #158 · **PR:** [#163](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/pull/163) (integrada)

El personal administrativo, al reprogramar una cita, puede seleccionar el canal mediante el que se notificará al paciente la nueva fecha y hora. El sistema permite realizar el aviso mediante SMS o aplicación, reutilizando el servicio general de notificaciones del CdU5.

### 1. Requisitos

- **RF-2:** el sistema debe permitir notificar al paciente los cambios realizados en una cita.
- **Actor principal:** personal administrativo.
- **Actor receptor:** paciente.
- **Precondiciones:** existe una cita seleccionada y susceptible de reprogramación; el administrativo dispone de los datos necesarios para realizar la operación.
- **Flujo principal:**
  1. El usuario busca y selecciona una cita en la ventana de reprogramación del CdU26.
  2. Introduce la nueva fecha y hora, el motivo de la reprogramación y selecciona el canal de notificación (SMS o aplicación).
  3. El cliente envía los datos al servidor mediante `POST /citas/{idCita}/reprogramacion`.
  4. El servidor valida los datos y realiza la reprogramación de la cita.
  5. Una vez actualizada la cita, el servidor intenta enviar la notificación al paciente y registrar el aviso con tipo `CITA`.
  6. El cliente muestra por separado el resultado de la reprogramación y el estado de la notificación.
- **Flujos alternativos:**
  * El canal de notificación no es válido → se rechaza la operación.
  * El paciente no existe, falta el teléfono para enviar un SMS o la pasarela no está disponible → la cita queda reprogramada, pero se informa de que la notificación no se ha enviado.
  * Se produce un fallo al guardar el historial de notificaciones → la cita permanece reprogramada y se informa de que el resultado de la entrega no está confirmado.
  * La cita no existe o no cumple las condiciones para reprogramarse → se rechaza la operación y no se intenta notificar.
  * Se produce un error interno al guardar la cita → se devuelve un error interno HTTP 500.
  * Se pierde la comunicación con el servidor → el cliente informa del error de comunicación.
- **Postcondiciones:** la cita queda reprogramada cuando la operación principal se realiza correctamente. La notificación puede quedar enviada, no enviada o sin confirmación de entrega.
- **Reglas de negocio:** se debe actualizar la cita antes de intentar enviar la notificación; los canales disponibles son SMS y aplicación; el aviso utiliza el tipo `CITA`; un fallo posterior en el envío o registro de la notificación no debe revertir la reprogramación.

### 2. Análisis

| Clase de análisis                      | Tipo                | Responsabilidad                                                                       |
| -------------------------------------- | ------------------- | ------------------------------------------------------------------------------------- |
| VentanaReprogramarCita                 | Interfaz (boundary) | Recoger los datos de reprogramación, permitir seleccionar el canal y mostrar los resultados |
| ClienteReprogramacionCitasHttp         | Interfaz (boundary) | Enviar la petición HTTP al servidor y comprobar la coherencia de la respuesta         |
| RutasReprogramacionCitas               | Control             | Exponer las operaciones REST de búsqueda y reprogramación                             |
| ControladorReprogramarCitaImpl         | Control             | Validar los datos de entrada y decidir qué información mostrar en la interfaz         |
| ControladorReprogramacionCitas         | Control             | Coordinar la operación y transformar los resultados y errores en respuestas HTTP      |
| ServicioReprogramacionCitasImpl        | Control             | Actualizar la cita y, posteriormente, solicitar el envío de la notificación           |
| ServicioNotificacionCitaImpl           | Control             | Construir el mensaje asociado a la cita y delegar su envío en el servicio general     |
| Cita                                   | Entidad             | Representar la cita que se desea reprogramar                                          |
| Notificacion                           | Entidad             | Representar el aviso generado y almacenado en el historial                            |
| DatosReprogramacionCita                | Datos               | Transportar los datos necesarios para realizar la reprogramación                      |
| ResultadoReprogramacion                | Datos               | Representar el resultado de la reprogramación y el estado de la notificación          |
| ResultadoReprogramacionConNotificacion | Datos               | Separar el resultado de la operación principal del resultado del aviso                |

El CdU6 reutiliza elementos del CdU26 para la gestión de citas y del CdU5 para el envío y almacenamiento de notificaciones. No incorpora una entidad ni un repositorio de notificaciones propios.

**Modelo de análisis**

<img width="967" height="280" alt="image" src="https://github.com/user-attachments/assets/6dfadb83-20c7-4b8b-b964-f07d54df1b0f" />


### 3. Diseño

- **Arquitectura:** cliente-servidor con patrón MVC y separación mediante interfaces e inyección por constructor (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y comunicación JSON mediante Jackson (D-009). Persistencia en MySQL (D-010). Versionado independiente de los módulos cliente y servidor (D-017).
- **Decisión específica:** D-022, «CdU6: notificación asociada a la reprogramación de una cita». Establece que la cita debe reprogramarse antes de intentar notificar, que se debe reutilizar el servicio del CdU5 y que el resultado de la notificación debe ser independiente del resultado de la reprogramación.
- **Paquetes:** `cita` (modelo y servicios), `notificacion` (servicios de notificación), `controlador` y `vista`.
- **API REST:** `POST /citas/{idCita}/reprogramacion` → **200** si la cita se reprograma correctamente, incluso si la notificación no se envía o no puede confirmarse; **400** si la reprogramación se rechaza o los datos son inválidos; **500** si se produce un error interno al guardar la cita.
- **Petición:** contiene `nuevaFechaHora`, `motivo` y `canal`, que admite los valores `SMS` o `APLICACION`.
- **Respuesta:** contiene `correcto`, `mensaje` y `estadoNotificacion`, con los posibles estados `NO_APLICA`, `ENVIADA`, `NO_ENVIADA` y `NO_CONFIRMADA`.
- **Comunicación por interfaces:** `ServicioReprogramacionCitas`, `ServicioNotificacionCita`, `ServicioNotificaciones`, `ClienteReprogramacionCitas`, `ControladorReprogramarCita` y `VistaReprogramarCita`.

**Modelo de diseño**

**Servidor**

<img width="1637" height="697" alt="image" src="https://github.com/user-attachments/assets/2188dad9-640e-48ed-a72b-2f8587f8784e" />

**Cliente**

<img width="832" height="688" alt="image" src="https://github.com/user-attachments/assets/da7631d6-2401-4d26-9160-af5ac48e0084" />

**Diagrama de secuencia**

![CdU6-secuencia](___)

### 4. Implementación

- **Servidor:**
  * `cita/`: `ServicioReprogramacionCitas`, `ServicioReprogramacionCitasImpl`, `DatosReprogramacionCita`, `ResultadoReprogramacion` y `ResultadoReprogramacionConNotificacion`.
  * `notificacion/`: `ServicioNotificacionCita`, `ServicioNotificacionCitaImpl`, `ServicioNotificaciones` y su implementación.
  * `controlador/`: `ControladorReprogramacionCitas` y `RutasReprogramacionCitas`.
  * `Servidor`: integra las dependencias y las rutas necesarias para ejecutar el caso de uso.
  * Reutiliza `PacienteRepositorio`, `NotificacionRepositorio`, `PasarelaNotificaciones` y `TipoNotificacion` del sistema existente. No se crea una tabla SQL específica para CdU6.
- **Cliente:**
  * `cita/`: `ClienteReprogramacionCitas`, `ClienteReprogramacionCitasHttp`, `DatosReprogramacionCita` y `ResultadoReprogramacion`.
  * `controlador/`: `ControladorReprogramarCita` y `ControladorReprogramarCitaImpl`.
  * `vista/`: `VistaReprogramarCita` y `VentanaReprogramarCita`, que incorporan el selector de canal de notificación y la presentación de los resultados.
  * La ventana se integra en el flujo existente del CdU26, sin crear una ventana independiente para el envío de notificaciones.
- **Rama y PR:** `feature/CdU6-notificar-cita` · PR [#163](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/pull/163) (integrada en `develop`).
- **Versión del módulo:** servidor `0.29.0-SNAPSHOT` · cliente `0.29.0-SNAPSHOT`.

### 5. Pruebas

- **Técnicas (T.4):** clases de equivalencia, each use, conjetura de errores y pairwise heredado de los datos HTTP del CdU26. No se documentan modelos PICT específicos del CdU6 ni aplicación específica de valores límite, cobertura de decisiones o MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU6-diseno-pruebas.md`. Se distinguen las pruebas propias de la nueva funcionalidad de las pruebas de regresión del CdU26.
- **Clases de prueba:**
  * **Servidor:**
    * `ServicioReprogramacionCitasImplCdU6Test`: envío por SMS y aplicación, paciente inexistente, ausencia de teléfono, pasarela no disponible, fallo al guardar el historial, canal inválido, cita inexistente o no reprogramable y error de persistencia.
    * `ControladorReprogramacionCitasCdU26Test`: traducción de resultados parciales y propagación de errores internos.
    * `RutasReprogramacionCitasCdU6Test`: respuestas HTTP 200, 400 y 500 según el resultado de la operación.
  * **Cliente:**
    * `ClienteReprogramacionCitasHttpCdU26Test`: envío del canal en JSON, respuesta parcial, respuesta incompleta y regresión pairwise.
    * `ControladorReprogramarCitaImplCdU26Test`: presentación del éxito parcial, validaciones y errores de comunicación.
    * `VentanaReprogramarCitaCdU26Test`: selección del canal y datos del formulario, además de las pruebas generales de la vista.
- **Fallos encontrados:** no constan fallos funcionales registrados con identificador PF-X específicos del CdU6. Durante la integración se corrigió el tratamiento de los errores internos de persistencia para evitar que se devolviera HTTP 400 en lugar de HTTP 500. La prueba `CdU6-RT-04` verifica este comportamiento.
- **Cobertura:** JaCoCo tiene configurado un mínimo global del 75 % de líneas. La comprobación no bloquea la compilación (`haltOnFailure=false`). El objetivo del 85 % para clases específicas del CdU6 aparece en las issues, pero no está configurado como regla JaCoCo. La última ejecución con Xvfb superó las comprobaciones globales.
- **Resultado:** `xvfb-run -a mvn -B verify` → **BUILD SUCCESS**.
  * Servidor: **3.363 tests**, 0 fallos, 0 errores y 17 omitidos.
  * Cliente: **2.504 tests**, 0 fallos, 0 errores y 0 omitidos.
  * Las pruebas JavaFX se ejecutaron en CI mediante Xvfb.
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo

| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
| ---------- | -------- | ------ | -------------- | ------- | ----- |
| 2          | 3        | 3      | 4              | 3       | 15    |

Estimación: 15 horas. 

---

## CU24 – Dar de baja paciente (RF-17)

**Responsable:** Carlos · **Iteración:** 5 · **Fase:** Construcción · **Versión:** 0.29.0-SNAPSHOT · **Prioridad:** 4  · **Rama:** `feature/CU24-dar-de-baja-paciente` · **Issue:** #146 (subissues #147 y #148)

### 1. Requisitos

- **Requisito:** RF-17: El sistema debe permitir al personal dar de baja pacientes.
- **Precondiciones:**
  - El servidor está disponible.
  - El usuario se ha autenticado como personal administrativo.
  - El paciente que se quiere dar de baja existe en el repositorio.
- **Flujo principal:**
  1. Personal administrativo introduce el DNI del paciente.
  2. Pulsa «Buscar».
  3. El cliente envía `GET /pacientes/{dni}` al servidor.
  4. El servidor busca y devuelve los datos del paciente.
  5. Se muestran los datos en modo lectura y habilita «Dar de baja».
  6. El personal administrativo pulsa «Dar de baja».
  7. Se muestra un diálogo de confirmación con el DNI.
  8. El personal administrativo confirma.
  9. El cliente envía `DELETE /pacientes/{dni}` al servidor.
  10. El servidor elimina al paciente.

- **Flujos alternativos:**
  - A1. El DNI está vacío: no se envía ninguna petición y se informa.
  - A2. El paciente no existe: se muestra informa.
  - A3. El servidor no está disponible o falla la base de datos: se informa del error de conexión y no se modifica nada.
  - A4. El usuario cancela la confirmación: no se envía ninguna petición.

- **Postcondiciones:** si la operación se acepta, el paciente queda eliminado físicamente de la base de datos y el formulario se limpia. No se realiza borrado en cascada de solicitudes, citas, notificaciones ni imágenes.
- **Reglas de validación:**
  - El DNI es obligatorio.
  - Solo se puede dar de baja a un paciente previamente buscado y cuyo DNI coincida con el mostrado.
  - La confirmación del usuario es obligatoria antes de enviar la petición.

### 2. Análisis

| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| `VentanaBajaPaciente` | Interfaz | Mostrar el DNI y los datos del paciente, habilitar la baja, pedir confirmación e informar del resultado. |
| `ControladorBajaPaciente` | Control | Coordinar la búsqueda, validar el estado de la vista, confirmar y solicitar la baja al cliente. |
| `ClienteModificacionPacientes` | Control | Consultar un paciente por DNI. Reutilizado del CU23. |
| `ControladorPacientes` | Control | Adaptar la operación de baja al contrato HTTP y traducir las excepciones del servicio. |
| `ServicioPacientes` | Control | Aplicar las reglas de negocio de la baja y coordinar el acceso al repositorio. |
| `PacienteRepositorio` | Control | Persistencia: buscar y eliminar pacientes por DNI. |
| `Paciente` | Entidad | Representar los datos del paciente: DNI, nombre, apellidos, fecha de nacimiento y teléfono. |

**Modelo de Análisis**

<img width="1679" height="276" alt="Diagrama Analisis It5" src="https://github.com/user-attachments/assets/2c3747ee-556f-4910-b127-7ad419c5b9c2" />


### 3. Diseño

- **Arquitectura:** cliente-servidor, MVC en el cliente, JavaFX, API REST con Javalin y JSON/Jackson.
- **Reutilización:** la consulta `GET /pacientes/{dni}` ya existe en `RutasModificacionPacientes` y se reutiliza sin cambios. La baja añade `DELETE /pacientes/{dni}`.
- **API REST:**
  - `GET /pacientes/{dni}` → `200` con `ResultadoPaciente` y los datos del paciente; `404` con `noEncontrado = true` si no existe.
  - `DELETE /pacientes/{dni}` → `200` con `ResultadoBaja(true, mensaje)` si se elimina; `400` con `ResultadoBaja(false, mensaje)` ante datos inválidos, paciente inexistente, datos asociados o fallo de persistencia.
- **Comunicación por interfaces:** `VistaBajaPaciente`, `ControladorBajaPaciente`, `ClientePacientes`, `ClienteModificacionPacientes`, `ServicioPacientes` y `PacienteRepositorio`. Las implementaciones se conectan por constructor.
- **Consulta:** se reutilizan `ClienteModificacionPacientes.consultar`, `ClienteModificacionPacientesHttp`, `ControladorModificacionPacientes`, `ServicioModificacionPacientesImpl` y `PacienteRepositorio.buscarPorDni`.
- **Baja:** `ServicioPacientesImpl.darDeBaja` normaliza el DNI, comprueba que existe, llama a `PacienteRepositorio.eliminar` y devuelve el paciente eliminado.
- **Persistencia:** se reutilizan los repositorios existentes; no se modifica el esquema. En MySQL, una violación de clave foránea se traduce en `PacienteConDatosAsociadosException`.
- **Sin cascada:** si el paciente tiene solicitudes o citas asociadas, el borrado se rechaza y se informa al usuario.
- **Vista:** el botón «Dar de baja» empieza deshabilitado y solo se habilita tras mostrar un paciente. Si el usuario cambia el DNI, la baja deja de ser válida hasta volver a buscar.
- **Controlador de cliente:** `buscar()` limpia el estado, valida el DNI y muestra el paciente o el error. `darDeBaja()` comprueba que hay un paciente buscado, que el DNI coincide, pide confirmación y envía la petición.
- **Clases reutilizadas:** `Paciente`, `PacienteNoEncontradoException`, `DatosInvalidosException`, `DatosPaciente`, `ResultadoPaciente` y `ErrorComunicacionException`.

**Diagrama de clases**

  **Cliente**

<img width="1640" height="1231" alt="Diagrama Clases It5 Cliente" src="https://github.com/user-attachments/assets/7c6e3064-5fe8-4292-94c7-2e42516deac1" />

**Servidor**
  
<img width="2464" height="1130" alt="Diagrama Clases It5 Servidor" src="https://github.com/user-attachments/assets/12a256a1-5218-4479-b54e-0b2c7a4feb85" />

**Diagrama de secuencia**

**Primera fase:** Búsqueda de dni

<img width="1694" height="1556" alt="Diagrama Secuencia It5 Buscar" src="https://github.com/user-attachments/assets/26cb455d-3301-47c9-af94-3babd8e65032" />

**Segunda fase:** Dar de baja paciente

<img width="2278" height="2780" alt="Diagrama Secuencia It5 Dar de baja" src="https://github.com/user-attachments/assets/a1c11d5d-1120-4a79-89a1-219d001dc4d6" />

No se incluye el flujo a partir de `ServicioModificacionPacientesImpl` porque son clases reutilizadas y ya detalladas en el CU23.

### 4. Implementación

- **Servidor:**
  - `ResultadoBaja` implementa el record `(boolean correcto, String mensaje)` y añade `error(String)`.
  - `PacienteConDatosAsociadosException` representa el rechazo del borrado por claves foráneas.
  - `PacienteRepositorio` se amplía con `boolean eliminar(String dni)`.
  - `PacienteRepositorioEnMemoria` elimina del `Map` y devuelve si existía.
  - `PacienteRepositorioMySql` ejecuta `DELETE FROM paciente WHERE dni = ?` y traduce `SQLIntegrityConstraintViolationException` a `PacienteConDatosAsociadosException`.
  - `ServicioPacientes` se amplía con `Paciente darDeBaja(String dni)`.
  - `ServicioPacientesImpl` valida el DNI, lo normaliza, busca el paciente, lo elimina y devuelve la entidad eliminada.
  - `ControladorPacientes` implementa `darDeBaja(String)`, compone el mensaje de éxito y traduce `DatosInvalidosException`, `PacienteNoEncontradoException`, `PacienteConDatosAsociadosException` e `IllegalStateException` a `ResultadoBaja`.
  - `RutasPacientes` registra `DELETE /pacientes/{dni}` y responde `200` o `400` según `resultado.correcto()`.
  - `Servidor` reutiliza el repositorio, el servicio y las rutas de pacientes existentes; no hay un bloque de cableado nuevo.

- **Cliente:**
  - `ResultadoBaja` replica el DTO del servidor.
  - `ClientePacientes` se amplía con `ResultadoBaja darDeBaja(String dni)`.
  - `ClientePacientesHttp` codifica el DNI, envía `DELETE /pacientes/{dni}`, lee siempre el cuerpo `ResultadoBaja` y traduce `IOException`, `InterruptedException` e `IllegalArgumentException` a `ErrorComunicacionException`.
  - `VistaBajaPaciente` define el contrato de la ventana; `VentanaBajaPaciente` implementa la interfaz JavaFX.
  - `ControladorBajaPaciente` define `buscar()` y `darDeBaja()`; `ControladorBajaPacienteImpl` implementa la lógica.
  - `AplicacionCliente` añade la opción «CU24 · Dar de baja paciente» y el método `abrirBajaPaciente`, que conecta `VentanaBajaPaciente`, `ControladorBajaPacienteImpl`, `ClienteModificacionPacientesHttp` y `ClientePacientesHttp`.
  - Se reutilizan `DatosPaciente`, `ResultadoPaciente` y `ErrorComunicacionException`; no se crea otra excepción de comunicación.

### 5. Pruebas
Se aplicaron clases de equivalencia, valores límite, *each use*, *pairwise*, cobertura de decisiones/MC/DC y conjetura de errores. Se usaron dobles y Mockito para aislar dependencias; además, las rutas se comprobaron mediante HTTP y la ventana con JavaFX.

**Casos ejecutados por clase:** servidor: `ServicioPacientesImpl` (18), `PacienteRepositorioEnMemoria` (8), `PacienteRepositorioMySql` (9), `ControladorPacientes` (7) y `RutasPacientes` (5). Cliente: `ClientePacientesHttp` (15), `ControladorBajaPacienteImpl` (22) y `VentanaBajaPaciente` (12). **Total: 96 ejecuciones**, 47 en servidor y 49 en cliente.

Durante la preparación se corrigieron problemas de fixtures y expectativas de tests, y se adaptaron dobles de pruebas existentes a las interfaces actuales. No se identificaron fallos de producción CdU24 ni quedan PX pendientes. La verificación completa terminó con **`mvn verify`: BUILD SUCCESS**.

### 6. Esfuerzo

| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 2 | 2 | 3 | 2 | 11 |

Esfuerzo: 11 horas  Coste: 220€

# Iteración 6

| Caso de uso | Responsable |
|---|---|
| CdU36 - Generar Estadísticas | Carlos |
| CdU35 - Auditar actividades y acceso a datos | David |
| CdU21 - Consultar estadísticas de mis solicitudes | Ana |
| CdU32 - Generar informes operativos | Alejandro |
| CdU31 - Gestionar huecos de agenda | Lucas |
| CdU33 – Configurar parámetros | Roberto |
---

## CdU36 – Generar estadísticas (RF-28)

**Responsable:** Carlos · **Iteración:** 6 · **Fase:** Construcción · **Versión:** 0.31.0 · **Prioridad:** 4 · **Rama:** `feature/CU36-generar-estadisticas` · **Issue:** #179

Permite al usuario consultar un resumen estadístico del sistema (pacientes, solicitudes, citas y valoraciones de encuestas). El cliente solicita las estadísticas al servidor, que las calcula a partir de los servicios de dominio y devuelve un DTO con los datos disponibles; si algún bloque falla, se informa mediante avisos y se muestra el resto de la información.

---

## 1. Requisitos

- **RF-28:** El sistema debe permitir a los administradores generar estadísticas globales y 
reportes de uso.
- **Actor:** Administrativo.
- **Precondiciones:** El cliente puede contactar con el servidor. El cliente es un administrador.
- **Flujo principal:**
  1. El administrador abre la pantalla «Generar estadísticas».
  2. El administrador pulsa la acción de generar/consultar estadísticas.
  3. El cliente envía `GET /estadisticas` al servidor.
  4. El servidor obtiene los datos necesarios.
  5. El servidor devuelve las estadísticas al cliente.
  6. El cliente muestra los datos: pacientes, solicitudes (diagnósticas/seguimiento/prioridades), citas (total y por estado) y puntuaciones de encuestas (por médico y globales).
- **Flujos alternativos:**
  - **A1. Sin conexión / error de comunicación:** el cliente no puede contactar con el servidor → se muestra el mensaje de error de conexión y no se inventan estadísticas.
  - **A2. Fallo parcial de un bloque:** un servicio/repositorio falla al calcular un bloque → `ServicioEstadisticasImpl` captura la excepción, añade un aviso y deja `null`/vacío solo ese bloque; el resto se devuelve y se muestra al usuario.
  - **A3. Fallo total del servidor:** el controlador del servidor no puede generar la respuesta → devuelve `correcto=false`, mensaje de error y `estadisticas=null` (HTTP 500).
- **Postcondiciones:** No se modifica el estado del sistema (operación de solo lectura). El usuario ve las estadísticas disponibles o un mensaje de error comprensible.
- **Reglas de validación / seguridad:** `GET /estadisticas` no recibe parámetros. Los campos numéricos/objetos del DTO pueden ser `null` cuando su bloque no se pudo calcular. `avisos` vacío/ausente indica que no hubo incidencias parciales. Las medias por médico se agrupan por DNI de médico de la solicitud diagnóstica asociada a la encuesta (`Encuesta -> Cita -> SolicitudPrueba`); si no se puede resolver, se usa `"DESCONOCIDO"`.

---

## 2. Análisis

| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| `VentanaEstadisticas` | Interfaz (boundary) | Muestra la acción de generar, el estado de carga, las estadísticas y los avisos/errores. |
| `ControladorEstadisticas` (cliente) | Control | Coordina la carga de estadísticas y traduce el resultado a la vista. |
| `ControladorEstadisticas` (servidor) | Control | Delega en el servicio, construye `ResultadoEstadisticas` y traduce fallos totales a error controlado. |
| `ServicioEstadisticas` | Control | Orquesta el cálculo de estadísticas, aplica la degradación parcial por bloques y compone el DTO. |
| `ServicioPacientes` / `ServicioSolicitudes` / `ServicioSolicitudSeguimiento` / `ServicioCitas` / `ServicioEncuestas` | Control | Exponen los conteos/agregaciones y medias necesarios para las estadísticas. |
| `Estadisticas` | Entidad | DTO de respuesta con contadores, desglose por prioridad/estado, medias y avisos. |

**Modelo de análisis**

<img width="1642" height="575" alt="Diagrama Analisis It6" src="https://github.com/user-attachments/assets/3e11bdd5-ea51-4398-bdcf-e96889912fe9" />


---

## 3. Diseño

- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia en MySQL, o en memoria si no está definida `MYSQL_URL` (D-010).
- **Paquetes:** `es.uclm.esi.iso2.radiodiagnostico.estadisticas` (DTOs/servicio/cliente HTTP), `controlador`, `vista`. Reutiliza servicios y repositorios existentes de `paciente`, `solicitud`, `prueba`, `cita` y `encuesta`.
- **API REST:**
  - `GET /estadisticas` → **200** estadísticas generadas (`correcto=true`, `estadisticas` con datos y `avisos` vacíos o con incidencias parciales). → **500** fallo total (`correcto=false`, `mensaje` de error, `estadisticas=null`).
  - **Cuerpo de respuesta (éxito/parcial):**
    ```json
    {
      "correcto": true,
      "mensaje": "Estadísticas generadas.",
      "estadisticas": {
        "numPacientes": 42,
        "numSolicitudesDiagnosticas": 10,
        "numSolicitudesSeguimiento": 5,
        "solicitudesPorPrioridad": { "URGENTE": 3, "PREFERENTE": 4, "ORDINARIO": 8 },
        "numCitas": 20,
        "citasAsignadas": 3,
        "citasConfirmadas": 4,
        "citasRealizadas": 9,
        "citasCanceladas": 4,
        "puntuacionesMedicos": [
          {
            "dniMedico": "11111111A",
            "atencion": 4.5,
            "puntualidad": 4.0,
            "instalaciones": 4.2,
            "informacion": 4.8,
            "global": 4.375,
            "numEncuestas": 2
          }
        ],
        "puntuacionMedia": {
          "atencion": 4.3,
          "puntualidad": 4.1,
          "instalaciones": 4.0,
          "informacion": 4.4,
          "global": 4.2,
          "numEncuestas": 10
        },
        "avisos": []
      }
    }
    ```
  - Ante `IOException`/timeout/interrupción, el cliente lanza `ErrorComunicacionException`.
- **Comunicación por interfaces:** `ServicioEstadisticas`, `ClienteEstadisticas`, `VistaEstadisticas`, `ControladorEstadisticas` (cliente) y los servicios de dominio (`ServicioPacientes`, `ServicioSolicitudes`, `ServicioSolicitudSeguimiento`, `ServicioCitas`, `ServicioEncuestas`). Inyección por constructor.
- **Persistencia / sistemas externos simulados:** repositorios MySQL/en memoria existentes. Conteos por `contar()` / `contarPorPrioridad()` / `contarPorEstado()`; medias de encuestas calculadas en servicio a partir de encuestas/citas/solicitudes.
- **Reutilización:** reutiliza repositorios y servicios de pacientes, solicitudes diagnósticas, solicitudes de seguimiento, citas y encuestas; reutiliza el patrón de cliente HTTP (`ErrorComunicacionException`, `ObjectMapper` con `JavaTimeModule`) y la integración de menú en `AplicacionCliente`.

**Modelo de diseño**

**Cliente**

<img width="2349" height="1237" alt="Diagrama Clases It6 Cliente" src="https://github.com/user-attachments/assets/691055ad-18cd-457e-9e1d-dd14f74f3476" />

**Servidor**

<img width="1104" height="2288" alt="Diagrama Clases It6 Servidor" src="https://github.com/user-attachments/assets/676ef5fa-e102-4f1d-895f-87fd440c051d" />

**Diagrama de secuencia**

<img width="2665" height="1056" alt="Diagrama Secuencia It6" src="https://github.com/user-attachments/assets/08d5b2b9-d83f-463e-b7b5-c5e5f6590490" />

---

## 4. Implementación

- **Servidor:**
  - `estadisticas/`: `Estadisticas`, `PuntuacionMedia`, `PuntuacionMedico`, `ResultadoEstadisticas`, `ServicioEstadisticas`, `ServicioEstadisticasImpl`.
  - `controlador/`: `ControladorEstadisticas`, `RutasEstadisticas`.
  - `Servidor.java`: registro de `RutasEstadisticas`.
  - Extensiones de soporte: `PacienteRepositorio*`/`ServicioPacientes*` (`contar/getNumPacientes`), `SolicitudRepositorio*`/`ServicioSolicitudes*` y `SolicitudSeguimientoRepositorio*`/`ServicioSolicitudSeguimiento*` (`contar/getNumSolicitudes`, `contarPorPrioridad/getPrioridadSolicitudes`), `CitaRepositorio*`/`ServicioCitas*` (`contar/getNumCitas`, `contarPorEstado/getEstadosCitas`), `ServicioEncuestas*` (`getPuntuacionesMedicos`, `getPuntuacionMedia`).
- **Cliente:**
  - `estadisticas/`: `ClienteEstadisticas`, `ClienteEstadisticasHttp`, `ErrorComunicacionException`, `Estadisticas`, `PuntuacionMedia`, `PuntuacionMedico`, `ResultadoEstadisticas`.
  - `controlador/`: `ControladorEstadisticas`, `ControladorEstadisticasImpl`.
  - `vista/`: `VistaEstadisticas`, `VentanaEstadisticas`.
  - `AplicacionCliente.java`: entrada de menú `CU36 · Generar estadísticas`.
- **Rama y PR:** `feature/CU36-generar-estadisticas` · PR #_<pendiente>_ · Issue #_<pendiente>_.
- **Versión del módulo:** servidor `0.31.0-SNAPSHOT` · cliente `0.31.0-SNAPSHOT`.
- **Datos de prueba:** datos ficticios definidos en CSV de `cdu36` y en dobles de los tests `*CdU36Test`.
- **Pendiente de integración (si aplica):** no aplica autenticación/sesión en este flujo; si se incorpora, la vista debería obtener el contexto de usuario del login compartido.

---

## 5. Pruebas

- **Técnicas (T.4):** clases de equivalencia, valores límite, conjetura de errores, cobertura de decisiones y pairwise (PICT), según el diseño de `CdU36`.
- **Diseño de pruebas:** `docs/testing/CdU36-diseno-pruebas.md`, modelos PICT `docs/testing/CdU36-*.pict.txt` y semillas `docs/testing/CdU36-*.semilla.txt`.
- **Clases de prueba:**
  - Servidor: `EstadisticasCdU36Test`, `ResultadoEstadisticasCdU36Test`, `ServicioEstadisticasImplCdU36Test`, `ControladorEstadisticasCdU36Test`, `RutasEstadisticasCdU36Test`.
  - Cliente: `EstadisticasCdU36Test`, `ResultadoEstadisticasCdU36Test`, `ClienteEstadisticasHttpCdU36Test`, `ControladorEstadisticasImplCdU36Test`, `VentanaEstadisticasCdU36Test`.
- **Datos de prueba:** `servidor/src/test/resources/cdu36/*.csv` y `cliente/src/test/resources/cdu36/*.csv`.
- **Fallos encontrados:**
  - **Corregidos:** _Completar con los fallos detectados/corregidos durante la iteración (si los hay)._
  - **Pendientes del equipo (`@Disabled`):** _Ninguno documentado en el diseño actual._
  - **Sin caso de prueba (si aplica):** no se añaden pruebas de integración SQL real; se cubre la lógica con dobles/en memoria conforme al alcance del módulo.
- **Cobertura:** _Pendiente de registrar (ejecutar `mvn verify` con JaCoCo y anotar líneas/ramas)._
- **Resultado:** _Pendiente de ejecución en este entorno._ Ejecución esperada: `mvn verify`.
- **Informe completo:** página «Informes de pruebas».

---

## 6. Esfuerzo

| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 3 | 5 | 6 | 7 | 6 | 27 |

Esfuerzo: 27 horas. Coste: 540 €.

---

# CdU35 – Auditar actividades y acceso a datos

**Requisito funcional:** RF-26 – Auditoría de actividades y accesos a datos  
**Pull Request:** [PR #190 – Implementa CdU35 auditoría de actividades y accesos](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/pull/190)  
**Rama:** `feature/CdU35-auditar-actividades`  
**Commit de referencia:** `ffc13d1a7453318091cf0f32672c6db980c74174`  
**Estado:** Implementación desarrollada y pruebas documentadas.

---

## 1. Requisitos

El objetivo del CdU35 es registrar las actividades realizadas en el sistema y los accesos a información, proporcionando un mecanismo de auditoría que permita conocer qué operaciones se han ejecutado, sobre qué recursos y cuál ha sido su resultado.

La funcionalidad debe permitir:

- Registrar el inicio y la finalización de las operaciones auditadas.
- Identificar la acción realizada y el recurso afectado.
- Registrar el resultado de cada operación.
- Asociar los eventos de inicio y finalización mediante un identificador común de operación.
- Almacenar los eventos de auditoría de forma persistente.
- Consultar los registros mediante filtros y paginación.
- Restringir la consulta de auditoría a usuarios con los permisos correspondientes.
- Evitar que se almacenen datos clínicos sensibles dentro de los detalles de auditoría.
- Mantener un registro histórico de las operaciones, evitando modificaciones o eliminaciones desde la aplicación.

La implementación contempla que la identidad autenticada todavía no está disponible en esta iteración. Por ello, el sistema permite registrar los eventos con identidad desconocida, sin inventar ni aceptar una identidad proporcionada libremente por el cliente.

## 2. Análisis

El caso de uso contempla dos comportamientos principales:

**A. Registro automático de actividades**

Cuando un usuario realiza una operación sobre una ruta funcional del servidor, el sistema registra automáticamente el comienzo de la operación. Una vez finalizada la petición, registra un segundo evento con el resultado obtenido.

Ambos eventos quedan relacionados mediante un identificador de operación, lo que permite reconstruir el resultado de cada petición.

**B. Consulta de auditoría**

Un administrador con los permisos adecuados puede consultar los registros almacenados. La consulta admite filtros y paginación para facilitar la búsqueda de operaciones concretas.

La consulta requiere una identidad autenticada y el permiso `AUDITAR_ACCESOS`. Mientras no se complete la integración de identidad prevista en CdU38, las peticiones sin identidad confiable reciben una respuesta HTTP 401.

### Modelo de análisis

El modelo de análisis se organiza mediante el patrón BCE:

| Elemento           | Tipo         | Responsabilidad                                   |
| ------------------ | ------------ | ------------------------------------------------- |
| `InterfazAuditoria` | `«boundary»` | Permite al administrador consultar los registros. |
| `ControlAuditoria`  | `«control»`  | Coordina las operaciones de consulta.             |
| `EventoAuditoria`   | `«entity»`   | Representa un evento registrado.                  |
| `FiltrosAuditoria`  | `«entity»`   | Contiene los criterios de búsqueda.               |
| `PaginaAuditoria`   | `«entity»`   | Representa los resultados paginados.              |

El actor principal es el administrador, que inicia la consulta desde la interfaz. El control valida y coordina la búsqueda, utilizando los filtros y obteniendo una página de eventos.

El registro automático se produce transversalmente durante las peticiones HTTP, sin que cada controlador funcional tenga que implementar individualmente la lógica de auditoría.

**Diagrama de análisis**

<img width="1012" height="350" alt="image" src="https://github.com/user-attachments/assets/535df502-84c7-4e19-be4d-3f3dfa8f281c" />


## 3. Diseño

La solución mantiene la arquitectura cliente-servidor del proyecto y la separación de responsabilidades mediante interfaces e inyección de dependencias.

### Diseño del cliente

El cliente incorpora una interfaz JavaFX para consultar los registros y los componentes necesarios para comunicarse con el servidor.

| Clase o componente         | Responsabilidad                                                    |
| -------------------------- | ------------------------------------------------------------------ |
| `VentanaAuditoria`         | Presenta los registros y los controles de búsqueda.                |
| `ControladorAuditoria`     | Define las operaciones disponibles para la consulta desde el cliente. |
| `ControladorAuditoriaImpl` | Coordina la interacción entre la vista y el cliente HTTP.          |
| `ClienteAuditoria`         | Define el contrato de comunicación con el servidor.                |
| `ClienteAuditoriaHttp`     | Implementa las peticiones HTTP y el tratamiento de respuestas.     |
| DTO de auditoría           | Transportan los filtros y los resultados de consulta.              |

### Diseño del servidor

El servidor incorpora los componentes responsables de recibir las consultas, aplicar las restricciones de acceso, coordinar la persistencia y registrar automáticamente las operaciones.

| Clase o componente            | Responsabilidad                                                          |
| ----------------------------- | ------------------------------------------------------------------------ |
| `RutasAuditoria`              | Expone el endpoint de consulta de auditoría.                             |
| `ControladorAuditoria`        | Gestiona las peticiones recibidas en el servidor.                        |
| `ServicioAuditoria`           | Define las operaciones de auditoría.                                     |
| `ServicioAuditoriaImpl`       | Implementa la lógica de registro y consulta.                             |
| `AuditoriaRepositorio`        | Define el contrato de persistencia.                                      |
| `AuditoriaRepositorioMySql`   | Implementa el almacenamiento y recuperación en MySQL.                    |
| `FiltroAuditoriaHttp`         | Intercepta las peticiones y registra los eventos de inicio y finalización. |
| `ProveedorIdentidadAuditoria` | Obtiene la identidad disponible para asociarla a los eventos.            |

### Persistencia

Los eventos se almacenan en MySQL mediante un repositorio específico. La consulta admite filtros, ordenación y paginación.

La aplicación proporciona operaciones de inserción y consulta, sin exponer operaciones de actualización o eliminación de eventos.

Para reforzar esta propiedad en el despliegue, el usuario de base de datos destinado a auditoría debe disponer únicamente de los permisos necesarios para consultar e insertar registros.

**Diagrama de clases de diseño**

<img width="1186" height="750" alt="image" src="https://github.com/user-attachments/assets/054417b9-e5e1-4552-b817-fa41719f778a" />

<img width="1511" height="745" alt="image" src="https://github.com/user-attachments/assets/63dbf7c0-ded3-4b6f-a7bb-449c7999d315" />


## 4. Implementación

La implementación se ha realizado en los módulos `servidor` y `cliente`, manteniendo la separación entre interfaz, controlador, servicio, repositorio y comunicación HTTP.

### 4.1. Registro automático de operaciones

Se ha implementado `FiltroAuditoriaHttp`, que intercepta las peticiones correspondientes a las rutas funcionales registradas en el servidor.

El filtro genera dos eventos por operación:

- **Evento inicial:** registra el comienzo de la petición.
- **Evento final:** registra el resultado obtenido al terminar la petición.

Los dos eventos comparten un identificador de operación, permitiendo relacionarlos.

Se registran datos como la acción, el recurso afectado, el identificador del recurso, el resultado y la identidad disponible.

La identidad se obtiene mediante `ProveedorIdentidadAuditoria`, y no se acepta como identidad fiable un valor arbitrario enviado mediante parámetros de consulta.

### 4.2. Matriz de cobertura de rutas

Se ha incorporado una matriz de cobertura transversal para comprobar el comportamiento del filtro sobre las rutas funcionales del servidor.

La matriz contiene **48 rutas funcionales** y una ruta sintética adicional utilizada para comprobar que una ruta no funcional no genera eventos de auditoría.

Las pruebas levantan un servidor Javalin y realizan peticiones HTTP reales sobre las rutas registradas. Para aislar el comportamiento del filtro, se utilizan dobles de los controladores.

Se comprueba que:

- Cada petición reconocida genera un evento inicial y otro final.
- Los dos eventos comparten el mismo identificador de operación.
- Se registran correctamente la acción, el recurso y el resultado.
- La identidad desconocida se representa correctamente.
- No se almacenan datos clínicos procedentes del cuerpo de la petición.

La matriz completa se encuentra en:

`docs/testing/CdU35-matriz-cobertura-auditoria.md`

También se ha incorporado el fichero:

`servidor/src/test/resources/cdu35/matriz-rutas-auditoria.csv`

### 4.3. Gestión de errores durante la auditoría

Se han contemplado los fallos que pueden producirse al registrar los eventos.

Si falla el registro del evento inicial, la petición no continúa hacia el controlador funcional y se devuelve un error HTTP 503.

Si falla el registro del evento final, se devuelve también un error HTTP 503. En este caso, la operación funcional podría haberse aplicado, por lo que el cliente debe comprobar el estado del recurso antes de repetirla.

La solución no garantiza atomicidad entre la operación funcional y el registro de auditoría.

### 4.4. Consulta de registros

Se ha implementado el endpoint de consulta mediante `RutasAuditoria` y los componentes correspondientes del servidor.

La consulta permite aplicar filtros y recuperar resultados paginados.

El acceso está restringido mediante la comprobación de identidad y permisos:

- HTTP 401 cuando no existe una identidad autenticada.
- HTTP 403 cuando la identidad no dispone del permiso `AUDITAR_ACCESOS`.

La identidad no se obtiene de los parámetros enviados por el cliente.

### 4.5. Persistencia MySQL

Se ha implementado `AuditoriaRepositorioMySql`, encargado de insertar y consultar los eventos.

La consulta utiliza parámetros SQL y mantiene una ordenación determinista. La recuperación de resultados y el cálculo del total se realizan dentro de una misma conexión y transacción con aislamiento `REPEATABLE_READ`.

La aplicación no proporciona operaciones de modificación ni eliminación de eventos.

La creación de la tabla utiliza `CREATE TABLE IF NOT EXISTS`. Esto permite crearla en instalaciones nuevas, pero no modifica automáticamente una tabla antigua que ya exista con una estructura diferente. En ese caso sería necesaria una migración específica.

### 4.6. Cliente JavaFX

Se ha incorporado la funcionalidad de consulta en el módulo cliente mediante la ventana `VentanaAuditoria`, su controlador y el cliente HTTP correspondiente.

El cliente permite realizar consultas y presentar los resultados recibidos del servidor.

Se comprueba el estado HTTP antes de interpretar el contenido JSON, evitando presentar como correcta una respuesta que realmente haya terminado con un error HTTP.

También se contempla el tratamiento de errores de comunicación y respuestas JSON inválidas.

### 4.7. Limitaciones y dependencias futuras

La implementación deja documentadas las siguientes dependencias:

- **CdU38:** integración de la identidad autenticada y habilitación del acceso a la consulta desde la navegación correspondiente.
- **Configuración de despliegue:** restricción de permisos del usuario MySQL para impedir actualizaciones y eliminaciones de registros de auditoría.
- **Migraciones:** si existe una tabla de auditoría antigua con una estructura incompatible, será necesario aplicar una migración.

Estas limitaciones no impiden completar la implementación prevista para CdU35.

## 5. Pruebas

Se han desarrollado pruebas unitarias y de integración para comprobar el comportamiento del registro automático, la consulta, la persistencia y la comunicación HTTP.

El diseño de pruebas se encuentra documentado en:

`docs/testing/CdU35-diseno-pruebas.md`

### Técnicas y escenarios comprobados

- Pruebas de clases de equivalencia para los distintos resultados de las operaciones.
- Conjetura de errores para comprobar fallos durante el registro de eventos.
- Pruebas de integración HTTP con Javalin.
- Pruebas de persistencia y tratamiento de errores SQL.
- Pruebas de autorización para respuestas HTTP 401 y 403.
- Pruebas de comunicación HTTP en el cliente.
- Comprobación de que los datos clínicos no se incorporan a los detalles de auditoría.
- Pruebas de la matriz de rutas funcionales.

### Resultados de ejecución

La última ejecución documentada de `mvn clean verify` finalizó correctamente.

| Módulo       | Pruebas   | Fallos | Errores | Omitidas |
| ------------ | --------: | -----: | ------: | -------: |
| Servidor     | 3.510     | 0      | 0       | 17       |
| Cliente      | 2.571     | 0      | 0       | 0        |
| **Total**    | **6.081** | **0**  | **0**   | **17**   |

**Resultado:** `BUILD SUCCESS`.

### Cobertura JaCoCo

| Módulo   | Cobertura de líneas |
| -------- | ------------------: |
| Servidor | 84,77 %             |
| Cliente  | 85,47 %             |

La cobertura de las principales clases de CdU35 es:

| Clase                       | Cobertura de líneas |
| --------------------------- | ------------------: |
| `FiltroAuditoriaHttp`       | 93,0 %              |
| `RutasAuditoria`            | 89,7 %              |
| `AuditoriaRepositorioMySql` | 84,4 %              |
| `ClienteAuditoriaHttp`      | 79,4 %              |
| `ControladorAuditoriaImpl`  | 84,1 %              |
| `VentanaAuditoria`          | 83,3 %              |

Las comprobaciones globales de cobertura de servidor y cliente superan el umbral del 75 % establecido para el proyecto.

Se mantiene un aviso de cobertura asociado a `ControladorAltaPacienteImpl`, perteneciente al CdU22 y ajeno a esta implementación. También permanece un aviso preexistente por declaraciones duplicadas de Surefire en el POM raíz.


## 6. Esfuerzo

| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 3 | 5 | 7 | 8 | 7 | 30 |

## CdU21 – Consultar estadísticas de mis solicitudes (RF-14)

### 1. Requisitos
- **RF-14:** el sistema debe permitir a los médicos consultar estadísticas de sus solicitudes (tiempos de espera, uso de recursos, adherencia al seguimiento).
- **Actor:** médico.
- **Precondiciones:** el usuario es médico (registro de médicos del CdU13).
- **Flujo principal:**
  1. El médico escribe su DNI y, si quiere, el periodo (desde / hasta).
  2. El cliente pide las estadísticas (`GET /medicos/{dni}/estadisticas`).
  3. El servidor comprueba que es médico y que el periodo es válido, y calcula con sus solicitudes, citas y seguimientos: reparto por estado, tiempo de espera, uso de recursos y adherencia.
  4. El cliente muestra las estadísticas (con «—» donde no hay dato).
- **Flujos alternativos:** sin DNI, fin futuro o inicio posterior al fin → aviso sin llamar al servidor; el DNI no es de un médico → rechazo; fechas mal escritas → rechazo; sin solicitudes en el periodo → todo a 0 y aviso; fallo de la base de datos → mensaje genérico; sin conexión o respuesta no válida → error de conexión.
- **Postcondiciones:** ninguna (solo consulta).

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaEstadisticasMedico | Interfaz (boundary) | Recoger el DNI y el periodo; mostrar las estadísticas |
| ControladorEstadisticasMedico (cliente) | Control | Comprobar los datos, pedir las estadísticas y decidir qué muestra la vista |
| ControladorEstadisticasMedico (servidor) | Control | Recibir la petición y traducir los errores en un resultado |
| ServicioEstadisticasMedico | Control | Comprobar el médico y el periodo, y calcular las estadísticas |
| RegistroMedicos (CdU13) | Control | Saber si el DNI es de un médico |
| SolicitudPrueba, Cita, SolicitudSeguimiento | Entidad | Datos de los que salen las estadísticas |
| EstadisticasSolicitudesMedico | Entidad | Resultado: espera, recursos y adherencia |

**Modelo de análisis**
<img width="1728" height="502" alt="CdU21-analisis" src="https://github.com/user-attachments/assets/4e0bf6d0-72b1-48a3-9603-ff9d84253e2a" />


### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009).
- **Paquetes:** `estadisticas` (modelo, junto al del CdU36), `controlador`, `vista`.
- **API REST:** `GET /medicos/{dniMedico}/estadisticas?desde=AAAA-MM-DD&hasta=AAAA-MM-DD` → 200 / 400. Fechas opcionales.
- **Reutilización:** solicitudes (CdU12), citas (CdU25, CdU20), seguimientos y registro de médicos (CdU13). No guarda nada.
- **Fuentes de los diagramas:** `docs/diseno/CdU21/` (PlantUML).

**Modelo de diseño**
<img width="3979" height="789" alt="CdU21-diseno" src="https://github.com/user-attachments/assets/71420dcd-6250-4006-acda-fc46e404f7dc" />


**Diagrama de secuencia**
<img width="1990" height="881" alt="CdU21-secuencia" src="https://github.com/user-attachments/assets/348aef93-5106-413c-baea-fe8350ece022" />


### 4. Implementación
- **Servidor:** `estadisticas/` (`ServicioEstadisticasMedicoImpl`, `EstadisticasSolicitudesMedico`) y `controlador/` (`ControladorEstadisticasMedico`, `RutasEstadisticasMedico`).
- **Cliente:** `estadisticas/ClienteEstadisticasMedicoHttp`, `controlador/ControladorEstadisticasMedicoImpl`, `vista/VentanaEstadisticasMedico` (botón «CdU21 · Consultar estadísticas de mis solicitudes»).
- **Rama y PR:** `feature/CdU21-consultar-estadisticas-solicitudes` · PR #194 (issues #191, #192, #193)
- **Versión del módulo:** servidor `0.34.0-SNAPSHOT` · cliente `0.34.0-SNAPSHOT` (padre `0.2.0`)

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (pesada), conjetura de errores, each use, pairwise (PICT), cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU21-diseno-pruebas.md` y modelo PICT `CdU21-SM`.
- **Fallos:** corregido PF-1; ninguno pendiente.
- **Resultado:** `mvn verify` → BUILD SUCCESS · 131 tests nuevos (78 servidor, 53 cliente) · 0 fallos. Informe completo en «Informes de prueba».

---

## CdU32 – Generar informes operativos (RF-23)

**Responsable:** Alejandro · **Iteración:** 6 (construcción) · **Versión del módulo:** servidor 0.36.0-SNAPSHOT · cliente 0.36.0-SNAPSHOT (padre `0.2.0`) · **Prioridad:** 3 · **Rama:** `feature/CdU32-generar-informes` · **Issue:** #195 (#196 servidor, #197 cliente) · **Decisión:** D-029

El personal administrativo ve cómo funciona el servicio en un periodo: qué parte de las agendas se llena, cuánto esperan los pacientes desde que se les pide una prueba hasta su cita y cuántas citas se cancelan y por qué.

### 1. Requisitos
- **RF-23:** «El sistema debe permitir al personal administrativo generar informes operativos sobre ocupación de agendas, tiempos de espera y cancelaciones.»
- **Actor:** personal administrativo.
- **Precondiciones:** ninguna. El informe usa los datos que ya guardan:
  - el CdU12 (solicitudes);
  - el CdU25 (citas);
  - el CdU27 y el CdU4 (cancelaciones);
  - el CdU28 (agendas).
- **Flujo principal:**
  1. El administrativo abre «CdU32 · Generar informes operativos».
  2. Escribe las fechas desde y hasta (dd/mm/aaaa) y pulsa **Generar informe**.
  3. El cliente pide el informe (`GET /informes-operativos?desde=...&hasta=...`).
  4. El servidor valida el periodo y calcula la ocupación, los tiempos de espera y las cancelaciones.
  5. La ventana muestra el informe y un resumen.
- **Flujos alternativos:**
  - Falta una fecha o no es una fecha válida → la ventana avisa sin llamar al servidor.
  - La fecha desde es posterior a la fecha hasta, o el periodo pasa de 366 días → 400 con el mensaje.
  - Error interno → mensaje genérico, sin detalles.
  - No hay conexión → error de comunicación.
- **Postcondiciones:** no cambia ningún dato. El informe se puede volver a generar cuando se quiera.
- **Reglas (D-029):**
  - **Ocupación:**
    - Cada agenda se divide en huecos de 30 minutos.
    - Un hueco está ocupado si tiene una cita no cancelada dentro de la franja y en la misma sala.
    - El porcentaje nunca pasa del 100 %.
  - **Tiempo de espera:**
    - Se cuentan los días entre la solicitud y la cita.
    - Las citas sin fecha de solicitud se cuentan aparte.
    - Una espera negativa cuenta como 0.
  - **Cancelaciones:**
    - El porcentaje es de canceladas sobre el total de citas del periodo.
    - Los motivos se agrupan y se ordenan de más a menos veces.
  - Los porcentajes y la media llevan un decimal. Sin datos, valen 0.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaInformesOperativos | Interfaz (boundary) | Pedir las fechas y mostrar el informe |
| ControladorGenerarInforme (cliente) | Control | Comprobar que hay fechas, pedir el informe y darle formato |
| ControladorInformesOperativos (servidor) | Control | Traducir el resultado o los errores en un código HTTP y un mensaje |
| ServicioInformesOperativos | Control | Validar el periodo y calcular las tres partes |
| AgendaMedico, Cita, SolicitudPrueba, Cancelacion | Entidad | Datos que guardan otros casos de uso |
| InformeOperativo | Entidad | Resultado: ocupación, espera y cancelaciones |

**Modelo de análisis**

<img width="823" height="716" alt="CdU32-analisis" src="https://github.com/user-attachments/assets/b29b7b8b-1d58-4e54-b00e-1c3bb1412bd0" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009).
- **Paquetes:** `informeoperativo` (en el servidor y en el cliente), `controlador`, `vista`.
- **API REST:**
  - `GET /informes-operativos?desde=aaaa-mm-dd&hasta=aaaa-mm-dd` → **200** con el informe, **400** si las fechas no son válidas o **500** si hay un error interno.
  - Siempre responde `{"correcto", "mensaje", "informe"}`.
- **Reutilización:**
  - El servicio lee los repositorios de agendas, citas, solicitudes y cancelaciones.
  - `Servidor` comparte una única instancia de cada uno con el resto de casos de uso.
  - Se usa `AgendaMedico.contiene` (CdU28) para saber si una cita está dentro de una agenda.
- **Para el CdU38:** solo podrá generar informes quien tenga el permiso `GENERAR_INFORMES_OPERATIVOS` (D-024).

**Modelo de diseño**

<img width="2764" height="1007" alt="CdU32-diseno" src="https://github.com/user-attachments/assets/c6dd4292-73b1-4f3f-a0db-e84bff0fcf45" />

**Diagrama de secuencia**

<img width="2023" height="1085" alt="CdU32-secuencia" src="https://github.com/user-attachments/assets/dc601cc3-f0cc-408a-aea9-b2c05de5ae86" />

### 4. Implementación
- **Servidor:**
  - `informeoperativo/`: `InformeOperativo`, `OcupacionAgenda`, `TiempoEspera`, `MotivoCancelacion`, `ResultadoInformeOperativo`, `ServicioInformesOperativos`, `ServicioInformesOperativosImpl`, `DatosInformeInvalidosException`.
  - `controlador/`: `ControladorInformesOperativos`, `RutasInformesOperativos`.
- **Cliente:**
  - `informeoperativo/`: `ClienteInformesOperativos`, `ClienteInformesOperativosHttp`, `FormatoInformeOperativo` y los records del informe.
  - `controlador/`: `ControladorGenerarInforme`, `ControladorGenerarInformeImpl`.
  - `vista/`: `VistaInformesOperativos`, `VentanaInformesOperativos`, que se abre desde `AplicacionCliente`.
- **Rama y PR:** `feature/CdU32-generar-informes` · PR #201 · issues #195 (#196, #197)
- **Versión del módulo:** servidor 0.36.0-SNAPSHOT · cliente 0.36.0-SNAPSHOT

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite, each use, producto cartesiano, pairwise (comprobado con PICT), cobertura de decisiones, MC/DC y conjetura de errores.
- **Diseño de pruebas:** `docs/testing/CdU32-diseno-pruebas.md`, más el modelo PICT `CdU32-FI`.
- **Clases de prueba:**
  - Servidor: `ServicioInformesOperativosImplCdU32Test`, `ControladorInformesOperativosCdU32Test`, `RutasInformesOperativosTest` (integración).
  - Cliente: `ClienteInformesOperativosHttpCdU32Test`, `FormatoInformeOperativoCdU32Test`, `ControladorGenerarInformeImplCdU32Test`, `VentanaInformesOperativosCdU32Test`.
- **Fallos encontrados:** ninguno.
- **Resultado:** `mvn verify` → BUILD SUCCESS · 108 casos del CdU32 · cobertura de líneas: servidor 89 %, cliente 88 % (servicio y controladores del CdU32 al 100 %)
- **Informe completo:** página «Informes de prueba».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 3 | 4 | 5 | 6 | 5 | 23 |

Esfuerzo previsto: 23 horas. Coste: 460 €.

---


## CdU31 – Gestionar huecos de agenda (RF-22)

**Responsable:** Lucas · **Iteración:** 6 · **Fase:** Construcción · **Versión del módulo:** servidor 0.35.0-SNAPSHOT · cliente 0.35.0-SNAPSHOT · **Prioridad:** 4 · **Rama:** `feature/CU31-gestionar-huecos-agenda` · **PR:** #202 · **Issues:** #198 (#199 servidor, #200 cliente)

### Índice
1. Requisitos (descripción, actores, flujos).
2. Análisis.
3. Diseño (modelo de diseño y diagrama de secuencia).
4. Implementación.
5. Pruebas.
6. Esfuerzo.

### 1. Requisitos
- **RF-22:** «El sistema debe permitir al personal administrativo gestionar huecos de agenda.»
- **Descripción:** el administrativo consulta los huecos de la agenda de un médico para un día (definida en el CdU28). Cada hueco dura lo que una cita (30 min) y está libre, ocupado por una cita o bloqueado. Puede bloquear un hueco libre indicando un motivo (por ejemplo, mantenimiento de la sala) y desbloquearlo después. Mientras está bloqueado no se pueden asignar (CdU25) ni reprogramar (CdU26) citas en él (D-027).
- **Actor:** personal administrativo.
- **Precondiciones:** el médico tiene agenda ese día (CdU28).
- **Flujo principal (bloquear un hueco):**
  1. El administrativo abre «CdU31 · Gestionar huecos de agenda», escribe el DNI del médico y la fecha y pulsa «Consultar huecos».
  2. El cliente envía `GET /medicos/{dni}/agenda/{fecha}/huecos` y muestra la tabla de huecos con su estado.
  3. Selecciona un hueco libre, escribe el motivo y pulsa «Bloquear hueco».
  4. El cliente envía `POST /medicos/{dni}/agenda/{fecha}/huecos/{hora}/bloqueo` con `{"motivo"}`.
  5. El servidor comprueba los datos, que existe la agenda, que la hora es el inicio de un hueco y que el hueco está libre, y guarda el bloqueo.
  6. El cliente muestra la tabla actualizada y el mensaje «Hueco de las HH:mm bloqueado: motivo.».
- **Flujos alternativos:**
  - A1. Desbloquear: selecciona un hueco bloqueado y pulsa «Desbloquear hueco» (`DELETE`); el hueco vuelve a estar libre.
  - A2. Falta el DNI o la fecha, no hay hueco seleccionado, el hueco no está libre (al bloquear) o no está bloqueado (al desbloquear), o falta el motivo → el cliente avisa sin llamar al servidor.
  - A3. Datos incorrectos (día pasado, motivo de más de 200 caracteres, hora fuera de la agenda o que no empieza ningún hueco) → 400.
  - A4. El DNI no es de un médico → 403. El médico no tiene agenda ese día → 404.
  - A5. El hueco tiene una cita, ya está bloqueado o no estaba bloqueado → 409.
  - A6. Falla el servidor o no responde → mensaje de error sin detalles internos.
  - A7. (CdU25 y CdU26) Se intenta asignar o reprogramar una cita en un hueco bloqueado → se rechaza como hueco ocupado.
- **Postcondiciones:** el hueco queda bloqueado (o libre) y las citas no pueden caer en un hueco bloqueado.

| Elemento | Descripción |
|---|---|
| Actor principal | Personal administrativo |
| Precondiciones | El médico tiene agenda ese día (CdU28). |
| Postcondiciones | Hueco bloqueado con su motivo, o desbloqueado. |

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaGestionarHuecos | Interfaz (boundary) | Recoger el médico, la fecha, el hueco y el motivo, y mostrar la tabla de huecos |
| ControladorGestionarHuecos (cliente) | Control | Comprobar lo que falta, llamar al servidor y decidir qué muestra la vista |
| ControladorHuecosAgenda (servidor) | Control | Leer la fecha y la hora y traducir los errores en un código HTTP |
| ServicioHuecosAgenda | Control | Calcular los huecos y bloquear o desbloquear |
| Hueco | Entidad | Tramo de la agenda con su estado |
| BloqueoHueco | Entidad | Hueco bloqueado: médico, día, hora, sala y motivo |
| AgendaMedico (CdU28) | Entidad | Franja y sala del médico ese día |
| Cita (CdU25) | Entidad | Cita que ocupa un hueco |

**Modelo de análisis**

<img width="3313" alt="CdU31-analisis" src="https://github.com/user-attachments/assets/08bd3920-74fb-464c-8e92-808803b682fb" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009).
- **Paquetes:** `cita` (servidor y cliente), `controlador`, `vista`.
- **API REST:** `GET /medicos/{dniMedico}/agenda/{fecha}/huecos`, y `POST` y `DELETE /medicos/{dniMedico}/agenda/{fecha}/huecos/{hora}/bloqueo` → **200**, **400**, **403**, **404**, **409** o **500**, siempre con `{"correcto","mensaje","agenda","huecos"}` (como el CdU28).
- **Comunicación por interfaces:** `ServicioHuecosAgenda`, `BloqueoHuecoRepositorio`, `AgendaMedicoRepositorio`, `CitaRepositorio`, `ClienteHuecosAgenda`, `ControladorGestionarHuecos`, `VistaGestionarHuecos`.
- **Reutilización y decisiones (D-027):** la agenda del CdU28 (`AgendaMedicoRepositorio`, `AgendaMedico.contiene`, `AgendaNoEncontradaException`), las citas del CdU25 (`CitaRepositorio`, `Cita.DURACION`, `HuecoOcupadoException`) y los médicos del CdU13 (`RegistroMedicos`). Los huecos no se guardan: se calculan cada vez a partir de la agenda, las citas y los bloqueos, para que no se desincronicen.
- **PX-3 del CdU28:** `ServicioCitasImpl` (CdU25) y `ServicioReprogramacionCitasImpl` (CdU26) reciben el repositorio de bloqueos en un constructor nuevo y rechazan una cita que se solape con un hueco bloqueado. `HuecoBloqueadoException` hereda de `HuecoOcupadoException`, así que sus controladores no cambian.
- **Persistencia:** los bloqueos, en memoria (`BloqueoHuecoRepositorioEnMemoria`), como las agendas del CdU28. `Servidor.main` comparte las agendas entre el CdU28 y el CdU31, y los bloqueos entre el CdU31, el CdU25 y el CdU26.

**Modelo de diseño**

**Cliente**

<img width="1722" alt="CdU31-diseno-cliente" src="https://github.com/user-attachments/assets/2e736d11-ad6e-4ee9-94e9-6c0ae2776ec5" />

**Servidor**

<img width="2847" alt="CdU31-diseno-servidor" src="https://github.com/user-attachments/assets/6abbf2fa-2eb9-496c-8d9f-ba5df885dba3" />

**Diagrama de secuencia (bloquear un hueco)**

<img width="3609" alt="CdU31-secuencia" src="https://github.com/user-attachments/assets/9af29cf2-2016-4b97-8bea-276b21a81e3c" />

### 4. Implementación
- **Servidor:**
  - `cita/` (nuevo): `Hueco`, `EstadoHueco`, `HuecosAgenda`, `BloqueoHueco`, `BloqueoHuecoRepositorio`, `BloqueoHuecoRepositorioEnMemoria`, `ServicioHuecosAgenda`, `ServicioHuecosAgendaImpl`, `DatosBloqueoHueco`, `ResultadoHuecosAgenda` y las excepciones `DatosHuecoInvalidosException`, `HuecoYaBloqueadoException`, `HuecoNoBloqueadoException` y `HuecoBloqueadoException`.
  - `cita/` (modificado, PX-3): `ServicioCitasImpl` y `ServicioReprogramacionCitasImpl`.
  - `controlador/`: `ControladorHuecosAgenda`, `RutasHuecosAgenda`.
  - `Servidor`: registra las rutas y comparte agendas y bloqueos.
- **Cliente:**
  - `cita/`: `ClienteHuecosAgenda`, `ClienteHuecosAgendaHttp`, `Hueco`, `ResultadoHuecosAgenda`.
  - `controlador/`: `ControladorGestionarHuecos`, `ControladorGestionarHuecosImpl`.
  - `vista/`: `VistaGestionarHuecos`, `VentanaGestionarHuecos` (JavaFX), con el botón «CdU31 · Gestionar huecos de agenda» en `AplicacionCliente`.
- **Rama y PR:** `feature/CU31-gestionar-huecos-agenda` · PR #202 · decisión D-027.
- **Versión del módulo:** servidor 0.35.0-SNAPSHOT · cliente 0.35.0-SNAPSHOT
- **Datos de prueba:** médicos `00000001R` y `00000002W` del registro simulado; agenda 09:00-11:00 en SALA-1 (ficticios).

| Módulo | Elemento | Descripción |
|---|---|---|
| Servidor | Modelo | `ServicioHuecosAgendaImpl`, `Hueco` y `BloqueoHueco` |
| Servidor | Controlador | Traduce los errores en 400/403/404/409/500 |
| Servidor | Rutas | `GET .../huecos` · `POST` y `DELETE .../huecos/{hora}/bloqueo` |
| Servidor | PX-3 | El CdU25 y el CdU26 rechazan los huecos bloqueados |
| Servidor | Pruebas | T.4 y de integración de rutas |
| Cliente | Pantalla | Tabla de huecos, motivo y botones (JavaFX) |
| Cliente | Controlador | Comprueba lo que falta y muestra el resultado |
| Cliente | Cliente HTTP | Envía las tres peticiones |
| Cliente | Pruebas | Cliente HTTP, controlador y ventana |

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite y conjetura de errores, combinadas con each use y pairwise (generado con PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU31-diseno-pruebas.md`, más el modelo PICT `CdU31-SB` (semilla 3131).
- **Clases de prueba:**
  - Servidor: `ServicioHuecosAgendaImplCdU31Test`, `BloqueoHuecoCdU31Test`, `CitasEnHuecoBloqueadoCdU31Test` (PX-3), `ControladorHuecosAgendaCdU31Test` y la prueba de integración `RutasHuecosAgendaCdU31Test`.
  - Cliente: `ClienteHuecosAgendaHttpCdU31Test`, `ControladorGestionarHuecosImplCdU31Test`, `VentanaGestionarHuecosCdU31Test`.
- **Fallos:** ninguno nuevo. Se cierra el **PX-3** del CdU28. **Pendientes del equipo:** PX-4 (guardar agendas y bloqueos en MySQL) y PX-5 (qué pasa con los bloqueos al cerrar una agenda).
- **Cobertura:** servidor 83 % de instrucciones y 76 % de ramas (paquete `cita` 92 % y 88 %); cliente 87 % y 83 %.
- **Resultado:** `mvn clean verify` → BUILD SUCCESS · 209 casos del CdU31 (154 servidor, 55 cliente), 0 fallos.
- **Informe completo:** página «Informes de Prueba».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 3 | 4 | 5 | 6 | 5 | 23 |

Esfuerzo previsto: 23 horas. Coste: 460 €.

El desarrollo se hace en la rama `feature/CU31-gestionar-huecos-agenda`, creada desde `develop`, y entra por pull request con al menos una revisión aprobada.


---

## CdU33 – Configurar parámetros (RF-24)

**Responsable:** Roberto · **Iteración:** 6 (construcción) · **Versión del módulo:** servidor 0.36.0-SNAPSHOT · cliente 0.36.0-SNAPSHOT (padre `0.2.0`) · **Prioridad:** 4 · **Rama:** `feature/CdU33-Configurar-parametros` · **Issue:** #___ · **Decisión:** D-028

El administrador configura el horario de citación (apertura, cierre y duración de las citas) y el catálogo de tipos de prueba. Los casos de uso que usan esos valores (CdU12, CdU13, CdU26 y CdU28) leen siempre los configurados.

### 1. Requisitos
- **RF-24:** «El sistema debe permitir a los administradores configurar parámetros del sistema (tipos de prueba, protocolos, horarios, políticas de citación y prioridades).»
- **Actor:** administrador.
- **Precondiciones:** ninguna. Sin configuración guardada se usan los valores por defecto: 08:00-20:00, citas de 30 minutos y los 5 tipos de prueba.
- **Flujo principal (horario):**
  1. El administrador abre «CdU33 · Configurar parámetros» y la ventana carga los parámetros actuales (`GET /parametros`).
  2. Escribe la hora de apertura y la de cierre (hh:mm), elige la duración y pulsa «Guardar horario».
  3. El cliente envía `PUT /parametros/horario` con `{"horaApertura", "horaCierre", "duracionMinutos"}`.
  4. El servidor valida y guarda el horario; el cliente muestra la confirmación y recarga los parámetros.
- **Flujo principal (tipos de prueba):**
  1. Para dar de alta un tipo, escribe el nombre, marca si admite seguimiento y pulsa «Dar de alta» (`POST /parametros/tipos-prueba`).
  2. Para cambiar uno, lo selecciona en la tabla, marca si está disponible y si admite seguimiento y pulsa «Guardar tipo» (`PUT /parametros/tipos-prueba/{nombre}`).
  3. El servidor valida y guarda; el cliente muestra la confirmación y recarga.
- **Flujos alternativos:**
  - «Restablecer» (`DELETE /parametros/horario`) vuelve al horario por defecto.
  - Horas vacías o mal escritas, nombre vacío o de más de 100 caracteres, o ningún tipo seleccionado → el cliente avisa sin llamar al servidor.
  - Duración que no es 10, 15, 20, 30 o 60; horas con segundos; apertura no anterior al cierre; horas fuera de tramo → se rechaza con un mensaje (400).
  - Tipo de prueba repetido (sin distinguir mayúsculas, espacios ni tildes) → 400. Tipo que no existe → 404. Desactivar el último tipo disponible → 400.
  - Falla la base de datos → mensaje genérico, sin detalles internos (500).
  - No hay conexión o la respuesta no es válida → error de comunicación.
- **Postcondiciones:** desde ese momento usan los valores nuevos el CdU12 (tipos que se pueden solicitar), el CdU13 (tipos y seguimiento), el CdU26 (horario y duración al reprogramar) y el CdU28 (franjas de agenda). Las citas y agendas que ya existen no cambian.
- **Reglas de validación:** duración en {10, 15, 20, 30, 60}; apertura antes que cierre y las dos en tramos de la duración; el horario no cruza la medianoche; nombre obligatorio de 1 a 100 caracteres y sin repetir; siempre queda al menos un tipo disponible. Prioridades, protocolos y políticas de citación quedan fuera (D-028).

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaConfigurarParametros | Interfaz (boundary) | Mostrar el horario y el catálogo; recoger los cambios |
| ControladorConfigurarParametros (cliente) | Control | Validar lo que puede, enviar los cambios y recargar |
| ControladorConfiguracion (servidor) | Control | Recibir la petición y traducir el resultado o los errores en un mensaje |
| ServicioConfiguracion | Control | Validar y guardar el horario y los tipos; dar los valores al resto (`ParametrosSistema`) |
| HorarioCitacion / TipoPrueba | Entidad | Horario y duración; tipo de prueba con sus marcas |
| ParametrosRepositorio | Entidad | Guardar el horario y el catálogo |
| CdU12, CdU13, CdU26 y CdU28 | Control (otros CdU) | Leer los valores configurados |

**Modelo de análisis**

<img width="1568" height="716" alt="image" src="https://github.com/user-attachments/assets/9ee21982-5840-4334-acd6-81806261ebed" />
### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009). Persistencia en MySQL, o en memoria si no está definida `MYSQL_URL` (D-010).
- **Paquetes:** `configuracion` (nuevo, en servidor y cliente), `controlador`, `vista`.
- **API REST:**
  - `GET /parametros` → **200** con `{"correcto", "mensaje", "horario", "tiposPrueba"}`, **500** si falla la base de datos.
  - `PUT /parametros/horario` y `DELETE /parametros/horario` → **200**, **400** o **500**.
  - `POST /parametros/tipos-prueba` → **200**, **400** o **500**; `PUT /parametros/tipos-prueba/{nombre}` → **200**, **400**, **404** o **500**. Todas con `{"correcto", "mensaje"}`.
- **Comunicación por interfaces:** `ServicioConfiguracion`, `ParametrosSistema`, `ParametrosRepositorio`, `ClienteConfiguracion`, `ControladorConfigurarParametros`, `VistaConfigurarParametros`.
- **Decisiones (D-028):**
  - Los demás casos de uso reciben `ParametrosSistema`, una interfaz de solo lectura cuyo `POR_DEFECTO` son los valores de antes. Así sus constructores y sus tests de siempre siguen funcionando.
  - Un único catálogo de tipos de prueba para el CdU12 y el CdU13. `CatalogoTiposPruebaConfigurable` se lo da al CdU13 sin cambiar su código.
  - La duración tiene que dividir la hora, porque el CdU28 reparte las agendas en tramos de esa duración.
  - Los cambios no son retroactivos.
- **Integración:** `Servidor.main` crea una sola configuración y se la pasa al CdU12, al CdU13, al CdU26 y al CdU28.

**Modelo de diseño**

<img width="1092" height="1107" alt="image" src="https://github.com/user-attachments/assets/d1eec9cd-eacf-4d74-b327-b5bc81882bb5" />

**Diagrama de secuencia**

<img width="1046" height="1148" alt="image" src="https://github.com/user-attachments/assets/c7a7f5d8-635e-4fcf-9e25-92b904634621" />
### 4. Implementación
- **Servidor:**
  - `configuracion/`: `HorarioCitacion`, `TipoPrueba`, `ParametrosSistema`, `ParametrosRepositorio`, `ParametrosRepositorioEnMemoria`, `ParametrosRepositorioMySql`, `ServicioConfiguracion`, `ServicioConfiguracionImpl`, `CatalogoTiposPruebaConfigurable`, `DatosHorario`, `DatosTipoPrueba`, `ResultadoParametros`, `ResultadoConfiguracion`, `DatosParametrosInvalidosException`, `TipoPruebaNoEncontradoException`.
  - `controlador/`: `ControladorConfiguracion`, `RutasConfiguracion`.
  - Cambios en otros CdU: constructor con `ParametrosSistema` en `ServicioSolicitudesImpl` (CdU12), `ServicioReprogramacionCitasImpl` (CdU26) y `ServicioAgendaMedicoImpl` (CdU28); `AgendaMedico.contiene(cita, duracion)`; se quita el `TODO(CdU33)` de `Cita`.
  - `schema.sql`: tablas `parametro_horario` y `tipo_prueba` (con los 5 tipos por defecto).
- **Cliente:**
  - `configuracion/`: `ClienteConfiguracion`, `ClienteConfiguracionHttp`, `HorarioCitacion`, `TipoPrueba`, `DatosHorario`, `DatosTipoPrueba`, `ResultadoParametros`, `ResultadoConfiguracion`, `ErrorComunicacionException`.
  - `controlador/`: `ControladorConfigurarParametros`, `ControladorConfigurarParametrosImpl`.
  - `vista/`: `VistaConfigurarParametros`, `VentanaConfigurarParametros` (JavaFX), que se abre desde `AplicacionCliente` (botón «CdU33 · Configurar parámetros»).
- **Rama y PR:** `feature/CdU33-Configurar-parametros` · PR #___
- **Versión del módulo:** servidor 0.36.0-SNAPSHOT · cliente 0.36.0-SNAPSHOT
- **Datos de prueba:** horario 09:00-14:00 con citas de 60 minutos; tipo nuevo «Densitometría» (ficticios).

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite (variante pesada en la duración, 9/10/11 y 59/60/61, y en la longitud del nombre, 99/100/101; ligera en las horas) y conjetura de errores, combinadas con each use y pairwise (algoritmo IPO, modelos PICT). También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU33-diseno-pruebas.md`, más los modelos PICT `CdU33-SH`, `CdU33-SA`, `CdU33-SM`, `CdU33-CH`, `CdU33-CA`, `CdU33-CM` y `CdU33-VH`.
- **Clases de prueba:**
  - Servidor: `ServicioConfiguracionImplCdU33Test`, `ParametrosRepositorioEnMemoriaCdU33Test`, `ParametrosRepositorioMySqlCdU33Test`, `CatalogoTiposPruebaConfigurableCdU33Test`, `ParametrosSistemaCdU33Test`, `ParametrosConfiguradosCdU33Test` (CdU12, CdU13, CdU26 y CdU28 con la configuración), `ControladorConfiguracionCdU33Test` y `RutasConfiguracionTest` (integración).
  - Cliente: `ControladorConfigurarParametrosImplCdU33Test`, `ClienteConfiguracionHttpCdU33Test`, `VentanaConfigurarParametrosCdU33Test`.
- **Fallos encontrados:** PX-1 (los nombres se comparaban sin quitar las tildes) y PX-2 (con la tabla vacía, los tipos por defecto desaparecían al dar de alta el primero), corregidos. PX-3 (nombres con «/») descartado: no era un fallo.
- **Cobertura:** servicio y controladores 100 % de líneas y ramas; cliente HTTP 94 % / 100 %; ventana 90 % / 93 % (sin los diálogos).
- **Resultado:** `mvn verify` → BUILD SUCCESS · servidor 3.861 tests (17 omitidos, de otros casos de uso) · cliente 2.840 tests · 509 tests del CdU33.
- **Informe completo:** página «Informes de pruebas».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 3 | 4 | 6 | 5 | 20 |

Esfuerzo previsto: 20 horas. Coste: 400 €.


| Caso de uso | Responsable |
|---|---|
| CdU39 – Guardar informe local | Roberto |
---

## CdU39 · Guardar informe local

### 1. Requisitos
- **Requisito:** RF-11 (los médicos crean informes). Implementa la alternativa A5 del CdU16: sin conexión con el servidor, el informe se guarda en local.
- **Actor:** médico.
- **Precondiciones:** el cliente está abierto. No hace falta conexión con el servidor.
- **Flujo principal:**
  1. El médico abre «CdU39 · Guardar informe local».
  2. Rellena el informe con los mismos campos que en el CdU16 (los antecedentes y el historial se escriben a mano).
  3. Pulsa «Guardar en fichero…».
  4. El sistema comprueba los campos obligatorios y la fecha.
  5. El sistema abre el diálogo de guardado con el nombre `informe-local-<fecha>.json`.
  6. El médico elige la ruta.
  7. El sistema escribe el fichero y muestra «Informe guardado en <ruta>». El formulario se limpia.
- **Flujos alternativos:**
  - A1. Falta algún campo obligatorio: se indica cuáles y no se abre el diálogo.
  - A2. Fecha mal escrita o que no existe (por ejemplo `31/04/2026`): se avisa y se conserva lo escrito.
  - A3. El médico cancela el diálogo: no se escribe nada y no hay mensaje.
  - A4. El fichero ya existe: el diálogo del sistema pide confirmación y, si se acepta, se reemplaza.
  - A5. No se puede escribir (sin permisos, carpeta que no existe, el destino es una carpeta o la ruta no es válida): error con la ruta y el motivo. El formulario se conserva y el fichero anterior, si existía, queda intacto.
- **Postcondiciones:** existe un fichero JSON con el informe en la ruta elegida. El informe no queda archivado en el historial clínico.
- **Reglas de validación:**
  - dniMedico, dniPaciente, especialidad, consultaActual, diagnostico y fecha: obligatorios y no vacíos (se recortan los espacios).
  - fecha: `dd/mm/aaaa` y una fecha que exista.
  - motivoConsulta, pruebas, tratamiento, anamnesis, antecedentes e historialEspecialidad son opcionales. `alta` siempre es false.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaGuardarInformeLocal | Interfaz (boundary) | Recoger los datos del informe, pedir la ruta y mostrar el resultado |
| ControladorGuardarInformeLocal | Control | Validar y normalizar los datos, pedir el destino y decidir qué mensaje se muestra |
| AlmacenInformesLocal | Entidad | Guardar el informe en un fichero del equipo del médico |
| Informe (DatosCreacionInforme) | Entidad | Datos del informe médico (los mismos que en el CdU16) |
| FicheroJson | Entidad | Fichero del informe en el disco del médico |

**Modelo de análisis**

<img width="1568" height="777" alt="image" src="https://github.com/user-attachments/assets/784d0118-5a52-42f4-849c-a1d2680adc58" />

### 3. Diseño
- **Arquitectura:** solo cliente, con MVC (D-007) y JavaFX (D-008). No hay API REST ni cambios en el servidor ni en `schema.sql` (D-028). El almacén ocupa el sitio que en otros casos de uso tiene el cliente HTTP.
- **Paquetes:** informe (`AlmacenInformesLocal`, `AlmacenInformesLocalJson`, `ErrorGuardadoLocalException`), controlador y vista.
- **Formato del fichero:** JSON en UTF-8 con la estructura de `DatosCreacionInforme` y fechas `aaaa-mm-dd`, el mismo cuerpo que espera `POST /informes`. Se escribe en un temporal de la misma carpeta y después se mueve sobre el destino.
- **Comunicación por interfaces:** VistaGuardarInformeLocal, ControladorGuardarInformeLocal y AlmacenInformesLocal. Las implementaciones se inyectan por constructor. El selector de ficheros de la ventana se puede sustituir para probarla sin abrir el diálogo.

**Modelo de diseño**

<img width="1141" height="1064" alt="image" src="https://github.com/user-attachments/assets/915238f4-30f6-45d3-9d98-47cd24d3e86a" />
**Diagrama de secuencia**

<img width="1176" height="1027" alt="image" src="https://github.com/user-attachments/assets/3a839fd4-2f91-4398-bb95-9d0d983634e9" />
### 4. Implementación
- **Rama:** `feature/CdU39-Guardar-informe-local`.
- **Versión:** cliente `0.36.0-SNAPSHOT` (padre `0.2.0`, D-017). El servidor no cambia.
- **Clases nuevas (cliente):** `AlmacenInformesLocal`, `AlmacenInformesLocalJson`, `ErrorGuardadoLocalException`, `ControladorGuardarInformeLocal`, `ControladorGuardarInformeLocalImpl`, `VistaGuardarInformeLocal` y `VentanaGuardarInformeLocal`.
- **Cambios en código existente:** botón «CdU39 · Guardar informe local» en `AplicacionCliente`.
- **Decisión:** D-028.

### 5. Pruebas
- **Diseño:** `docs/testing/CdU39-diseno-pruebas.md` (T.4: clases de equivalencia, valores límite, conjetura de errores, each use, pairwise con PICT, decisiones y MC/DC).
- **Resultado:** 180 tests del CdU39, todos pasan. Se encontraron y corrigieron PX-8 a PX-11. Detalle en [Informes de pruebas](Informes-de-pruebas).





# Iteración 7

| Caso de uso | Responsable |
|---|---|
| CdU37 - Registrar admisión | Lucas |
| CdU38 - Iniciar sesión | David |
| CdU40 - Guardar imagen local | Alejandro |




## CdU37 – Registrar admisión (RF-27)

**Responsable:** Lucas · **Iteración:** 7 · **Fase:** Construcción · **Versión del módulo:** servidor 0.37.0-SNAPSHOT · cliente 0.37.0-SNAPSHOT · **Prioridad:** 4 · **Rama:** `feature/CU37-registrar-admision` · **PR:** #210 · **Issues:** #207 (#208 servidor, #209 cliente)

### Índice
1. Requisitos (descripción, actores, flujos).
2. Análisis.
3. Diseño (modelo de diseño y diagrama de secuencia).
4. Implementación.
5. Pruebas.
6. Esfuerzo.

### 1. Requisitos
- **RF-27:** «El sistema debe integrarse con otros sistemas hospitalarios (SSO, HCE, admisión, RIS/PACS).» Este caso de uso cubre la parte de **admisión**.
- **Descripción:** cuando el paciente llega al servicio para hacerse la prueba, el administrativo registra su admisión con el código de la cita y el DNI. El sistema lo comunica al sistema de admisión del hospital, que devuelve un número de episodio, y guarda la admisión. También se pueden consultar las admisiones de un día (D-030).
- **Actor:** personal administrativo. **Actor secundario:** sistema de admisión del hospital.
- **Precondiciones:** el paciente está dado de alta (CdU22) y tiene una cita para hoy ASIGNADA o CONFIRMADA (CdU25, CdU2).
- **Flujo principal:**
  1. El administrativo abre «CdU37 · Registrar admisión», escribe el código de la cita y el DNI del paciente y pulsa «Registrar admisión».
  2. El cliente envía `POST /admisiones` con `{"idCita","dniPaciente"}`.
  3. El servidor comprueba los datos, que el paciente existe, que la cita es suya, que está ASIGNADA o CONFIRMADA, que es de hoy y que no tiene ya admisión.
  4. El servidor envía la admisión al sistema de admisión del hospital, que devuelve el número de episodio, y la guarda.
  5. El cliente muestra «Admisión registrada: ... Número de episodio: ...», vacía los campos y actualiza la tabla con las admisiones de hoy.
- **Flujos alternativos:**
  - A1. Consultar: el administrativo escribe una fecha (por defecto hoy) y pulsa «Consultar admisiones» (`GET /admisiones?fecha=`); se muestran ordenadas por la hora de la cita.
  - A2. Falta la cita o el DNI, o la fecha no es válida → el cliente avisa sin llamar al servidor.
  - A3. El paciente no está dado de alta, o la cita no existe o es de otro paciente → 404.
  - A4. La cita no es de hoy, está CANCELADA o REALIZADA, o ya tiene admisión → 409.
  - A5. El sistema de admisión no responde → 503 y no se guarda nada.
  - A6. Falla el servidor o no responde → mensaje de error sin detalles internos.
- **Postcondiciones:** la admisión queda guardada con su número de episodio. La cita no cambia de estado.

| Elemento | Descripción |
|---|---|
| Actor principal | Personal administrativo |
| Actor secundario | Sistema de admisión del hospital |
| Precondiciones | Paciente dado de alta con una cita de hoy ASIGNADA o CONFIRMADA. |
| Postcondiciones | Admisión guardada con su número de episodio. |

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaRegistrarAdmision | Interfaz (boundary) | Recoger la cita, el DNI y la fecha y mostrar la tabla de admisiones |
| ControladorRegistrarAdmision (cliente) | Control | Comprobar lo que falta, llamar al servidor y decidir qué muestra la vista |
| ControladorAdmisiones (servidor) | Control | Leer la petición y traducir los errores en un código HTTP |
| ServicioAdmision | Control | Comprobar paciente, cita y estado y registrar la admisión |
| SistemaAdmision | Interfaz (boundary) | Comunicar la admisión al sistema del hospital |
| Admision | Entidad | Cita, paciente, prueba, sala, horas y número de episodio |
| Cita (CdU25) y Paciente (CdU22) | Entidad | Datos reutilizados |

**Modelo de análisis**

<img width="519" alt="CdU37-analisis" src="https://github.com/user-attachments/assets/ec9119ce-5d9c-48e2-a97e-b78f03c8b69f" />

### 3. Diseño
- **Arquitectura:** cliente-servidor con MVC en el cliente (D-007). Interfaz gráfica JavaFX (D-008). API REST con Javalin y JSON con Jackson (D-009).
- **Paquetes:** `admision` (servidor y cliente, nuevo), `sistemasexternos` (servidor), `controlador`, `vista`.
- **API REST:** `POST /admisiones` y `GET /admisiones?fecha=aaaa-mm-dd` → **200**, **400**, **404**, **409**, **503** o **500**, siempre con `{"correcto","mensaje","admision","admisiones"}`.
- **Comunicación por interfaces:** `ServicioAdmision`, `AdmisionRepositorio`, `SistemaAdmision`, `CitaRepositorio`, `PacienteRepositorio`, `ClienteAdmisiones`, `ControladorRegistrarAdmision`, `VistaRegistrarAdmision`.
- **Reutilización y decisiones (D-030):** los pacientes del CdU22, las citas del CdU25 (`CitaRepositorio`, `EstadoCita`, `CitaNoEncontradaException`), la regla de privacidad del CdU2, CdU4 y CdU8, el paquete `sistemasexternos` (junto a `HistorialClinico`) y el patrón del PACS simulado del CdU17. En el cliente, `cita.ErrorComunicacionException`. La admisión no cambia el estado de la cita, así que el CdU20 no se ve afectado.
- **Persistencia:** en memoria (`AdmisionRepositorioEnMemoria`), como las agendas del CdU28 y los bloqueos del CdU31. `guardarSiNoExiste` comprueba y guarda a la vez.

**Modelo de diseño**

**Cliente**

<img width="1425" alt="CdU37-diseno-cliente" src="https://github.com/user-attachments/assets/443dd779-1e36-4559-8b42-1bb1d52d926b" />

**Servidor**

<img width="3425" alt="CdU37-diseno-servidor" src="https://github.com/user-attachments/assets/6a3515b3-d50a-41d8-a792-b3aef69dd44a" />

**Diagrama de secuencia (registrar admisión)**

<img width="2044" alt="CdU37-secuencia" src="https://github.com/user-attachments/assets/86f00d2f-71d6-4df7-bbe6-f211a332172e" />

### 4. Implementación
- **Servidor:**
  - `admision/` (nuevo): `Admision`, `DatosAdmision`, `ResultadoAdmision`, `AdmisionRepositorio`, `AdmisionRepositorioEnMemoria`, `ServicioAdmision`, `ServicioAdmisionImpl` y las excepciones `DatosAdmisionInvalidosException`, `CitaNoAdmisibleException`, `AdmisionYaRegistradaException` y `SistemaAdmisionNoDisponibleException`.
  - `sistemasexternos/`: `SistemaAdmision`, `SistemaAdmisionSimulado`.
  - `controlador/`: `ControladorAdmisiones`, `RutasAdmisiones`.
  - `Servidor`: registra las rutas con los mismos pacientes y citas que el resto.
- **Cliente:**
  - `admision/`: `Admision`, `ResultadoAdmision`, `ClienteAdmisiones`, `ClienteAdmisionesHttp`.
  - `controlador/`: `ControladorRegistrarAdmision`, `ControladorRegistrarAdmisionImpl`.
  - `vista/`: `VistaRegistrarAdmision`, `VentanaRegistrarAdmision` (JavaFX), con el botón «CdU37 · Registrar admisión» en `AplicacionCliente`.
- **Rama y PR:** `feature/CU37-registrar-admision` · PR #210 · decisión D-030.
- **Versión del módulo:** servidor 0.37.0-SNAPSHOT · cliente 0.37.0-SNAPSHOT
- **Datos de prueba:** pacientes `12345678Z` y `11111111H`, cita `CITA-1` (ficticios).

| Módulo | Elemento | Descripción |
|---|---|---|
| Servidor | Modelo | `ServicioAdmisionImpl`, `Admision` y su repositorio |
| Servidor | Sistema externo | `SistemaAdmision` y `SistemaAdmisionSimulado` |
| Servidor | Controlador | Traduce los errores en 400/404/409/503/500 |
| Servidor | Rutas | `POST /admisiones` · `GET /admisiones?fecha=` |
| Servidor | Pruebas | T.4 y de integración de rutas |
| Cliente | Pantalla | Cita, DNI, fecha, tabla de admisiones y botones (JavaFX) |
| Cliente | Controlador | Comprueba lo que falta y muestra el resultado |
| Cliente | Cliente HTTP | Envía las dos peticiones |
| Cliente | Pruebas | Cliente HTTP, controlador y ventana |

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite y conjetura de errores, combinadas con each use y pairwise. También cobertura de decisiones y MC/DC.
- **Diseño de pruebas:** `docs/testing/CdU37-diseno-pruebas.md`, más el modelo pairwise `CdU37-SA` (semilla 3737).
- **Clases de prueba:**
  - Servidor: `ServicioAdmisionImplCdU37Test`, `AdmisionRepositorioEnMemoriaCdU37Test`, `SistemaAdmisionSimuladoCdU37Test`, `ControladorAdmisionesCdU37Test` y la prueba de integración `RutasAdmisionesCdU37Test`.
  - Cliente: `ClienteAdmisionesHttpCdU37Test`, `ControladorRegistrarAdmisionImplCdU37Test`, `VentanaRegistrarAdmisionCdU37Test`.
- **Fallos:** ninguno. **Pendientes del equipo:** PX-1 (guardar las admisiones en MySQL), PX-2 y PX-3 (anular en el sistema real un aviso repetido o no guardado).
- **Cobertura:** servidor 85 % de instrucciones y 78 % de ramas (paquete `admision` 99 % y 96 %); cliente 87 % y 84 % (paquete `admision` 96 % y 100 %).
- **Resultado:** `mvn clean verify` → BUILD SUCCESS · 156 casos del CdU37 (109 servidor, 47 cliente), 0 fallos.
- **Informe completo:** página «Informes de Prueba».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 2 | 2 | 4 | 4 | 14 |

Esfuerzo previsto: 14 horas. Coste: 280 €.

El desarrollo se hace en la rama `feature/CU37-registrar-admision`, creada desde `develop`, y entra por pull request con al menos una revisión aprobada.

----
# CdU38 – Iniciar sesión (`RF-27`)

**Responsable:** David Utrilla · **Iteración:** 7 · **Versión del módulo:** *0.38.1-SNAPSHOT* · **Prioridad:** *4* · **Rama:** `bugfix/CdU38-revision-autorizacion` · **PR inicial:** `#211` · **PR correctiva:** *214* · **Issues:** *210,211,212,213*

## Índice
1. [Requisitos (descripción, actores, flujos)](#1-requisitos)
2. [Análisis](#2-análisis)
3. [Diseño (modelo de diseño y diagrama de secuencia)](#3-diseño)
4. [Implementación](#4-implementación)
5. [Pruebas](#5-pruebas)
6. [Esfuerzo](#6-esfuerzo)

---

## 1. Requisitos

* **RF-27:** El sistema debe integrarse con otros sistemas hospitalarios (SSO, HCE, admisión, RIS/PACS). Este caso de uso aborda la autenticación de usuarios mediante cuentas propias del sistema y la gestión de sus sesiones.
* **Descripción:** El usuario introduce sus credenciales para iniciar sesión. El servidor comprueba la cuenta y la contraseña, crea una sesión autenticada y devuelve la información del usuario, su rol y sus permisos. La sesión permite identificar al usuario en las siguientes peticiones y aplicar las restricciones de acceso correspondientes.
* **Actor principal:** Usuario del sistema (paciente, médico, personal administrativo o administrador).
* **Precondiciones:** El usuario dispone de una cuenta registrada y activa en el sistema.

### Flujo principal
1. El usuario abre la pantalla de inicio de sesión.
2. Introduce sus credenciales y solicita iniciar sesión.
3. El cliente envía la petición de autenticación al servidor.
4. El servidor busca la cuenta y verifica la contraseña mediante el mecanismo de hash `PBKDF2`.
5. Si las credenciales son correctas, el servidor crea una sesión y devuelve los datos del usuario, su rol y los permisos asociados.
6. El cliente conserva la cookie de sesión y actualiza la interfaz para mostrar las opciones permitidas al usuario.
7. Las peticiones posteriores utilizan la sesión para identificar al usuario y comprobar sus permisos.

### Flujos alternativos
* **A1. Falta el usuario o la contraseña:** el cliente informa de que deben introducirse ambos datos.
* **A2. Las credenciales son incorrectas o la cuenta no puede autenticarse:** se rechaza el inicio de sesión.
* **A3. No existe una sesión válida o ha caducado:** el servidor rechaza el acceso a los recursos protegidos.
* **A4. El usuario intenta acceder a una funcionalidad sin permiso:** el servidor deniega la operación.
* **A5. El usuario cierra sesión:** se invalida la sesión y las siguientes peticiones dejan de estar autenticadas.
* **A6. Se produce un error de comunicación con el servidor:** el cliente muestra un mensaje de error sin exponer detalles internos.

### Postcondiciones y resumen
* **Postcondiciones:** Si la autenticación tiene éxito, existe una sesión válida asociada al usuario. Si se cierra sesión o esta caduca, deja de ser válida.

| Elemento | Descripción |
| :--- | :--- |
| **Actor principal** | Usuario del sistema |
| **Actores secundarios** | Servicio de autenticación y gestión de roles y permisos |
| **Precondiciones** | El usuario dispone de una cuenta registrada y activa. |
| **Postcondiciones** | Sesión autenticada creada o sesión existente invalidada al cerrar sesión. |

---

## 2. Análisis

| Clase de análisis | Tipo | Responsabilidad |
| :--- | :--- | :--- |
| `VentanaIniciarSesion` | Interfaz (*boundary*) | Recoger las credenciales y mostrar el resultado de la autenticación. |
| `ControladorIniciarSesion` | Control | Validar los datos introducidos, solicitar la autenticación y actualizar la vista. |
| `ClienteAutenticacionHttp` | Control | Comunicar el cliente con el servicio de autenticación mediante HTTP. |
| `RutasAutenticacion` | Control | Recibir las peticiones de autenticación, consultar la identidad y gestionar la sesión. |
| `ServicioAutenticacion` | Control | Comprobar las credenciales y realizar la autenticación. |
| `GestorSesiones` | Control | Crear, consultar y invalidar sesiones y controlar su caducidad. |
| `ServicioRoles` | Control | Consultar los roles y permisos asociados al usuario. |
| `CuentaUsuario` | Entidad | Representar la cuenta y sus datos de autenticación. |
| `IdentidadAutenticada` | Entidad | Representar la identidad asociada a una sesión válida. |
| `Rol` y `Permiso` | Entidad | Representar los roles y permisos disponibles en el sistema. |

### Modelo de análisis
<img width="1305" height="332" alt="image" src="https://github.com/user-attachments/assets/3f48de0e-8a09-450f-b526-5feb6778798d" />


---

## 3. Diseño

* **Arquitectura:** Cliente-servidor con MVC en el cliente (`D-007`). Interfaz gráfica JavaFX (`D-008`). API REST con Javalin y JSON con Jackson (`D-009`).
* **Paquetes:** `autenticacion`, `controlador`, `vista` y los paquetes existentes de usuarios, roles y permisos.
* **Autenticación:** El servidor comprueba las credenciales de la cuenta y verifica la contraseña mediante `PBKDF2`. No se almacenan contraseñas en texto plano.
* **Sesiones:** `GestorSesiones` administra las sesiones en memoria. La sesión se identifica mediante una cookie enviada por el cliente en las peticiones posteriores. La caducidad se controla mediante un reloj (`Clock`).
* **Autorización:** La identidad autenticada se obtiene de la sesión, y los permisos se consultan mediante el servicio de roles del CdU34. Las rutas protegidas comprueban la identidad y los permisos antes de ejecutar las operaciones.
* **Auditoría:** La identidad de la sesión se integra con el mecanismo de auditoría del CdU35, evitando utilizar datos de identidad proporcionados libremente por el cliente.
* **Integración con otros casos de uso:** El inicio de sesión permite aplicar permisos a las funcionalidades existentes. Se incorporan también las asociaciones de permisos de CdU32 (`GENERAR_INFORMES_OPERATIVOS`) y CdU37 (`GESTIONAR_PACIENTES`).
* **Seguridad de recursos:** En las operaciones de confirmación, cancelación y cambio de citas, el servidor utiliza el DNI funcional de la sesión para los pacientes. Si el DNI recibido en la petición no coincide con el de la sesión, se rechaza la operación con `HTTP 403`.

### Modelo de diseño
* **Cliente:**
  
<img width="1372" height="847" alt="image" src="https://github.com/user-attachments/assets/1db0b2fc-6f72-43b1-accc-cafa7a4a4fbd" />

* **Servidor:**
  Demasiado grande para incluirlo.


---

## 4. Implementación

### Servidor
* `autenticacion/`: implementación de las cuentas, credenciales, autenticación, identidad autenticada y gestión de sesiones.
* `GestorSesiones`: creación, consulta e invalidación de sesiones. Se incorpora la inyección de `Clock` para poder probar de forma determinista la caducidad de las sesiones.
* `controlador/`: rutas y controladores encargados de recibir las peticiones de autenticación y aplicar la identidad y los permisos.
* Integración con `ServicioRoles` del CdU34 para consultar los permisos actuales del usuario.
* Integración con el proveedor de identidad de auditoría del CdU35.
* Adaptación de las rutas de confirmación, cancelación y cambio de citas para utilizar la identidad autenticada de la sesión cuando el actor es un paciente.
* Persistencia de cuentas mediante MySQL. La configuración de la base de datos debe aplicar el esquema correspondiente (`schema.sql`).

### Cliente
* `autenticacion/`: comunicación con el servicio de autenticación y gestión de la información de sesión recibida.
* `AplicacionCliente`: integración del inicio de sesión con la aplicación y adaptación de las opciones del menú según los permisos del usuario.
* Asociación de CdU32 con `GENERAR_INFORMES_OPERATIVOS` y de CdU37 con `GESTIONAR_PACIENTES`.
* Gestión de la cookie de sesión en las peticiones HTTP posteriores.

### Trazabilidad técnica
* **Rama y PR inicial:** `feature/CdU38-iniciar-sesion` · `PR #211`
* **Rama de correcciones:** `fix/CdU38-revision-autorizacion`
* **Último commit de correcciones conocido:** `874a07a` (*Corrige autorización de citas e integra permisos CdU38*)
* **Decisiones relacionadas:** `D-007`, `D-008`, `D-009`, `D-024`, `D-025` y `D-031`

| Módulo | Elemento | Descripción |
| :--- | :--- | :--- |
| Servidor | Autenticación | Comprobación de credenciales y autenticación de cuentas |
| Servidor | Contraseñas | Verificación mediante `PBKDF2` |
| Servidor | Sesiones | Creación, consulta, caducidad e invalidación de sesiones |
| Servidor | Identidad | Obtención de la identidad autenticada desde la sesión |
| Servidor | Autorización | Comprobación de roles y permisos |
| Servidor | Integración | Conexión con los servicios de roles y auditoría |
| Servidor | Rutas | Operaciones de inicio y cierre de sesión y protección de recursos |
| Cliente | Interfaz | Pantalla de inicio de sesión |
| Cliente | Controlador | Gestión del proceso de autenticación y actualización de la interfaz |
| Cliente | Cliente HTTP | Envío de credenciales y conservación de la sesión |
| Cliente | Menú | Adaptación de las funcionalidades visibles según los permisos |

---

## 5. Pruebas

* **Técnicas:** Pruebas unitarias, pruebas de integración HTTP y pruebas de autorización y seguridad. Se comprueban credenciales válidas e inválidas, gestión de sesiones, caducidad, cierre de sesión, permisos y propiedad de los recursos.
* **Clases de prueba:**
  * **Servidor:** `AutenticacionCdU38Test`, para autenticación, credenciales, sesiones, aislamiento, invalidación y caducidad.
  * **Servidor:** `PropiedadCitasCdU38Test`, para comprobar la autorización de operaciones de confirmación, cancelación y cambio de citas, incluyendo intentos de suplantación.
  * **Cliente:** `AplicacionClientePermisosTest`, para comprobar la asociación de permisos de CdU32 y CdU37.
* **Fallos detectados y corregidos:**
  * **`CDU38-001` – Autorización de citas:** Algunas rutas utilizaban el DNI recibido en la petición sin garantizar que coincidiera con el DNI de la identidad autenticada. Se corrigió utilizando la identidad de la sesión y rechazando con `HTTP 403` los intentos de suplantación.
  * **`CDU38-002` – Integración de permisos:** Faltaban las asociaciones de permisos de CdU32 y CdU37 en el menú del cliente. Se añadieron las asociaciones correspondientes.
* **Cobertura:** Se debe consignar la cobertura global definitiva de servidor y cliente obtenida en la última ejecución de JaCoCo. No debe confundirse con la cobertura específica de las clases de CdU38.
* **Resultado:** La ejecución comunicada de `mvn clean verify` terminó con `BUILD SUCCESS`. En la validación anterior a los últimos cambios de versión de los POM se obtuvieron `4.277` pruebas en servidor y `3.042` en cliente, sin fallos ni errores y con `17` pruebas omitidas en servidor. Estas cifras deben actualizarse si la última ejecución presenta resultados diferentes.
* **Informe completo:** Página *«Informes de Prueba»*.

### Limitaciones conocidas
* Las sesiones se mantienen en memoria y se pierden al reiniciar el servidor.
* No se ha acreditado mediante estas pruebas la integración con una base de datos MySQL real desplegada.
* No se ha realizado una validación visual completa de todos los flujos JavaFX.
* La cobertura de las pruebas no demuestra por sí sola que todas las combinaciones de roles y permisos estén verificadas.

---

## 6. Esfuerzo

| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
| 2 | 2 | 3 | 4 | 3 | 14 |


> El desarrollo inicial se realizó en la rama `feature/CdU38-iniciar-sesion`, mediante la PR `#211`. Las correcciones posteriores de autorización e integración de permisos se realizaron en `bugfix/CdU38-revision-autorizacion`, manteniendo la separación entre la funcionalidad inicial y las correcciones detectadas durante la revisión.

---

## CdU40 – Guardar imagen local

**Responsable:** Alejandro · **Iteración:** 7 (construcción) · **Versión del módulo:** cliente 0.39.0-SNAPSHOT (servidor sin cambios, padre `0.2.0`) · **Prioridad:** 4 · **Rama:** `feature/CdU40-guardar-imagen-local` · **Issue:** #215 (#216 cliente) · **Decisión:** D-032

Si el médico no puede conectar con el servidor mientras crea una imagen (CdU17), la guarda en un fichero de su equipo para no perderla. Es el equivalente para imágenes del CdU39 (Guardar informe local).

### 1. Requisitos
- **Origen:** el CdU17 (Crear imagen) cuando no hay conexión con el servidor, y RF-11 (como el CdU39).
- **Actor:** médico.
- **Precondiciones:** el médico ha iniciado sesión (CdU38) con el permiso «Crear informes e imágenes».
- **Flujo principal:**
  1. El médico abre «CdU40 · Guardar imagen local».
  2. Rellena el informe, el DNI del paciente, el médico y el tipo de prueba, y elige la imagen.
  3. Pulsa **Guardar en fichero...**.
  4. El cliente comprueba los datos con las reglas del CdU17.
  5. Se abre el diálogo de guardado con el nombre `imagen-local-<fecha>.json`. El médico elige dónde guardarlo.
  6. El cliente escribe el fichero y muestra la ruta en la que lo ha guardado.
- **Flujos alternativos:**
  - Falta un campo, el DNI no es válido, la imagen está vacía, no se puede leer o no es .dcm/.png/.jpg/.jpeg → aviso, sin abrir el diálogo.
  - El médico cancela el diálogo → no se guarda nada.
  - No se puede escribir (carpeta inexistente, sin permiso, la ruta es una carpeta) → aviso con el motivo. El formulario se conserva para probar en otra ruta.
- **Postcondiciones:** queda un fichero `.json` con todos los datos de la imagen, que se podrá enviar al servidor más adelante. No cambia nada en el servidor.
- **Reglas (D-032):**
  - Las mismas validaciones que el CdU17.
  - El JSON tiene la estructura de `DatosImagen`, con la imagen en Base64.
  - El nombre propuesto no lleva datos personales (RGPD).
  - Se escribe en un temporal y luego se mueve, para no dejar a medias un fichero anterior.

### 2. Análisis
| Clase de análisis | Tipo | Responsabilidad |
|---|---|---|
| VentanaGuardarImagenLocal | Interfaz (boundary) | Recoger los datos y la imagen, y pedir la ruta del fichero |
| ControladorGuardarImagenLocal | Control | Validar con las reglas del CdU17 y pedir que se guarde |
| AlmacenImagenesLocal | Entidad | Escribir la imagen en un fichero del equipo |
| DatosImagen (CdU17) | Entidad | Datos de la imagen |

**Modelo de análisis**

<img width="456" height="639" alt="CdU40-analisis" src="https://github.com/user-attachments/assets/5f7fceb3-96ee-4570-b2f9-d22bac129b6c" />

### 3. Diseño
- **Arquitectura:** MVC en el cliente (D-007), interfaz gráfica JavaFX (D-008). No hay rutas REST ni cambios en el servidor.
- **Paquetes:** `informe` (almacén, junto a `DatosImagen` del CdU17), `controlador`, `vista`.
- **Formato del fichero:** JSON en UTF-8 con la estructura de `DatosImagen`. Así se puede enviar tal cual a `POST /imagenes` del CdU17.
- **Escritura segura:** se escribe en un temporal de la misma carpeta y se mueve encima del destino.
- **Permiso:** el botón del menú pide `CREAR_INFORMES_E_IMAGENES`, como el CdU17 (D-024, CdU38).

**Modelo de diseño**

<img width="1309" height="445" alt="CdU40-diseno" src="https://github.com/user-attachments/assets/c8a09007-4597-4964-9f35-863ce2c36002" />

**Diagrama de secuencia**

<img width="1223" height="823" alt="CdU40-secuencia" src="https://github.com/user-attachments/assets/59b3e101-f49d-4b3c-b612-665ccafaffad" />

### 4. Implementación
- **Cliente:**
  - `informe/`: `AlmacenImagenesLocal`, `AlmacenImagenesLocalJson`, `ErrorGuardadoImagenLocalException`.
  - `controlador/`: `ControladorGuardarImagenLocal`, `ControladorGuardarImagenLocalImpl`.
  - `vista/`: `VistaGuardarImagenLocal`, `VentanaGuardarImagenLocal`, que se abre desde `AplicacionCliente`.
- **Rama y PR:** `feature/CdU40-guardar-imagen-local` · PR #217 · issues #215 (#216)
- **Versión del módulo:** cliente 0.39.0-SNAPSHOT

### 5. Pruebas
- **Técnicas (T.4):** clases de equivalencia, valores límite, each use, pairwise (comprobado con PICT), cobertura de decisiones, MC/DC y conjetura de errores.
- **Diseño de pruebas:** `docs/testing/CdU40-diseno-pruebas.md`, más el modelo PICT `CdU40-CG`.
- **Clases de prueba (cliente):** `AlmacenImagenesLocalJsonCdU40Test`, `ControladorGuardarImagenLocalImplCdU40Test`, `VentanaGuardarImagenLocalCdU40Test`.
- **Fallos encontrados:** ninguno.
- **Resultado:** `mvn clean verify` → BUILD SUCCESS · 63 casos del CdU40 · cobertura de líneas del cliente: 85 % (controlador 97 %, almacén 80 %, ventana 78 %)
- **Informe completo:** página «Informes de prueba».

### 6. Esfuerzo
| Requisitos | Análisis | Diseño | Implementación | Pruebas | Total |
|---|---|---|---|---|---|
| 2 | 2 | 2 | 4 | 3 | 13 |

Esfuerzo previsto: 13 horas. Coste: 260 €.

---