## D-001 · Agente para implementar
- **Fecha:** 13/10 · **It.:** 0 · **Acta:** 18/10 · **Issue:** [COMPLETAR]
- **Contexto:** antes de empezar la implementación necesitamos decidir con qué agente de IA apoyaremos la programación de los casos de uso, para que todo el equipo trabaje con el mismo criterio y las contribuciones sean homogéneas.
- **Decisión:** utilizaremos Claude Code como agente de apoyo a la implementación. Cada miembro lo usará sobre su propia rama y el código generado se revisará siempre antes de abrir la pull request hacia `develop`.
- **Alternativas:**
  - Implementar sin agente, todo a mano.
  - GitHub Copilot integrado en el IDE.
  - Que cada miembro use el agente que prefiera.
- **Motivo:** un agente que trabaja sobre el repositorio completo y puede ejecutar `mvn verify` ayuda a mantener la coherencia entre los módulos `servidor` y `cliente`. Unificar la herramienta evita estilos de código dispares.
- **Consecuencias:**
  - Ningún código generado se integra sin que su autor lo haya leído y entendido.
  - Las pruebas deben pasar con `mvn verify` antes de cada pull request.
  - Cada miembro es responsable del código que entrega, aunque lo haya generado el agente.
  - Los cambios que afecten a la arquitectura se acuerdan antes en el equipo y se registran como decisión.
  - En cada pull request se indica qué hizo la IA y qué revisó el autor.

## D-002 · Estructura Maven multimódulo
- **Fecha:** 19/10 · **It.:** 0 · **Acta:** 19/10 · **Issue:** #12
- **Contexto:** hay dos aplicaciones, servidor y cliente, en un mismo repositorio.
- **Decisión:** pom padre `radiodiagnostico` con dos módulos: `servidor` y `cliente`.
- **Alternativas:** dos repositorios; un solo módulo.
- **Motivo:** un `mvn verify` construye todo y las versiones se fijan una vez en el padre.
- **Consecuencias:** cada módulo con su versión; al cambiar la del padre, actualizar `<parent>` (ver D-011).

## D-003 · Prioridad de los casos de uso
- **Fecha:** 23/10 · **It.:** 0 · **Acta:** 23/10 · **Issue:** #4
- **Contexto:** necesitamos un orden de prioridad para los casos de uso.
- **Decisión:** asignaremos valores de prioridad del 1 al 4, siendo 1 el más prioritario y 4 el menos.
- **Alternativas:** asignar valores del 1 al 5.
- **Motivo:** cuatro niveles bastan para ordenar los casos de uso y evitan diferencias poco claras entre niveles intermedios.
- **Consecuencias:** los casos de uso de prioridad 1 se planifican en las primeras iteraciones (ver `PlanificacionPUD.xlsx`).

## D-004 · Organización de grupos funcionales
- **Fecha:** 30/10 · **It.:** 0 · **Acta:** 30/10 · **Issue:** #8
- **Contexto:** necesitamos decidir cómo organizar los grupos de trabajo del proyecto, teniendo en cuenta las funciones que desempeñan el cliente y el servidor.
- **Decisión:** como hemos observado que tanto el cliente como el servidor realizan las mismas funciones, hemos decidido organizar los grupos de trabajo en función de las funcionalidades del sistema, creando grupos funcionales en lugar de separarlos por cliente y servidor.
- **Alternativas:** organizar los grupos diferenciando entre cliente y servidor.
- **Motivo:** quien desarrolla un caso de uso conoce su parte de cliente y de servidor, lo que reduce los problemas de integración entre los dos módulos.
- **Consecuencias:** cada miembro desarrolla sus casos de uso completos, en cliente y en servidor.

## D-005 · Definición de la línea base
- **Fecha:** [COMPLETAR] · **It.:** 0 · **Acta:** [COMPLETAR] · **Issue:** [COMPLETAR]
- **Contexto:** necesitamos concretar cómo vamos a organizar el trabajo.
- **Decisión:**
  - Cada caso de uso será realizado por una persona.
  - En un día vamos a poder realizar varios casos de uso.
  - La jornada laboral será de 40 horas (8 horas/día durante 5 días).
- **Alternativas:** asignar cada caso de uso a parejas.
- **Motivo:** asignar cada caso de uso a una sola persona deja clara la responsabilidad de cada componente.
- **Consecuencias:** la planificación y las imputaciones se hacen por persona y caso de uso.

## D-006 · Reutilización del paquete informe para imágenes
- **Fecha:** 17/11 · **It.:** 2 · **Acta:** [COMPLETAR] · **Issue:** CdU19
- **Contexto:** el CdU17 (crear imagen) y el CdU19 (consultar imagen) trabajan con las mismas imágenes.
- **Decisión:**
  - El CdU19 amplía las clases del paquete `informe` del CdU17 (`Imagen`, `ImagenRepositorio`, `ServicioImagenes`, `ControladorImagenes`) en lugar de crear otras.
  - En el cliente se usa una interfaz separada (`ClienteConsultaImagenes`) para no obligar al CdU17 a implementar métodos que no usa.
- **Alternativas:** paquete `imagen` propio para el CdU19 (descartado: duplicaba `Imagen` y el repositorio).
- **Motivo:** evitar entidades y repositorios duplicados.
- **Consecuencias:** los cambios en las clases de imágenes afectan a los dos casos de uso y deben probarse juntos.

## D-007 · Organización de paquetes: MVC por bloques funcionales
- **Fecha:** 18/11 · **It.:** 2 · **Acta:** 5 · **Issue:** [COMPLETAR]
- **Contexto:** cada miembro estaba organizando el código de una forma distinta (por capas en el CdU10, un paquete por caso de uso en el CdU22, `es.uclm.radiodiagnostico.modelo` en el CdU16), lo que provocaba duplicados y conflictos al integrar en `develop`. El enunciado pide «paquetizar» las clases, aplicar MVC y comunicar los módulos a través de interfaces.
- **Decisión:**
  - Paquete base `es.uclm.esi.iso2.radiodiagnostico` en cliente y servidor.
  - Vista y controlador en paquetes comunes: `vista/` (cliente) y `controlador/` (cliente y servidor).
  - El modelo se agrupa por bloques funcionales, no por caso de uso: `cita/`, `paciente/`, `prueba/`, `informe/`, `administracion/`.
  - Cada bloque expone interfaces (`ServicioX`, `XRepositorio`, `ClienteX`, `VistaX`) y las implementaciones se inyectan por constructor.
  - Se toma como referencia la estructura del CdU25.
- **Alternativas:**
  - Organización por capas (dominio/negocio/persistencia): descartada por mezclar en un mismo paquete clases de casos de uso no relacionados.
  - Un paquete por caso de uso: descartada porque duplica entidades como `Cita` o `Imagen`.
  - Bloques funcionales dentro de un paquete `modelo/`: descartada al integrar el CdU13, para no reorganizar el código que ya estaba en `develop`.
- **Motivo:** una única estructura común evita duplicados y conflictos al integrar.
- **Consecuencias:** las ramas creadas con otra estructura deben adaptarse a esta antes de su pull request.

## D-008 · Tecnología para la interfaz gráfica
- **Fecha:** 18/11 · **It.:** 2 · **Acta:** 5 · **Issue:** [COMPLETAR]
- **Contexto:** necesitamos elegir una tecnología para desarrollar las interfaces gráficas del sistema, permitiendo la interacción de los usuarios con la aplicación.
- **Decisión:** utilizaremos JavaFX para implementar las interfaces gráficas de la aplicación cliente.
- **Alternativas:** Java Swing; aplicación web.
- **Motivo:** JavaFX permite desarrollar interfaces gráficas utilizando Java y facilita la separación entre la presentación y la lógica de la aplicación.
- **Consecuencias:**
  - Las interfaces gráficas se implementarán mediante JavaFX.
  - La lógica de presentación se mantendrá separada de la lógica de negocio.
  - El módulo `cliente` incorporará las dependencias necesarias para utilizar JavaFX.

## D-009 · Comunicación entre cliente y servidor mediante API REST
- **Fecha:** 18/11 · **It.:** 2 · **Acta:** 5 · **Issue:** [COMPLETAR]
- **Contexto:** necesitamos establecer un mecanismo de comunicación entre los módulos cliente y servidor que permita intercambiar información y mantener ambos módulos desacoplados.
- **Decisión:** utilizaremos una API REST basada en HTTP para la comunicación entre cliente y servidor, intercambiando información mediante JSON y apoyada en Javalin.
- **Alternativas:** comunicación mediante sockets Java.
- **Motivo:** REST permite separar la implementación del cliente de la del servidor, facilitando el mantenimiento y la evolución independiente de ambos módulos.
- **Consecuencias:**
  - El servidor expondrá los servicios mediante una API REST.
  - El cliente realizará peticiones HTTP al servidor.
  - Los datos intercambiados se representarán mediante JSON (Jackson).
  - Los contratos de comunicación deberán estar definidos para garantizar la compatibilidad entre ambos módulos.

## D-010 · Sistema gestor de bases de datos
- **Fecha:** 18/11 · **It.:** 2 · **Acta:** 5 · **Issue:** [COMPLETAR]
- **Contexto:** el sistema necesita almacenar y gestionar de forma persistente la información relacionada con pacientes, citas, pruebas diagnósticas y demás datos necesarios para su funcionamiento.
- **Decisión:** utilizaremos MySQL como sistema gestor de bases de datos del proyecto.
- **Alternativas:** PostgreSQL; Apache Derby.
- **Motivo:** se ha seleccionado MySQL como tecnología de almacenamiento persistente para centralizar la información del sistema y permitir su acceso desde el servidor.
- **Consecuencias:**
  - El servidor será responsable de gestionar las conexiones con la base de datos.
  - El acceso a los datos se realizará desde los repositorios de cada bloque funcional.
  - Se utilizarán las dependencias y configuraciones necesarias para conectar Java con MySQL.
  - El cliente no accederá directamente a la base de datos.
  - Si no está definida la variable `MYSQL_URL`, el servidor usa repositorios en memoria, lo que permite ejecutar las pruebas sin base de datos.

## D-011 · Duración de las citas y horario del servicio
- **Fecha:** [COMPLETAR] · **It.:** 3 · **Acta:** [COMPLETAR] · **Issue:** CdU26
- **Contexto:** para reprogramar una cita (CdU26) hay que comprobar que la nueva fecha cabe en el horario del servicio y que no se solapa con otra cita de la misma sala. Para eso hace falta fijar cuánto dura una cita y cuál es el horario.
- **Decisión:**
  - Todas las citas duran **30 minutos**.
  - El horario del servicio es de **08:00 a 20:00**: la cita tiene que empezar y terminar dentro de él (la última empieza a las 19:30).
  - Los tres valores son constantes de `Cita`: `DURACION`, `HORA_APERTURA` y `HORA_CIERRE`.
  - Dos citas de la misma sala se solapan si una empieza antes de que acabe la otra. Las citas consecutivas (una acaba cuando empieza la otra) no se solapan.
- **Alternativas:**
  - Duración distinta según el tipo de prueba: descartada de momento porque el enunciado no la indica.
  - Valores configurables desde el principio: se deja para el CdU33 (Configurar parámetros).
- **Motivo:** tener los valores en un único sitio evita que cada caso de uso use otros distintos.
- **Consecuencias:**
  - El CdU26 rechaza las citas fuera de horario (`FueraDeHorarioException`) y las que se solapan (`HuecoOcupadoException`).
  - Los repositorios incluyen `existeSolapamiento`.
  - Cuando se haga el CdU33, estos valores pasarán a ser configurables.

## D-012 · Estados de una cita al reprogramarla
- **Fecha:** [COMPLETAR] · **It.:** 3 · **Acta:** [COMPLETAR] · **Issue:** CdU26
- **Contexto:** hay que decidir qué citas se pueden reprogramar y en qué estado quedan después, teniendo en cuenta que el paciente confirma la cita en el CdU2.
- **Decisión:**
  - Solo se pueden reprogramar las citas en estado **ASIGNADA** o **CONFIRMADA** (lista blanca). Cualquier otro estado, incluidos los que añadan otros casos de uso (como CANCELADA o REALIZADA), se rechaza con `CitaNoReprogramableException`.
  - Una cita reprogramada **vuelve a ASIGNADA**, porque el paciente tiene que confirmar la nueva fecha (CdU2).
  - Se guarda el historial: el motivo del último cambio y el número de reprogramaciones. Al actualizar una cita no se puede perder ese historial.
- **Alternativas:**
  - Lista negra de estados no reprogramables: descartada porque un estado nuevo quedaría permitido sin querer.
  - Mantener la cita CONFIRMADA tras reprogramarla: descartada porque el paciente no ha aceptado la nueva fecha.
- **Motivo:** la lista blanca es más segura y volver a ASIGNADA respeta el flujo de confirmación del CdU2.
- **Consecuencias:**
  - `Cita` incluye `motivoCambio` y `numReprogramaciones`, también en `schema.sql`.
  - `actualizar` conserva el motivo anterior si la versión nueva no trae ninguno, y nunca baja el contador.
  - Queda pendiente notificar al paciente la nueva fecha (CdU6).
## D-013 · Versionado del proyecto y de los módulos
- **Fecha:** [COMPLETAR] · **It.:** 2 · **Acta:** 6 · **Issue:** [COMPLETAR]
- **Contexto:** las versiones se estaban pisando entre ramas: el pom padre subía sin hacer release (0.1, 0.2, 0.3) y los módulos llegaron a bajar de versión. La profesora lo señaló en la revisión del 30/11.
- **Decisión:**
  - Versionado semántico (MAYOR.MENOR.PARCHE).
  - El **pom padre** solo cambia cuando se hace una release: v0.1.0 la primera y v1.0.0 la de la entrega final del 15/12.
  - Cada **módulo** (`servidor` y `cliente`) sube su versión con cada caso de uso integrado, siempre hacia delante.
  - Cada release se hace con una rama `release/x.y.z`, un PR a `main`, la etiqueta `vx.y.z` y una Release en GitHub con los casos de uso que incluye. Después se pasa `main` a `develop`.
- **Alternativas:** una única versión para el padre y los módulos.
- **Motivo:** separar las dos versiones evita conflictos entre ramas y deja claro qué contiene cada release.
- **Consecuencias:**
  - Release v0.1.0 publicada con la arquitectura base (PR #89).
  - La tabla de la página Planificación recoge la versión del módulo y la release de cada iteración.

## D-014 · Replanificación de las iteraciones
- **Fecha:** 30/11 · **It.:** 2 · **Acta:** [COMPLETAR] · **Issue:** [COMPLETAR]
- **Contexto:** por cuestiones ajenas al proyecto hemos acumulado retraso respecto a la planificación de `PlanificacionPUD.xlsx` (la It5 debía terminar el 30/11 y la It2 aún no estaba cerrada).
- **Decisión:** nuevo calendario de iteraciones para llegar a la entrega del 15/12:
  - It1 e It2: martes 01/12, completas y con la wiki relacionada.
  - It3: miércoles 02/12.
  - It4: viernes 04/12.
  - It5: domingo 06/12.
  - It6: miércoles 09/12.
  - It7: jueves 10/12. Carlos y Ana no tienen caso de uso en esta iteración y se encargan de revisar y rehacer la wiki.
  - It8 (Transición): lunes 14/12, con la release v1.0.0.
- **Alternativas:**
  - Mantener la planificación original: descartada porque no es alcanzable.
  - Reducir el número de casos de uso: descartada mientras se pueda cumplir el nuevo calendario.
- **Motivo:** concentrar el trabajo en iteraciones más cortas permite recuperar el retraso sin renunciar a ningún caso de uso.
- **Consecuencias:**
  - Una iteración solo se cierra cuando sus casos de uso tienen el código en `develop` con PR aprobado, las pruebas, su página en la wiki y sus horas imputadas.
  - El detalle está en la página de la wiki «Replanificación».
  - Si una iteración no se cierra en su fecha, se avisa al equipo ese día y se actualiza esta decisión.

## D-015 · Reutilización del bloque prueba del CdU13 en el CdU11
- **Fecha:** 22/11 · **It.:** 2 · **Acta:** 21/11 · **Issue:** #64 (#62, #63)
- **Contexto:** el CdU11 (consultar prueba de seguimiento periódica) consulta las mismas pruebas de seguimiento que crea el CdU13 (solicitar prueba de seguimiento periódica). Además valida el DNI igual que el CdU10 (consultar historial de pruebas).
- **Decisión:**
  - El CdU11 no crea entidades ni repositorios nuevos: reutiliza las clases del paquete `prueba` del CdU13 (`SolicitudSeguimiento`, `PeriodicidadSeguimiento`, `RepeticionSeguimiento`) y llama a `ServicioSolicitudSeguimiento.buscarPorPaciente()`.
  - Solo añade un resumen para la consulta (`SeguimientoPeriodico`), su servicio (`ServicioConsultaSeguimiento`), su controlador y la ruta `GET /seguimientos`, que comparte ruta con el `POST /seguimientos` del CdU13.
  - En el cliente reutiliza del CdU13 `ClienteSeguimientosHttp` (se le añade el método `consultarSeguimientos`, GET), `RepeticionSeguimiento`, `PrioridadSeguimiento` y `ErrorComunicacionException` del paquete `prueba`. La consulta tiene su propia interfaz, `ClienteConsultaSeguimientos`, que `ClienteSeguimientosHttp` implementa junto a `ClienteSeguimientos`, para no obligar a los dobles de prueba del CdU13 a implementar la consulta.
  - Reutiliza del CdU10 la excepción `DniPacienteInvalidoException` (servidor) y el mensaje de sin conexión del controlador del historial (cliente).
  - En `Servidor.main` el CdU11 y el CdU13 comparten la misma instancia de `ServicioSolicitudSeguimiento`, para que lo que se solicita aparezca en la consulta.
- **Alternativas:**
  - Un repositorio propio de seguimientos para el CdU11: descartada porque duplicaba datos y no vería lo creado en el CdU13.
  - Añadir el GET dentro de `RutasSolicitudSeguimiento`: descartada porque mezclaba dos casos de uso en una clase y provocaba conflictos al integrar.
- **Motivo:** reutilizar el bloque `prueba` evita entidades y repositorios duplicados, y la consulta ve siempre lo que se ha solicitado.
- **Consecuencias:**
  - La rama del CdU11 parte de la del CdU13 y se integra en `develop` después de ella.
  - Si el CdU13 cambia `SolicitudSeguimiento` o `ServicioSolicitudSeguimiento`, hay que revisar `ServicioConsultaSeguimientoImpl`.

## D-016 · Cancelar una cita: estados y motivo
- **Fecha:** 02/12 · **It.:** 3 · **Acta:** [COMPLETAR] · **Issue:** #110 (#111, #112)
- **Contexto:** el CdU27 cancela citas asignadas por el CdU25. El enunciado no dice qué pasa con la solicitud de la prueba, pero pide informes operativos de cancelaciones (RF-23).
- **Decisión:**
  - La cita no se borra: pasa a **CANCELADA**, y su solicitud también.
  - Solo se cancelan citas **ASIGNADA** o **CONFIRMADA** que no hayan pasado.
  - El **motivo es obligatorio** (máximo 200 caracteres) y se guarda en un registro de cancelaciones con la fecha.
  - Una cita cancelada **deja libre la sala** a esa hora (`existeCitaEn` no la cuenta).
  - Todo o nada: si falla guardar la solicitud o el registro, la cita vuelve a su estado.
- **Alternativas:**
  - Borrar la cita: descartada porque se pierden los datos para los informes.
  - Volver la solicitud a PENDIENTE para citarla otra vez: descartada de momento porque obliga a cambiar el CdU25 y `schema.sql` (el id de la cita y `id_solicitud` son únicos). Para cambiar la fecha ya está el CdU26.
- **Motivo:** conservar el historial y no romper el CdU25.
- **Consecuencias:**
  - `EstadoCita` y `EstadoSolicitud` tienen el valor `CANCELADA`.
  - El registro de cancelaciones está en memoria; cuando se haga el informe de cancelaciones habrá que pasarlo a MySQL.
  - Queda pendiente decidir si el límite de 200 caracteres cuenta los emojis como uno (PX-1).

---

## D-017 · Política de versionado de módulos y releases
Fecha: 02/12 · It. 3 · Acta: [COMPLETAR] · Issue: [COMPLETAR]

**Contexto:** después de D-011 cada miembro subía la versión de los módulos a su manera y al integrar en `develop` había números repetidos o que iban hacia atrás. Hace falta una regla común para lo que queda de proyecto.

**Decisión:**
- Los módulos `servidor` y `cliente` suben una versión *minor* por cada caso de uso integrado en `develop` (0.16.0 → 0.17.0 → 0.18.0...), siempre en `-SNAPSHOT` y siempre hacia delante.
- Antes de cambiar la versión, cada responsable comprueba en `develop` cuál es la última y usa la siguiente.
- El POM padre (`radiodiagnostico`) solo cambia al hacer una release: v0.1.0 (primera release) y v1.0.0 (entrega final, 15/12).
- Cada release se hace con una rama `release/x.y.z` desde `develop`, se integra en `main` con PR, se etiqueta `vx.y.z` y después `main` se integra en `develop`.
- Los `pom.xml` los cambia a mano el responsable del caso de uso, no el agente.

**Alternativas:** versionar el sistema completo por iteración (descartada: varios casos de uso por iteración se integran en días distintos); dejar que cada uno elija (descartada: es lo que provocó los conflictos).

**Motivo:** que la versión de cada módulo refleje cuántas funcionalidades tiene y evitar conflictos al integrar.

**Consecuencias:**
- Si dos ramas cogen el mismo número, la que se integra después sube al siguiente al resolver el conflicto.
- El número de versión se indica en la wiki (Implementación por caso de uso) y en la PR.

---

## D-018 · Replanificación de las iteraciones 3 a 7
Fecha: 02/12 · It. 3 · Acta: [COMPLETAR] · Issue: [COMPLETAR]

**Contexto:** según la planificación (PlanificacionPUD, Totalv2) la It3 tenía que acabar el 18/11 y la It7 el 10/12. Llevamos retraso acumulado desde la It2 y la entrega final es el 15/12.

**Decisión:**
- Se mantienen el contenido y el responsable de cada caso de uso; solo cambian las fechas de cierre:

| Iteración | Fecha prevista | Nueva fecha |
|---|---|---|
| It3 | 18/11 | 02/12 (miércoles) |
| It4 | 23/11 | 04/12 (viernes) |
| It5 | 30/11 | 06/12 (domingo) |
| It6 | 04/12 | 09/12 (miércoles) |
| It7 | 10/12 | [COMPLETAR] |
| It8 / entrega | 14/12 – 15/12 | 15/12 |

- Carlos y Ana no tienen caso de uso en la It7.
- Las horas reales se siguen imputando por caso de uso en la wiki (Imputaciones) y la desviación se refleja en la página Replanificación.

**Alternativas:** reducir el alcance quitando casos de uso de prioridad 3 y 4 (descartada de momento: se revisará si la It6 tampoco llega a tiempo).

**Motivo:** llegar al 15/12 con todos los casos de uso asignados sin cambiar la entrega final.

**Consecuencias:**
- Las iteraciones quedan más cortas (2–3 días): cada PR debe estar aprobada antes de la fecha de su iteración.
- Si una iteración se retrasa, hay que actualizar esta tabla y la página Replanificación.

---

## D-019 · CdU14: de qué solicitudes ve el médico su estado
Fecha: 02/12 · It. 4 · Acta: [COMPLETAR] · Issue: #[número de tu issue del CdU14]

**Contexto:** el CdU14 (RF-10) pide que el médico consulte el estado de sus solicitudes. Las solicitudes de seguimiento del CdU13 guardan el médico (`dniMedico`), pero las solicitudes diagnósticas del CdU12 (`SolicitudPrueba` y la tabla `solicitud`) no lo guardan, y el CdU12 identifica al paciente con sesión, no al médico.

**Decisión:**
- El médico se identifica con su DNI y se comprueba con `RegistroMedicos`, como en el CdU13 (`UsuarioNoMedicoException` si no es médico).
- Por ahora solo se muestran las solicitudes de seguimiento del médico: cada repetición es una solicitud. Se buscan con un método nuevo, `SolicitudSeguimientoRepositorio.buscarPorMedico` (solo en memoria, que es la única implementación que existe).
- Estado de cada repetición: PENDIENTE_CITA se muestra como PENDIENTE y CITADA como CITADA. El filtro usa `EstadoSolicitud` (PENDIENTE, CITADA, CANCELADA).
- Las solicitudes diagnósticas no aparecen hasta que el CdU12 guarde el médico. Queda un `TODO(CdU12)` en `ServicioConsultaEstadoImpl`.
- No se cambian `schema.sql` ni el CdU12.
- La agenda de realización son las citas ASIGNADA y CONFIRMADA entre dos fechas (ambas incluidas), ordenadas por fecha y hora. Se busca con `CitaRepositorio.buscarEntreFechas` (en memoria y MySQL).

**Alternativas:**
- Añadir `dni_medico` a la tabla `solicitud` y a `SolicitudPrueba` (descartada de momento: obliga a cambiar el esquema y el CdU12, que hoy no conoce al médico).
- Que el médico indique también el DNI de un paciente y ver las solicitudes de ese paciente (descartada: añade un dato que el requisito no pide y las solicitudes no serían "suyas").

**Motivo:** cumplir RF-10 con lo que ya guarda el sistema, sin inventar reglas ni romper el CdU12.

**Consecuencias:**
- Si el CdU12 pasa a guardar el médico, hay que añadir las solicitudes diagnósticas en `ServicioConsultaEstadoImpl` (y una búsqueda por médico en `SolicitudRepositorio`).
- Cuando las solicitudes de seguimiento pasen a MySQL, la versión MySQL del repositorio tendrá que implementar `buscarPorMedico`.
- En `Servidor.main`, el CdU13, el CdU11 y el CdU14 comparten el mismo repositorio de solicitudes de seguimiento.


## D-021 · CdU28: agenda del médico para un día

Fecha: 04/12 · It. 4 · Issue: #PADRE

**Contexto:** el CdU28 (RF-19) pide que el personal administrativo gestione las agendas de los médicos para cada día. Hasta ahora el sistema no guarda ninguna agenda: las citas (CdU25) tienen sala y hora, pero no médico, y el CdU14 llama «agenda» a la lista de citas entre dos fechas.

**Decisión:**

1. La agenda de un médico para un día es su franja (hora de inicio y de fin) y la sala en la que pasa consulta. Un médico tiene como mucho una agenda por día: guardarla otra vez la modifica.
2. El administrativo puede **definir** (crear o modificar), **consultar** y **cerrar** la agenda de un médico para un día.
3. El médico se comprueba con `RegistroMedicos`, como en el CdU13, CdU14 y CdU15 (`UsuarioNoMedicoException` si no es médico). El DNI se compara sin espacios y en mayúsculas.
4. La franja tiene que estar dentro del horario del servicio del CdU26 (`Cita.HORA_APERTURA` 08:00 y `Cita.HORA_CIERRE` 20:00, `FueraDeHorarioException`), con inicio antes que fin y en tramos de la duración de una cita (`Cita.DURACION`, 30 min).
5. La sala es obligatoria y tiene como mucho 50 caracteres (se quitan los espacios de los extremos).
6. No se pueden definir ni cerrar agendas de días pasados; sí se pueden consultar.
7. Dos médicos no pueden tener el mismo día agendas solapadas en la misma sala (sin distinguir mayúsculas). Que una acabe cuando empieza la otra no es solaparse.
8. Las citas de una agenda son las de su sala que empiezan y terminan dentro de su franja. Al modificar una agenda no se puede dejar fuera ninguna cita `ASIGNADA` o `CONFIRMADA` que estuviera dentro; tampoco se puede cerrar si tiene alguna. Las `CANCELADA` y `REALIZADA` no cuentan.
9. Al consultar se devuelven la agenda y sus citas que no estén canceladas, ordenadas por hora.
10. API REST: `GET`, `PUT` y `DELETE /medicos/{dniMedico}/agenda/{fecha}` (fecha `aaaa-mm-dd`; cuerpo del `PUT` `{"horaInicio","horaFin","sala"}` con horas `HH:mm`). Responde `200`, `400` (datos o formato), `403` (no es médico), `404` (sin agenda ese día), `409` (solapamiento o citas que quedarían fuera) o `500` (error interno), siempre con `{"correcto","mensaje","agenda","citas"}`, como en el CdU15 (D-020).
11. Las agendas se guardan en memoria (`AgendaMedicoRepositorioEnMemoria`), como las cancelaciones del CdU27. No se cambia `schema.sql`.

**Alternativas:**

- Añadir el médico a cada cita (`dni_medico` en la tabla `cita`): descartada de momento porque obliga a cambiar el CdU25, el CdU26 y `schema.sql`.
- Varias franjas por médico y día (mañana y tarde): descartada por ahora; se puede ampliar en el CdU31 (huecos de agenda).
- Borrar las citas al cerrar la agenda: descartada; para eso están el CdU27 (cancelar) y el CdU26 (reprogramar).

**Motivo:** cumplir RF-19 reutilizando lo que ya existe (horario y duración del CdU26, citas del CdU25, médicos del CdU13) sin romper los casos de uso anteriores, y dejar preparado el CdU31.

**Consecuencias:**

- El CdU31 (gestionar huecos de agenda) calculará los huecos como los tramos de la agenda sin cita.
- Pendiente de decisión del equipo: guardar las agendas en MySQL y que el CdU25 y el CdU26 comprueben que la sala tiene agenda a esa hora.
- `Servidor.main` usa para el CdU28 el mismo repositorio de citas que el resto de casos de uso.


## D-023 · CdU8: incidencias comunicadas por el paciente

Fecha: 06/12 · It. 5 · Issue: #169

**Contexto:** el CdU8 (RF-05) pide que los pacientes puedan comunicar incidencias. Hasta ahora el sistema no guarda ninguna incidencia, y el paciente no tiene inicio de sesión: en los demás casos de uso del paciente (CdU1, CdU2, CdU4) se identifica con su DNI.

**Decisión:**

1. Una incidencia tiene un código (`INC-1`, `INC-2`...), el DNI del paciente, un tipo, una descripción, opcionalmente el código de la cita a la que se refiere, la fecha y hora en que se comunica y un estado. Toda incidencia nueva queda `ABIERTA`.
2. Los tipos son `CITA`, `PRUEBA`, `ATENCION` y `OTRA` (sin distinguir mayúsculas). Para el tipo `CITA` el código de la cita es obligatorio; para los demás es opcional.
3. La descripción es obligatoria y tiene como mucho 500 caracteres (se quitan los espacios de los extremos).
4. El paciente tiene que estar dado de alta (`PacienteRepositorio`, CdU22; `PacienteNoEncontradoException`, CdU23). El DNI se compara sin espacios y en mayúsculas.
5. Si se indica una cita, tiene que existir y ser del paciente. Una cita de otro paciente se trata igual que una que no existe (`CitaNoEncontradaException`), como en el CdU2 y el CdU4.
6. Primero se comprueban todos los datos y después el paciente y la cita, para no revelar si un DNI está registrado a quien manda datos incompletos.
7. El paciente puede consultar sus incidencias, de la más reciente a la más antigua.
8. API REST: `POST /pacientes/{dniPaciente}/incidencias` con `{"tipo","descripcion","idCita"}` (idCita opcional) y `GET /pacientes/{dniPaciente}/incidencias`. Responde `200`, `400` (datos), `404` (paciente o cita no encontrados) o `500` (error interno), siempre con `{"correcto","mensaje","incidencias"}`, como el CdU15 (D-020) y el CdU28 (D-021).
9. Las incidencias se guardan en memoria (`IncidenciaRepositorioEnMemoria`), como las cancelaciones del CdU27 y las agendas del CdU28. No se cambia `schema.sql`.

**Alternativas:**

- Texto libre sin tipo: descartada, porque el tipo permite clasificar las incidencias y exigir la cita cuando hace falta.
- Que el personal revise y cierre las incidencias en este mismo caso de uso: descartada, porque RF-05 solo habla de que el paciente las comunique; queda para otro caso de uso.

**Motivo:** cumplir RF-05 reutilizando los pacientes y las citas que ya existen, con las mismas reglas de privacidad que el CdU2 y el CdU4.

**Consecuencias:**

- Pendiente de decisión del equipo: guardar las incidencias en MySQL y que el personal pueda revisarlas y cerrarlas.
- `Servidor.main` usa para el CdU8 los mismos repositorios de pacientes y citas que el resto de casos de uso.

## D-024 · CdU34: roles y permisos

Fecha: 06/12 · It. 5 · Issue: #164

**Contexto:** el CdU34 (RF-25) pide que los administradores gestionen roles y permisos. Hasta ahora el sistema no tiene usuarios con rol: cada caso de uso comprueba lo suyo (por ejemplo, `RegistroMedicos` en el CdU13, CdU14, CdU15 y CdU28). El inicio de sesión es el CdU38 (It. 7).

**Decisión:**

1. Los roles son los actores del diagrama de casos de uso: `PACIENTE`, `MEDICO`, `PERSONAL_ADMINISTRATIVO` y `ADMINISTRADOR`. Son fijos: no se crean ni se borran roles.
2. Un permiso agrupa los casos de uso de un bloque funcional, por ejemplo `GESTIONAR_PACIENTES` (CdU22, CdU23 y baja), `GESTIONAR_CITAS` (CdU25, CdU26 y CdU27) o `GESTIONAR_ROLES_Y_PERMISOS` (CdU34). Hay 17 permisos.
3. Cada rol arranca con los permisos de sus casos de uso (`PermisosPorDefecto`). El médico tiene también los del paciente, porque en el diagrama hereda de él.
4. El administrador puede **consultar** todos los roles, **sustituir** los permisos de un rol y **restablecer** un rol a sus permisos por defecto.
5. El rol y los permisos se indican por su código, sin distinguir mayúsculas y sin los espacios de los extremos. Los permisos repetidos cuentan una vez. Un rol puede quedarse sin permisos.
6. El administrador no puede perder el permiso `GESTIONAR_ROLES_Y_PERMISOS`, porque nadie podría volver a dárselo.
7. API REST: `GET /roles`, `PUT /roles/{rol}/permisos` (cuerpo `{"permisos": [...]}`) y `DELETE /roles/{rol}/permisos`. Responde `200`, `400` (datos o formato), `404` (el rol no existe), `409` (el administrador perdería la gestión de roles) o `500` (error interno), siempre con `{"correcto","mensaje","roles","permisos"}`, como el CdU28 (D-021).
8. Los permisos se guardan en memoria (`RolRepositorioEnMemoria`), como las agendas del CdU28. No se cambia `schema.sql`.
9. `ServicioRoles.tienePermiso(rol, permiso)` queda disponible para que el CdU38 compruebe los permisos al iniciar sesión.

**Alternativas:**

- Roles que el administrador pueda crear y borrar: descartada; los roles salen de los actores y el resto de casos de uso cuentan con ellos.
- Un permiso por cada caso de uso (unos 40): descartada; la ventana quedaría demasiado larga y los casos de uso de un mismo bloque siempre van juntos.
- Guardar los permisos en MySQL: pendiente de decisión del equipo, igual que las agendas del CdU28.

**Motivo:** cumplir RF-25 sin tocar los casos de uso anteriores y dejar preparado el CdU38.

**Consecuencias:**

- El CdU38 asignará un rol a cada usuario al iniciar sesión y usará `tienePermiso` para dejarle entrar a cada caso de uso.
- Si se reinicia el servidor, los roles vuelven a sus permisos por defecto.


## D-029 · CdU32: informes operativos

Fecha: 08/12 · It. 6 · RF-23

**Contexto:** el CdU32 (RF-23) pide informes operativos sobre ocupación de agendas, tiempos de espera y cancelaciones. Los datos ya existen:
- las agendas del CdU28;
- las citas de los CdU25, CdU26, CdU27 y CdU4 (las canceladas no se borran);
- la fecha de las solicitudes del CdU12/CdU30;
- el registro de cancelaciones del CdU27.

**Decisión:**

1. El informe se pide para un periodo entre dos fechas, ambas incluidas, de como mucho 366 días. Las fechas van en formato `aaaa-mm-dd`.
2. **Ocupación:** cada agenda del periodo se divide en huecos de 30 minutos (`Cita.DURACION`), redondeando hacia abajo. Un hueco está ocupado si tiene una cita no cancelada que empieza y termina dentro de la franja, en la misma sala (`AgendaMedico.contiene`). El porcentaje nunca pasa del 100 %. Las agendas salen ordenadas por día, sala y médico.
3. **Tiempo de espera:** son los días entre la fecha de la solicitud y el día de la cita, para las citas no canceladas del periodo. Si la solicitud no existe o no tiene fecha (solicitudes anteriores al CdU30), la cita se cuenta aparte como «sin fecha». Una espera negativa, que sería un dato erróneo, cuenta como 0.
4. **Cancelaciones:** son las citas canceladas sobre el total de citas del periodo, de cualquier estado. Los motivos se sacan del registro de cancelaciones de las citas del periodo, agrupados por texto sin los espacios de los extremos, con «Sin motivo» si está vacío y ordenados de más a menos veces.
5. Los porcentajes y la media llevan un decimal. Si no hay nada que contar valen 0, sin dividir por cero.
6. **API REST:** `GET /informes-operativos?desde=...&hasta=...` responde `200`, `400` (fechas) o `500` (error interno), siempre con `{"correcto","mensaje","informe"}`, como el CdU34 (D-024).
7. El informe solo lee datos. Para que vea lo mismo que el resto de casos de uso, `Servidor` comparte un único repositorio de agendas (CdU28) y uno de cancelaciones (CdU27/CdU4).
8. El cliente muestra el informe como texto. `FormatoInformeOperativo` está separado de la ventana para poder probarlo sin JavaFX.

**Alternativas:**

- Guardar los informes generados: descartada, porque se pueden volver a generar en cualquier momento a partir de los datos.
- Exportar a PDF o CSV: queda fuera de RF-23. El texto se puede copiar desde la ventana.

**Motivo:** cumplir RF-23 reutilizando los datos que ya guardan otros casos de uso, sin tocar sus reglas.

**Consecuencias:**

- Cuando esté el CdU38, solo podrá generar informes quien tenga el permiso `GENERAR_INFORMES_OPERATIVOS` (D-024).
- Las agendas y las cancelaciones siguen en memoria, así que al reiniciar el servidor el informe empieza vacío.


---


## D-027 · CdU31: huecos de agenda y huecos bloqueados

Fecha: 08/12 · It. 6 · Issue: #198

**Contexto:** el CdU31 (RF-22) pide que el personal administrativo gestione los huecos de agenda. El CdU28 (D-021) ya guarda la agenda de cada médico para un día (franja y sala), y en sus consecuencias dejó dos cosas para el CdU31: calcular los huecos y que el CdU25 y el CdU26 comprueben la agenda (PX-3).

**Decisión:**

1. Un hueco es un tramo de la agenda de la duración de una cita (`Cita.DURACION`, 30 min), empezando en la hora de inicio de la agenda.
2. Cada hueco está LIBRE, OCUPADO (se solapa con una cita no cancelada de la agenda, aunque no empiece a su hora) o BLOQUEADO (el administrativo lo ha bloqueado con un motivo).
3. El administrativo puede consultar los huecos de una agenda, bloquear un hueco libre y desbloquear uno bloqueado. No se puede bloquear un hueco con cita ni uno ya bloqueado.
4. Las validaciones son las del CdU28: médico con `RegistroMedicos`, DNI sin espacios y en mayúsculas, no se bloquea ni desbloquea en días pasados (sí se consulta). La hora tiene que ser el inicio de un hueco de la agenda. El motivo es obligatorio y tiene como mucho 200 caracteres.
5. PX-3 del CdU28: el CdU25 (asignar cita) y el CdU26 (reprogramar) rechazan una cita que se solape con un hueco bloqueado de su sala. La excepción `HuecoBloqueadoException` hereda de `HuecoOcupadoException`, así que sus controladores responden igual que con un hueco ocupado sin cambiarlos. Sus constructores anteriores siguen funcionando, sin bloqueos.
6. API REST: `GET /medicos/{dniMedico}/agenda/{fecha}/huecos`, y `POST` y `DELETE /medicos/{dniMedico}/agenda/{fecha}/huecos/{hora}/bloqueo` (cuerpo del `POST` `{"motivo"}`, hora `HH:mm`). Responde `200`, `400`, `403`, `404` (sin agenda), `409` (hueco ocupado, ya bloqueado o no bloqueado) o `500`, siempre con `{"correcto","mensaje","agenda","huecos"}`, como el CdU28.
7. Los bloqueos se guardan en memoria (`BloqueoHuecoRepositorioEnMemoria`), como las agendas del CdU28. `Servidor.main` comparte el mismo repositorio de agendas entre el CdU28 y el CdU31, y el mismo de bloqueos entre el CdU31, el CdU25 y el CdU26.

**Alternativas:**

- Exigir que haya agenda para asignar o reprogramar una cita: descartada de momento porque cambia el comportamiento del CdU25 y del CdU26 y sus pruebas; queda para el equipo.
- Guardar los huecos libres en vez de calcularlos: descartada, porque se desincronizarían al asignar, cancelar o reprogramar citas.
- Una excepción nueva para el hueco bloqueado en el CdU25 y el CdU26: descartada, porque obligaría a tocar sus controladores.

**Motivo:** cumplir RF-22 reutilizando la agenda del CdU28 y cerrar el PX-3 tocando lo mínimo el código de otros casos de uso.

**Consecuencias:**

- El CdU25 y el CdU26 tienen un constructor nuevo con el repositorio de bloqueos (cambio revisado con Ana y Roberto en la PR).
- Pendiente del equipo: guardar agendas y bloqueos en MySQL y decidir si cerrar una agenda (CdU28) borra sus bloqueos.

---

## D-032 · CdU40: guardar imagen local

Fecha: 11/12 · It. 7 · RF-11

**Contexto:** el CdU17 (Crear imagen) necesita el servidor para guardar la imagen. Si no hay conexión, el médico pierde lo que ha preparado. El CdU40 es el equivalente para imágenes del CdU39 (Guardar informe local).

**Decisión:**
1. Caso de uso solo de cliente: no hay rutas REST ni cambios en el servidor ni en `schema.sql`.
2. Ventana propia «CdU40 · Guardar imagen local», con los mismos campos que la del CdU17 (informe, DNI del paciente, médico, tipo de prueba e imagen). No se modifica la ventana del CdU17.
3. Antes de guardar se comprueban las mismas reglas que el servidor aplica en el CdU17: campos obligatorios, DNI con letra de control, fichero no vacío y formato `.dcm`, `.png`, `.jpg` o `.jpeg`. Así el fichero se puede enviar más adelante sin que lo rechacen.
4. La imagen se guarda como JSON en UTF-8 con la estructura de `DatosImagen` (el contenido en Base64), para poder enviarla en el futuro a `POST /imagenes`.
5. La ruta se elige con `FileChooser`, con el nombre propuesto `imagen-local-<fecha>.json`, sin datos personales (RGPD). Si falta, se añade la extensión `.json`.
6. Se escribe en un temporal de la misma carpeta y se mueve sobre el destino, para no dejar a medias un fichero anterior. Si falla, se conserva el formulario.
7. En el menú, el CdU40 necesita el mismo permiso que el CdU17: `CREAR_INFORMES_E_IMAGENES` (D-024, CdU38).
8. Clases:
   - paquete `informe`: `AlmacenImagenesLocal`/`AlmacenImagenesLocalJson` y `ErrorGuardadoImagenLocalException`;
   - `ControladorGuardarImagenLocal(Impl)`;
   - `VistaGuardarImagenLocal`/`VentanaGuardarImagenLocal`.

**Alternativas descartadas:**
- Copiar solo el fichero de la imagen: se perderían el informe, el paciente y el médico.
- Integrarlo en la ventana del CdU17: obliga a modificar otro caso de uso.
- Reutilizar las clases del CdU39: todavía no está en `develop` y su almacén es solo para informes.

**Fuera de alcance:** cargar o reenviar al servidor una imagen guardada en local.
