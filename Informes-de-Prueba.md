# Informes de pruebas

Resultados de las pruebas unitarias de cada caso de uso. El diseño de cada caso de uso está en [Implementación por caso de uso](Implementación-por-caso-de-uso).

## Metodología
- **Técnicas (T.4):** clases de equivalencia, valores límite y conjetura de errores, combinadas con each use o pairwise (comprobado con PICT). Cobertura de decisiones y MC/DC en las condiciones compuestas.
- **Herramientas:** JUnit 5 (`@Nested`, `@ParameterizedTest`, `@CsvFileSource`), Mockito, PICT, Surefire y JaCoCo.
- **Convenciones:**
  - Las clases de prueba se llaman `*CdUNNTest` y los casos pairwise van en `src/test/resources/cdunn/`.
  - Los fallos se numeran (PF-n, PX-n).
  - Los fallos pendientes de decisión del equipo se marcan con `@Disabled`.
- **Cobertura mínima:** 80 % de líneas y ramas por clase.
- **Nota:** JaCoCo no funciona si la ruta del proyecto tiene "º". La cobertura se mide en una copia con otra ruta o en GitHub Actions.

## Resumen

**Iteración 1**
| Caso de uso | Clases de prueba | Fallos encontrados | Corregidos | Pendientes | Cobertura | Resultado |
|---|---|---|---|---|---|---|
| [CdU22](#cdu22) | 7 | 7 | 4 | 3 | Cliente 83 % · Servidor 87%| ✔ BUILD SUCCESS |
| [CdU10](#cdu10) | 5 (+1 de integración) | 4 | 4 | 0 | servidor 86 % · cliente 81 % | ✔ BUILD SUCCESS |
| [CdU25](#cdu25) | 7 | 8 | 6 | 2 | ServicioCitasImpl 100 % | ✔ BUILD SUCCESS |
| [CdU01](#cdu01) | 8 | 0 | 0 | 0 | Cliente 83 % · Servidor 87% | ✔ BUILD SUCCESS |
| [CdU17](#cdu17) | 8 | 7 | 6 | 1 (sin caso) | clases del CdU17: 100 % de líneas (MySQL 82 %, ventana 78 %) | ✔ BUILD SUCCESS |
| [CdU16](#cdu16) | 6 | 0 | 0 | 0 | Cliente 83,8 % · Servidor 87,7 % | ✔ BUILD SUCCESS |

**Iteración 2**
| Caso de uso | Clases de prueba | Fallos encontrados | Corregidos | Pendientes | Cobertura | Resultado |
|---|---|---|---|---|---|---|
| [CdU13](#cdu13) | 13 | 8 | 5 | 2 (+1 sin caso) | Cliente 83 % · Servidor 87%| ✔ BUILD SUCCESS |
| [CdU11](#cdu11) | 5 (+1 de integración) | 4 (+1 regresión) | 5 | 0 | servidor 86 % · cliente 79 % | ✔ BUILD SUCCESS |
| [CdU12](#cdu12) | 7 | 1 | 1 | 0 | servidor 85,4 % · cliente 80,1 % | ✔ BUILD SUCCESS |
| [CdU02](#cdu02) | 7 | 9 | 8 | 1 (sin caso) | clases del CdU2: 100 % de líneas (MySQL 83 %, ventana 73 %) | ✔ BUILD SUCCESS |
| [CdU19](#cdu19) | 7 | 6 | 4 | 2 | Métodos del CdU19 100 % | ✔ BUILD SUCCESS |
| [CdU18](#cdu18) | 7 | 0 | 0 | 0 | Cliente 83,8 % · Servidor 87,7 % | ✔ BUILD SUCCESS |

**Iteración 3**
| Caso de uso | Clases de prueba | Fallos encontrados | Corregidos | Pendientes | Cobertura | Resultado |
|---|---|---|---|---|---|---|
| [CdU27](#cdu27) | 5 (+1 de integración) | 3 (+2 al integrar) | 5 | 1 | servidor 88 % · cliente 84 % | ✔ BUILD SUCCESS |
| [CdU5](#cdu5) | 6 | 4 | 3 | 1 | ServicioNotificacionesImpl 100 % | ✔ BUILD SUCCESS |
| [CdU20](#cdu20) | 7 | 0 | 0 | 0 | servidor: >75% · cliente: 42 % líneas global (aviso) | ✔ BUILD SUCCESS |
| [CdU26](#cdu26) | 8 | 8 (+1 al integrar) | 8 | 1 | ServicioReprogramacionCitasImpl 100 % | ✔ BUILD SUCCESS |
| [CdU04](#cdu04) | 5 (+1 de integración) | 0 | 0 | 0 | servidor 90 % · cliente 87 % | ✔ BUILD SUCCESS |
| [CdU03](#cdu03) | 7 | 0 | 0 | 0 | servidor 88 % · cliente 85 % | ✔ BUILD SUCCESS |



**Iteración 4**
| Caso de uso | Clases de prueba | Fallos encontrados | Corregidos | Pendientes | Cobertura | Resultado |
|---|---|---|---|---|---|---|
| [CdU15](#cdu15) | 8 | 0 | 0 | 0 | cliente 87,16 % (local, módulo completo) | ✔ BUILD SUCCESS |
| [CdU28](#cdu28) | 6 (+1 de integración) | 1 (PF-1, en la prueba) | 7 | 0 (3 pendientes del equipo) | servidor 90 % · cliente 87 % | ✔ BUILD SUCCESS |
| [CdU7](#cdu7) | 6 | 4 | 4 | 0 | ServicioNotificacionInformeImpl 100 % | ✔ BUILD SUCCESS |
| [CdU23](#cdu23) | 6 (+1 de integración) | 0 | 0 | 0 | 91 % servidor · 88 % cliente | ✔ BUILD SUCCESS |
| [CdU29](#cdu29) | 7 | 0 | 0 | 0 | Cliente 86,5 % · Servidor 89,6 % | ✔ BUILD SUCCESS |


**Iteración 5**
| Caso de uso | Clases de prueba | Fallos encontrados | Corregidos | Pendientes | Cobertura | Resultado |
|---|---|---|---|---|---|---|
| [CdU34](#cdu34) | 6 (+1 de integración) | 1 (VB-1) | 1 | 0 | servidor 91 % · cliente 88 % | ✔ BUILD SUCCESS |
| [CdU8](#cdu8) | 5 (+1 de integración) | 0 | 6 | 0 (2 pendientes del equipo) | paquete incidencia: servidor 99 % · cliente 96 % | ✔ BUILD SUCCESS |
| [CdU6](#cdu6) | 5 (+1 de integración) | 0 | 0 | 0 | >75 % por módulo (JaCoCo) | ✔ BUILD SUCCESS |
| [CdU24](#cdu24) | 8 | 0 | 0 | 0 | Cliente 85,6 % · Servidor 80,2 % | ✔ BUILD SUCCESS |


**Iteración 6**
| Caso de uso | Clases de prueba | Fallos encontrados | Corregidos | Pendientes | Cobertura | Resultado |
|---|---|---|---|---|---|---|
| [CdU35](#cdu35) | 11 | 0 | 0 | 0 | servidor 84 % · cliente 85 % | ✔ BUILD SUCCESS |
| [CdU21](#cdu21) | 6 | 1 | 1 | 0 | ServicioEstadisticasMedicoImpl 100 % | ✔ BUILD SUCCESS |
| [CdU32](#cdu32) | 6 (+1 de integración) | 0 | 0 | 0 | servidor 89 % · cliente 88 % | ✔ BUILD SUCCESS |
| [CdU31](#cdu31) | 7 (+1 de integración) | 0 | 1 (PX-3 del CdU28) | 0 (2 pendientes del equipo) | servidor 83 % · cliente 87 % (paquete cita del servidor 92 %) | ✔ BUILD SUCCESS |
| [CdU36](#cdu36) | 10 | 1 | 1 | 0 | Cliente 84,77 % · Servidor  61,85 % | ✔ BUILD SUCCESS |

**Iteración 7**
| Caso de uso | Clases de prueba | Fallos encontrados | Corregidos | Pendientes | Cobertura | Resultado |
|---|---|---|---|---|---|---|
| [CdU37](#cdu37) | 7 (+1 de integración) | 0 | 0 | 0 (3 pendientes del equipo) | servidor 85 % · cliente 87 % (paquete admision: servidor 99 %, cliente 96 %) | ✔ BUILD SUCCESS |
| [CdU40](#cdu40) | 3 | 0 | 0 | 0 | cliente 85 % (controlador 97 %, almacén 80 %) | ✔ BUILD SUCCESS |
| [CdU38](#cdu38) | 5 | 2 | 2 | 0 | cliente 85 % Servidor 84 % | ✔ BUILD SUCCESS |


---

# Iteración 1

### CdU22
**Dar de alta paciente (RF-15)** · [Ver implementación](Implementación-por-caso-de-uso#cdu22--dar-de-alta-paciente-rf-15) · Diseño: `docs/testing/CdU22-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica |
|---|---|---|
| Servidor | `ServicioPacientesImplCdU22Test` | Each use, pairwise, decisiones, MC/DC |
| Servidor | `PacienteRepositorioMySqlCdU22Test` | Each use |
| Servidor | `PacienteRepositorioEnMemoriaCdU22Test` | Each use |
| Servidor | `ControladorPacientesCdU22Test` | Each use |
| Cliente | `ControladorAltaPacienteImplCdU22Test` | Each use |
| Cliente | `ClientePacientesHttpCdU22Test` | Each use, conjetura de errores |
| Cliente | `VentanaAltaPacienteCdU22Test` | Pairwise |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PF-1 | La ventana aceptaba fechas inexistentes (31/02) | ✔ Corregido |
| PF-2 | Campos con solo espacios se daban por válidos | ✔ Corregido |
| PF-3 | No hay longitud máxima de nombre y apellidos (la columna es VARCHAR(255)) | ⏸ Pendiente del equipo |
| PF-4 | No hay fecha de nacimiento mínima (se acepta 01/01/0001) | ⏸ Pendiente del equipo |
| PF-5 | Respuesta vacía del servidor no tratada | ✔ Corregido |
| PF-6 | `guardar` con DNI repetido: el repositorio MySQL no se comporta como el de memoria | ⏸ Pendiente del equipo |
| PF-7 | Respuesta mal formada no capturada | ✔ Corregido |

**Resultado:** `mvn verify` → BUILD SUCCESS · ___ tests · cobertura ___ (regla JaCoCo `comprobar-cdu22`).

---

### CdU10
**Consultar pruebas históricas (RF-04)** · [Ver implementación](Implementación-por-Caso-de-Uso#cdu10--consultar-pruebas-históricas-rf-04) · Diseño: `docs/testing/CdU10-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Ejecuciones |
|---|---|---|---|
| Servidor | `ServicioHistorialPruebasImplCdU10Test` | Each use, pairwise (PICT: 28 casos, 117 pares), decisiones, MC/DC | 41 |
| Servidor | `ControladorHistorialPruebasCdU10Test` | Pairwise (producto cartesiano 3 × 6), posibles fallos | 19 |
| Servidor | `RutasHistorialPruebasTest` | Integración (200 con datos, 200 sin pruebas, 400) | 5 |
| Cliente | `ControladorHistorialPruebasImplCdU10Test` | Pairwise (5 × 5), MC/DC, posibles fallos | 26 |
| Cliente | `ClienteHistorialPruebasHttpCdU10Test` | Pairwise (3 × 12), valores límite de los códigos HTTP, conjetura de errores | 38 |
| Cliente | `VentanaHistorialPruebasCdU10Test` | Each use, valores límite | 18 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PF-1 | Con una sola prueba el mensaje decía «Se han encontrado 1 pruebas históricas» | ✔ Corregido |
| PF-2 | Si fallaba la base de datos, el controlador del servidor dejaba escapar la excepción y la ruta respondía 500 sin mensaje | ✔ Corregido |
| PF-3 | Con DNI null y sin pruebas, el controlador del servidor lanzaba `NullPointerException` | ✔ Corregido |
| PF-4 | Una respuesta vacía del servidor no se trataba en el controlador del cliente | ✔ Corregido |

**Además:** al preparar las pruebas se vio que el CdU10 no se podía usar desde la aplicación (faltaban la ruta REST, el cliente HTTP y la entrada del menú, y la ventana era Swing en vez de JavaFX). Se completó antes de diseñar las pruebas.

**Resultado:** primera ejecución 115 correctas y 9 fallidas (los 4 PF; sin contar la ventana); segunda ejecución, tras las correcciones, 142 de 142. `mvn verify` → BUILD SUCCESS · reglas de JaCoCo cumplidas · cobertura: servidor 86 % (paquete informe 92 %) · cliente 81 % (paquete informe 96 %).

---

### CdU25
**Asignar cita solicitada (RF-18)** · [Ver implementación](Implementación-por-caso-de-uso#cdu25--asignar-cita-solicitada-rf-18) · Diseño: `docs/testing/CdU25-diseno-pruebas.md` · Issue #94

**Clases de prueba**
| Módulo | Clase | Técnica |
|---|---|---|
| Servidor | `ServicioCitasImplCdU25Test` | Each use, pairwise, decisiones, MC/DC |
| Servidor | `ControladorCitasCdU25Test` | Pairwise, each use |
| Servidor | `CitaRepositorioEnMemoriaCdU25Test` | Pairwise, decisiones |
| Servidor | `SolicitudRepositorioEnMemoriaCdU25Test` | Each use |
| Cliente | `ControladorAsignarCitaImplCdU25Test` | Pairwise, each use |
| Cliente | `ClienteCitasHttpCdU25Test` | Each use, pairwise, conjetura de errores |
| Cliente | `VentanaAsignarCitaCdU25Test` | Each use, pairwise, valores límite |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PF-1 | El servidor no recortaba la sala ni el id: `␣SALA-RX-1␣` permitía dos citas a la vez en la misma sala | ✔ Corregido |
| PF-2 | No hay longitud máxima de la sala (la columna es VARCHAR(255)) | ⏸ Pendiente del equipo |
| PF-3 | Si fallaba marcar la solicitud como citada, la cita quedaba guardada | ✔ Corregido |
| PF-4 | `sala-rx-1` y `SALA-RX-1` se tratan como salas distintas | ⏸ Pendiente del equipo |
| PF-5 | Respuesta vacía o `null` del servidor no tratada | ✔ Corregido |
| PF-6 | URL del servidor sin `http://` no tratada | ✔ Corregido |
| PF-7 | La ventana aceptaba fechas inexistentes (31/02) y, con Windows en inglés, leía 03/12/2026 como 12 de marzo | ✔ Corregido |
| PF-8 | La hora 24:00 se leía como las 00:00 del mismo día | ✔ Corregido |

**Resultado:** `mvn verify` → BUILD SUCCESS · 308 tests nuevos (161 servidor, 147 cliente) · servidor 1004 tests (10 omitidos, pendientes de decisión) · cliente 853 tests · 0 fallos · cobertura de `ServicioCitasImpl`: 100 % de líneas y ramas.

---

### CdU01

**Consultar cita (RF-01)** · [Ver implementación](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/wiki/Implementaci%C3%B3n-por-caso-de-uso#cdu01--consultar-cita-rf-01) · Diseño: `docs/testing/CdU1-diseno-pruebas.md`

Se aplicaron clases de equivalencia, valores límite ligeros, conjetura de errores, pairwise para `ClienteCitasHttp.consultarCitas`, cobertura de decisiones y MC/DC para la condición de sesión de la ruta. Se añadieron 68 tests.

**Clases de prueba**

| Módulo   | Clase                                      | Técnica                                     | Tests |
| -------- | ------------------------------------------ | ------------------------------------------- | ----- |
| Servidor | `CitaRepositorioEnMemoriaCdU01Test`        | Each use, conjetura de errores | 7     |
| Servidor | `CitaRepositorioMySqlCdU01Test`            | Each use, conjetura de errores, clases de equivalencia en constructor | 7     |
| Servidor | `ServicioCitasImplCdU01Test`               | Each use, conjetura de errores, clases de equivalencia en constructor | 10    |
| Servidor | `ControladorCitasCdU01Test`                | Each use, conjetura de errores, clases de equivalencia en constructor| 7     |
| Servidor | `RutasCitasCdU01Test`                      | Decisiones, MC/DC (condición de sesión)     | 3     |
| Cliente  | `ClienteCitasHttpCdU01Test`                | Pairwise, conjetura de errores              | 24    |
| Cliente  | `ControladorConsultarCitasImplCdU01Test`   | Each use, decisiones, conjetura de errores, clases de equivalencia en constructor| 6     |
| Cliente  | `VentanaConsultarCitasCdU01Test`           | Each use                                    | 4     |

Total: 68 tests (servidor 34, cliente 34). Los diálogos modales quedan fuera del test unitario de la ventana.

**Fallos encontrados**

| Id | Descripción | Estado |
| -- | ----------- | ------ |
| — | No se encontraron fallos funcionales PX. No hay fallos corregidos ni pendientes y no se deshabilitó ningún test. | — |

**Duda documentada:** cómo debe tratarse un cuerpo JSON `null` en la respuesta del servidor.

**PICT:** el modelo y la semilla están incluidos; no se pudo ejecutar el comando PICT porque no está disponible en el entorno.

**Resultado:** `mvn verify` → BUILD SUCCESS · servidor 876 tests (0 fallos, 0 errores, 7 omitidos preexistentes) · cliente 740 tests (0 fallos, 0 errores, 0 omitidos) · JaCoCo muestra cobertura completa de líneas y ramas en los métodos CdU01 probados:

* `ClienteCitasHttp.consultarCitas`: 19/19 líneas, 4/4 ramas.
* `ControladorConsultarCitasImpl.consultarCitas`: 8/8 líneas, 2/2 ramas.
* Condición de sesión de la ruta: 11/11 líneas, 4/4 ramas.

La salida de Maven conserva el aviso preexistente por declaraciones duplicadas de Surefire en el POM raíz.

---

### CdU17
**Crear imagen (RF-11)** · [Ver implementación](Implementación-por-caso-de-uso#cdu17--crear-imagen-rf-11) · Diseño: `docs/testing/CdU17-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Casos |
|---|---|---|---|
| Servidor | `ServicioImagenesImplCdU17Test` | Each use, pairwise, decisiones, MC/DC | 107 |
| Servidor | `ImagenRepositorioEnMemoriaCdU17Test` | Each use (producto cartesiano) | 6 |
| Servidor | `ImagenRepositorioMySqlCdU17Test` | Each use, conjetura de errores | 8 |
| Servidor | `SistemaPacsSimuladoCdU17Test` | Each use | 2 |
| Servidor | `ControladorImagenesCdU17Test` | Each use (producto cartesiano) | 9 |
| Cliente | `ControladorCrearImagenImplCdU17Test` | Each use (producto cartesiano) | 9 |
| Cliente | `ClienteImagenesHttpCdU17Test` | Each use, conjetura de errores | 33 |
| Cliente | `VentanaCrearImagenCdU17Test` | Each use, pairwise | 17 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PF-3 | Se aceptaba un fichero llamado solo `.png`, sin nombre | ✔ Corregido |
| PF-4 | No se validaba el DNI del paciente | ✔ Corregido |
| PF-5 | Los ids salen de `contar() + 1` y pueden repetirse con altas simultáneas | ⏸ Pendiente del equipo (sin caso) |
| PF-6 | Si el PACS no devolvía referencia, la imagen se guardaba sin ella | ✔ Corregido |
| PF-7 | `guardar(null)` en memoria se aceptaba | ✔ Corregido |
| PF-8 | Respuesta `null` del servidor no tratada | ✔ Corregido |
| PF-9 | URL del servidor no válida no capturada al enviar | ✔ Corregido |

**Resultado:** `mvn verify` → BUILD SUCCESS · 191 casos del CdU17 · en la fase 2 fallaban exactamente los 12 casos marcados con ⚠ · cobertura (JaCoCo): `ServicioImagenesImpl` 100 % de líneas y 93 % de ramas; `ControladorImagenes`, `RutasImagenes`, `ImagenRepositorioEnMemoria`, `SistemaPacsSimulado`, `ControladorCrearImagenImpl` y `ClienteImagenesHttp` 100 %; `ImagenRepositorioMySql` 82 % (la clase es compartida con el CdU19 y el constructor que lee la configuración del entorno necesita una base de datos real); `VentanaCrearImagen` 78 % (los diálogos de selección de fichero y de mensajes no se prueban en las pruebas unitarias).

---

### CdU16
**Crear informe y cargar antecedentes (RF-11)** · [Ver implementación](Implementación-por-caso-de-uso#cdu16--crear-informe-rf-11) · Diseño: `docs/testing/CdU16-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Casos |
|---|---|---|---|
| Servidor | `ServicioInformeImplCdU16Test` | Pairwise, clases de equivalencia, valores límite, MC/DC, prioridad y conjetura de errores | 39 |
| Servidor | `ControladorInformeCdU16Test` | Each use, pairwise, valores límite y conjetura de errores (delegación/propagación) | 8 |
| Servidor | `RutasInformeCdU16Test` | Each use, MC/DC, clases de equivalencia, valores límite y conjetura de errores | 42 |
| Cliente | `ControladorCrearInformeImplCdU16Test` | Each use, pairwise, clases de equivalencia, valores límite y conjetura de errores | 25 |
| Cliente | `ClienteInformesHttpCdU16Test` | Each use, pairwise, valores límite y conjetura de errores | 30 |
| Cliente | `VentanaCrearInformeCdU16Test` | Each use, pairwise, MC/DC, clases de equivalencia, valores límite y conjetura de errores | 28 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| — | No se registraron fallos PX en las suites del CdU16. | ✔ Sin fallos pendientes |

**Resultado:** `mvn verify` (raíz, 2026-12-11) → BUILD SUCCESS (`radiodiagnostico`, `servidor 0.13.5-SNAPSHOT`, `cliente 0.13.5-SNAPSHOT`). Ejecución específica CdU16 (`mvn -pl servidor,cliente test "-Dtest=*CdU16*Test" "-Dsurefire.failIfNoSpecifiedTests=false"`): 172 casos, 0 fallos, 0 errores, 0 omitidos (89 servidor + 83 cliente). Cobertura JaCoCo (servidor, ejecución completa de `verify`): `ServicioInformeImpl` 100 % líneas y 100 % ramas; `ControladorInforme` 100 % líneas (sin ramas); `RutasInforme` 88,5 % líneas y 96,7 % ramas (ramas/caminos de manejo no ejercitados en los flujos del CdU16). En cliente, `mvn verify` omitió la medición JaCoCo por ausencia de `cliente/target/jacoco.exec` en esta ejecución, por lo que no se dispone de porcentaje JaCoCo fiable para `ControladorCrearInformeImpl`, `ClienteInformesHttp` y `VentanaCrearInforme`.

**Cobertura:** Cliente 83,8 % · Servidor 87,7 %

---

# Iteración 2

### CdU13
**Solicitar prueba de seguimiento periódica (RF-08)** · [Ver implementación](Implementación-por-caso-de-uso#cdu13--solicitar-prueba-de-seguimiento-periódica-rf-08) · Diseño: `docs/testing/CdU13-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica |
|---|---|---|
| Servidor | `ServicioSolicitudSeguimientoImplCdU13Test` | Each use, pairwise |
| Servidor | `SolicitudSeguimientoCdU13Test` | Each use |
| Servidor | `PeriodicidadSeguimientoCdU13Test` | Each use, pairwise, valores límite |
| Servidor | `SolicitudSeguimientoRepositorioEnMemoriaCdU13Test` | Each use |
| Servidor | `CatalogoTiposPruebaSimuladoCdU13Test` | Each use |
| Servidor | `RegistroMedicosSimuladoCdU13Test` | Each use, pairwise |
| Servidor | `ResultadoSolicitudSeguimientoCdU13Test` | Each use |
| Servidor | `ControladorSolicitudSeguimientoCdU13Test` | Each use |
| Cliente | `ControladorSolicitarSeguimientoImplCdU13Test` | Each use, pairwise |
| Cliente | `ClienteSeguimientosHttpCdU13Test` | Each use, conjetura de errores |
| Cliente | `VentanaSolicitarSeguimientoCdU13Test` | Pairwise |
| Cliente | `ResultadoSolicitudSeguimientoCdU13Test` | Each use |
| Cliente | `UnidadPeriodicidadCdU13Test` | Each use |

**Fallos encontrados** (PX en lugar de PF, porque PF ya es la unidad PeriodicidadSeguimiento)
| Id | Descripción | Estado |
|---|---|---|
| PX-1 | La ventana aceptaba fechas inexistentes | ✔ Corregido |
| PX-2 | Campos con solo espacios se daban por válidos | ✔ Corregido |
| PX-3 | Respuesta vacía del servidor no tratada | ✔ Corregido |
| PX-4 | Respuesta mal formada no capturada | ✔ Corregido |
| PX-5 | Repeticiones con fechas que no se pueden representar | ✔ Corregido |
| PX-6 | No se valida el formato del DNI del paciente | ⏸ Pendiente del equipo |
| PX-7 | El registro simulado no reconoce DNI de médico en minúscula | ⏸ Pendiente del equipo |
| PX-8 | Generación de las citas (depende de CdU12 y CdU25) | — Sin caso de prueba |

**Resultado:** `mvn verify` → BUILD SUCCESS · servidor 565 tests (3 omitidos) · cliente 531 tests (módulos completos) · cobertura ___.

---

### CdU11
**Consultar prueba de seguimiento periódica (RF-06)** · [Ver implementación](Implementación-por-Caso-de-Uso#cdu11--consultar-prueba-de-seguimiento-periódica-rf-06) · Diseño: `docs/testing/CdU11-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Ejecuciones |
|---|---|---|---|
| Servidor | `ServicioConsultaSeguimientoImplCdU11Test` | Each use, pairwise (PICT: 42 casos, 274 pares), valores límite de fechas, decisiones, MC/DC | 68 |
| Servidor | `ControladorConsultaSeguimientosCdU11Test` | Pairwise (3 × 6), posibles fallos | 19 |
| Servidor | `RutasConsultaSeguimientosTest` | Integración con el `POST` del CdU13 | — |
| Cliente | `ControladorConsultarSeguimientosImplCdU11Test` | Pairwise (5 × 5), MC/DC, posibles fallos | 26 |
| Cliente | `ClienteSeguimientosHttpConsultaCdU11Test` | Pairwise (3 × 12), valores límite de los códigos HTTP, posibles fallos | 37 |
| Cliente | `VentanaConsultarSeguimientosCdU11Test` | Each use, valores límite | 20 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PF-1 | Un cuerpo `null` con código 200 se devolvía como resultado vacío | ✔ Corregido |
| PF-2 | Una URL sin `http://` escapaba como `IllegalArgumentException` en lugar de error de comunicación | ✔ Corregido |
| PF-3 | Con DNI null y sin seguimientos, el controlador del servidor lanzaba `NullPointerException` | ✔ Corregido |
| PF-4 | Una respuesta vacía del servidor no se trataba en el controlador del cliente | ✔ Corregido |
| Regresión | El CU11 hacía que `solicitar` (CdU13) aceptara respuestas con campos desconocidos; lo detectaron 3 tests del CdU13 | ✔ Corregido |

**Resultado:** primera ejecución 143 correctas y 7 fallidas (los 4 PF; sin contar la ventana); segunda ejecución, tras las correcciones, 170 de 170. `mvn verify` → BUILD SUCCESS · servidor 963 tests · cliente 817 tests · reglas de JaCoCo cumplidas · cobertura: servidor 86 % (paquete prueba 98 %) · cliente 79 % (paquete prueba 98 %).

---

### CdU12

**Solicitar prueba diagnóstica** · [Ver implementación](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/wiki/Implementaci%C3%B3n-por-caso-de-uso#cdu12--solicitar-prueba-diagn%C3%B3stica) · Diseño: `docs/testing/CdU12-diseno-pruebas.md`

Se diseñaron y ejecutaron pruebas con clases de equivalencia, valores límite ligeros, conjetura de errores, pairwise y cobertura de decisiones. Las pruebas nuevas usan JUnit 5, `@Nested`, casos parametrizados con `@CsvFileSource`, dobles manuales y un servidor HTTP local.

**Clases de prueba**

| Módulo   | Clase                                         | Técnica                                                                  | Casos nuevos |
| -------- | --------------------------------------------- | ------------------------------------------------------------------------ | ------------ |
| Servidor | `ServicioSolicitudesImplCdU12Test`            | Each use, pairwise, valores límite, conjetura de errores, decisiones compuestas | 22    |
| Servidor | `ControladorSolicitudesCdU12Test`             | Each use, conjetura de errores                                           | 4            |
| Servidor | `SolicitudRepositorioMySqlCdU12Test`          | Each use, conjetura de errores                                           | 4            |
| Servidor | `SolicitudRepositorioEnMemoriaCdU12Test`      | Each use                                                                 | 1            |
| Cliente  | `ControladorSolicitarPruebaImplCdU12Test`     | Each use, pairwise, conjetura de errores                                 | 10           |
| Cliente  | `ClienteSolicitudesHttpCdU12Test`             | Each use, conjetura de errores                                           | 6            |
| Cliente  | `VentanaSolicitarPruebaCdU12Test`             | Each use                                                                 | 3            |

Total: 50 casos nuevos (servidor 31, cliente 19).

**Fallos encontrados**

| Id   | Descripción                                                                                                                              | Estado      |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| PX-1 | Al actualizar el catálogo, la ventana conservaba una prueba seleccionada que ya no estaba disponible (se limpia ahora también el valor del `ComboBox` en `mostrarPruebas`) | ✔ Corregido |

No quedan PX pendientes.

**Resultado:** `mvn verify` → BUILD SUCCESS · servidor 873 tests (866 pasan, 7 omitidos preexistentes) · cliente 725 tests (todos pasan, 0 omitidos) · cobertura global de JaCoCo: servidor 85,4 % de líneas y 70,3 % de ramas, cliente 80,1 % de líneas y 85,8 % de ramas. Las comprobaciones de cobertura configuradas pasan.

La cobertura agregada de `SolicitudRepositorioMySql` incluye métodos de búsqueda compartidos que no pertenecen al alcance de CdU12; las pruebas nuevas se centran en guardar. La ventana tiene menor cobertura de líneas porque sus diálogos modales quedan fuera de estas pruebas unitarias.

---

### CdU02
**Confirmar cita (RF-02)** · [Ver implementación](Implementación-por-caso-de-uso#cdu02--confirmar-cita-rf-02) · Diseño: `docs/testing/CdU2-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Casos |
|---|---|---|---|
| Servidor | `ServicioConfirmacionCitasImplCdU2Test` | Each use, pairwise, decisiones, MC/DC | 57 |
| Servidor | `CitaRepositorioEnMemoriaCdU2Test` | Each use (producto cartesiano) | 12 |
| Servidor | `CitaRepositorioMySqlCdU2Test` | Each use, conjetura de errores | 14 |
| Servidor | `ControladorConfirmacionCitasCdU2Test` | Each use (producto cartesiano) | 10 |
| Cliente | `ControladorConfirmarCitaImplCdU2Test` | Each use (producto cartesiano) | 9 |
| Cliente | `ClienteConfirmacionCitasHttpCdU2Test` | Each use, conjetura de errores | 37 |
| Cliente | `VentanaConfirmarCitaCdU2Test` | Producto cartesiano, MC/DC | 14 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PF-1 | Un fallo de la base de datos llegaba al cliente como error 500 | ✔ Corregido |
| PF-2 | Cuerpo `null` en `RutasConfirmacionCitas`: error 500 en vez de 400 | ⏸ Pendiente del equipo (sin caso) |
| PF-3 | Se podía confirmar una cita que ya había pasado | ✔ Corregido |
| PF-8 | Respuesta `null` del servidor no tratada | ✔ Corregido |
| PF-9 | El código de la cita no se recortaba (el DNI sí) | ✔ Corregido |
| PF-10 | Una cita guardada sin DNI provocaba `NullPointerException` | ✔ Corregido |
| PF-11 | Un estado desconocido en MySQL lanzaba `IllegalArgumentException` | ✔ Corregido |
| PF-12 | URL del servidor no válida no capturada al enviar | ✔ Corregido |
| PF-13 | `actualizar(null)` en memoria solo fallaba si había citas | ✔ Corregido |

**Resultado:** `mvn verify` → BUILD SUCCESS · 153 casos del CdU2 · en la fase 2 fallaban exactamente los 16 casos marcados con ⚠ · cobertura (JaCoCo): `ServicioConfirmacionCitasImpl`, `ControladorConfirmacionCitas`, `RutasConfirmacionCitas`, `ControladorConfirmarCitaImpl` y `ClienteConfirmacionCitasHttp` 100 %; `CitaRepositorioEnMemoria` 100 % de líneas y 94 % de ramas; `CitaRepositorioMySql` 83 % (la clase es compartida con el CdU01, el CdU25 y otros, y el constructor que lee la configuración del entorno necesita una base de datos real); `VentanaConfirmarCita` 73 % (sus diálogos de mensajes no se prueban en las pruebas unitarias).

---

### CdU19
**Consultar imagen (Req10)** · [Ver implementación](Implementación-por-Caso-de-Uso#cdu19--consultar-imagen-req10) · Diseño: `docs/testing/CdU19-diseno-pruebas.md` · Issue #107

**Clases de prueba**
| Módulo | Clase | Técnica | Tests |
|---|---|---|---|
| Servidor | `ServicioImagenesImplCdU19Test` | Each use, pairwise (PICT), decisiones, MC/DC | 159 (3 deshabilitados) |
| Servidor | `ControladorImagenesCdU19Test` | Each use, decisiones | 13 |
| Servidor | `ImagenRepositorioEnMemoriaCdU19Test` | Pairwise, each use | 13 |
| Servidor | `RespuestaListadoImagenesCdU19Test` | Each use | 2 |
| Cliente | `ControladorConsultarImagenImplCdU19Test` | Pairwise, decisiones, MC/DC | 40 |
| Cliente | `ClienteConsultaImagenesHttpCdU19Test` | Pairwise, conjetura de errores | 46 |
| Cliente | `VentanaConsultarImagenCdU19Test` | Each use, valores límite | 18 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PF-1 | El servidor no recortaba el médico, el DNI ni el id: `␣MED-001␣` no veía sus imágenes y `␣IMG-002␣` «no existía» | ✔ Corregido |
| PF-2 | `med-001` no ve las imágenes de `MED-001` | ⏸ Pendiente del equipo |
| PF-3 | Un DNI mal escrito (`ABC`) se acepta y responde «no tiene imágenes» | ⏸ Pendiente del equipo |
| PF-4 | Respuesta `null` o incompleta del servidor → `NullPointerException` en el controlador | ✔ Corregido |
| PF-5 | URL del servidor sin `http://` o con espacios → `IllegalArgumentException` | ✔ Corregido |
| PF-6 | «Ver imagen» con un id vacío llamaba al servidor | ✔ Corregido |

**Primera ejecución (código sin corregir):** servidor 187 tests nuevos, 10 fallan (PF-1); cliente 104, 20 fallan (PF-4, PF-5 y PF-6).

**Resultado:** `mvn verify` → BUILD SUCCESS · cliente 1203 tests, 0 fallos · 291 tests nuevos del CdU19 (187 servidor, 104 cliente) · 13 casos deshabilitados (PF-2 y PF-3) · cobertura: métodos del CdU19 en `ServicioImagenesImpl`, `ControladorImagenes`, `ControladorConsultarImagenImpl` y `ClienteConsultaImagenesHttp` 100 % de líneas y ramas; `VentanaConsultarImagen` 94 % de líneas.

---

### CdU18
**Consultar informes (RF-12)** · [Ver implementación](Implementación-por-caso-de-uso#cdu18--consultar-informe-rf-12) · Diseño: `docs/testing/CdU18-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Casos |
|---|---|---|---|
| Cliente | `ControladorConsultarInformeImplCdU18Test` | Each use y MC/DC sobre el controlador con dobles de vista y cliente (DNI ausente/blanco/válido, lista vacía/con datos, selección, detalle nulo y errores) | 9 |
| Cliente | `ClienteInformesHttpCdU18Test` | Each use y conjetura de errores sobre HTTP/JSON (estados 200/404/500, JSON mal formado, E/S, interrupción y validación de DNI/ID con normalización del DNI) | 12 |
| Cliente | `VentanaConsultarInformeCdU18Test` | Each use y conjetura de errores en la UI JavaFX (lista vacía/con datos y formateo de fecha, detalle con valores nulos, acción de listar registrada/no registrada y volver a la tabla) | 4 |
| Servidor | `ServicioInformeImplCdU18Test` | Each use y MC/DC de la lógica de servicio (DNI nulo/blanco/válido, ID no positivo/positivo, lista e informe del historial y excepciones) | 9 |
| Servidor | `ControladorInformeCdU18Test` | Each use sobre la delegación del controlador hacia el servicio (retorno y propagación de excepciones) | 5 |
| Servidor | `RutasInformeCdU18Test` | Each use, MC/DC y conjetura de errores sobre la API REST (path mal formado, query ausente/blanca, estados 200/400/404/503 y fallos del controlador) | 8 |
| Servidor | `HistorialClinicoSimuladoCdU18Test` | Prueba funcional y valores límite sobre el historial (`getInformes` con datos, `getInforme` de un informe existente e IDs no positivos) | 4 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| — | No se han registrado fallos durante la ejecución de las pruebas del CU18. | — |

**Resultado:** `mvn verify` → BUILD SUCCESS · 51 casos del CdU18 (9 + 12 + 4 + 9 + 5 + 8 + 4) · 0 fallos, 0 errores, 0 omitidos. Cobertura (JaCoCo): cliente — `ControladorConsultarInformeImpl` 93,3 % de líneas (28/30) y 100 % de ramas (10/10) (cuerpo de captura de excepciones de `obtenerInforme` no ejecutado); `ClienteInformesHttp` 91,5 % (75/82) y 95 % (19/20) (constructor con `HttpClient` por defecto y ramas de estado distinto de 200/404 e interrupción de `obtenerInforme` no ejercitadas); `VentanaConsultarInforme` 84,9 % (90/106) y 43,8 % (7/16) (getters excluidos por diseño y ramas de `mostrarError` y de selección de fila no ejecutadas); servidor — `ServicioInformeImpl` 100 % (26/26, 36/36), `ControladorInforme` 100 % (7/7, sin ramas); `RutasInforme` 88,5 % (116/131) y 96,7 % (29/30) (ramas de creación del CU16 y de errores 400/503 no cubiertas por los casos del CU18); `HistorialClinicoSimulado` 78,4 % (171/218) y 60,3 % (82/136) (código de carga, escritura y parseo del CSV ajeno a `getInformes`/`getInforme`). Cobertura global del módulo (JaCoCo): cliente 83,8 % de líneas (1510/1802) y 86,4 % de ramas (304/352); servidor 87,7 % de líneas (1265/1443) y 76,9 % de ramas (397/516).

**Cobertura:** Cliente 83,8 % · Servidor 87,7 %

---

# Iteración 3

### CdU27
**Cancelar cita solicitada (RF-18)** · [Ver implementación](Implementación-por-Caso-de-Uso#cdu27--cancelar-cita-solicitada-rf-18) · Diseño: `docs/testing/CdU27-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Ejecuciones |
|---|---|---|---|
| Servidor | `ServicioCancelacionCitasImplCdU27Test` | Each use (18), pairwise (PICT: 63 casos, 308 pares), decisiones y MC/DC (12), constructores (5), posible fallo PX-1 (`@Disabled`) | 99 |
| Servidor | `ControladorCancelacionCitasCdU27Test` | Each use (una por respuesta del servicio), valores límite del formato de fecha, constructor | 8 |
| Servidor | `RutasCancelacionCitasTest` | Integración con el servidor arrancado | — |
| Cliente | `ClienteCancelacionCitasHttpCdU27Test` | Each use (9), pairwise (PICT: 30 casos, 52 pares), constructores (3) | 42 |
| Cliente | `ControladorCancelarCitaImplCdU27Test` | Pairwise (9 de 16), constructores | 11 |
| Cliente | `VentanaCancelarCitaCdU27Test` | Each use, MC/DC | 8 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PF-1 | Si fallaba guardar el registro de la cancelación, la cita y la solicitud quedaban CANCELADAS sin motivo | ✔ Corregido |
| PF-2 | El cliente HTTP con datos `null` o código `null` lanzaba `NullPointerException` | ✔ Corregido |
| PF-3 | Un error inesperado del servicio salía del controlador y el servidor respondía 500 sin mensaje | ✔ Corregido |
| Integración CdU20 | Una cita `REALIZADA` se podía cancelar (caso SN-DC-07) | ✔ Corregido |
| Regresión CdU2 | `CitaRepositorioMySqlCdU2Test` usaba `CANCELADA` como estado desconocido; ahora usa `ANULADA` | ✔ Corregido |
| PX-1 | ¿El límite de 200 caracteres del motivo cuenta los emojis como uno? | ⏸ `@Disabled`, pendiente del equipo |

**Resultado:** primera ejecución 158 correctas y 17 fallidas (PF-1 a PF-3; sin contar la ventana); segunda ejecución, tras las correcciones, todas correctas (1 omitido, PX-1). `mvn verify` → BUILD SUCCESS · servidor 1879 tests · cliente 1404 tests · 0 fallos · reglas de JaCoCo cumplidas · cobertura: servidor 88 % instrucciones / 78 % ramas · cliente 84 % instrucciones / 87 % ramas.

---

### CdU5
**Notificar (Req2)** · [Ver implementación](Implementación-por-Caso-de-Uso#cdu5--notificar-req2) · Diseño: `docs/testing/CdU5-diseno-pruebas.md` · Issue #118

**Clases de prueba**
| Módulo | Clase | Técnica | Tests |
|---|---|---|---|
| Servidor | `ServicioNotificacionesImplCdU5Test` | Each use, pairwise (PICT), valores límite, decisiones, MC/DC | 116 (1 deshabilitado) |
| Servidor | `ControladorNotificacionesCdU5Test` | Each use, decisiones | 13 |
| Servidor | `NotificacionRepositorioEnMemoriaCdU5Test` | Pairwise, each use, valores límite | 21 |
| Cliente | `ControladorNotificarImplCdU5Test` | Pairwise, decisiones, MC/DC | 37 |
| Cliente | `ClienteNotificacionesHttpCdU5Test` | Pairwise, conjetura de errores | 42 |
| Cliente | `VentanaNotificarCdU5Test` | Pairwise, each use, decisiones | 16 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PF-1 | Si falla guardar, la notificación ya se ha entregado y el usuario puede reenviarla | ⏸ Pendiente del equipo |
| PF-2 | A igual fecha, NOT-999 aparecía antes que NOT-1000 en el historial | ✔ Corregido |
| PF-5 | Respuesta `null` o incompleta del servidor → `NullPointerException` | ✔ Corregido |
| PF-6 | URL del servidor sin `http://` o con espacios → `IllegalArgumentException` | ✔ Corregido |

**Primera ejecución (código sin corregir):** servidor 150 tests nuevos, 2 fallan (PF-2); cliente 95, 13 fallan (PF-5 y PF-6).

**Resultado:** `mvn verify` → BUILD SUCCESS · cliente 1595 tests, 0 fallos · 245 tests nuevos del CdU5 (150 servidor, 95 cliente) · 1 deshabilitado (PF-1) · cobertura: `ServicioNotificacionesImpl`, `ControladorNotificaciones` y `ControladorNotificarImpl` 100 % de líneas y ramas; `ClienteNotificacionesHttp` 95 %; `VentanaNotificar` 89 % de líneas.

---

### CdU20

**Registrar realización de prueba (Req11)** · [PR #109](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/pull/109) · Diseño: `docs/testing/CdU20-diseno-pruebas.md`

Se aplicaron clases de equivalencia, valores límite ligeros, conjetura de errores, each use y pairwise. Para las combinaciones pairwise se utilizaron modelos PICT y sus correspondientes semillas. Las pruebas se implementaron con JUnit 5 (`@Nested`, `@ParameterizedTest` y `@CsvFileSource`), Mockito y dobles manuales. Se separaron las pruebas unitarias de las pruebas de integración HTTP con servidor local.

**Clases de prueba**

| Módulo   | Clase                                    | Técnica                                                                      |
| -------- | ---------------------------------------- | ---------------------------------------------------------------------------- |
| Servidor | `ServicioRealizacionPruebaImplCdU20Test` | Each use, pairwise, clases de equivalencia, conjetura de errores             |
| Servidor | `CitaRepositorioEnMemoriaCdU20Test`      | Each use, conjetura de errores                                               |
| Servidor | `CitaRepositorioMySqlCdU20Test`          | Each use, conjetura de errores (dobles JDBC)                                 |
| Servidor | `RutasRealizacionPruebaCdU20Test`        | Integración HTTP, each use, conjetura de errores                             |
| Cliente  | `ControladorRealizarPruebaImplCdU20Test` | Each use, conjetura de errores                                               |
| Cliente  | `ClienteRealizacionPruebaHttpCdU20Test`  | Each use, pairwise, valores límite, conjetura de errores e integración HTTP  |
| Cliente  | `VentanaRealizarPruebaCdU20Test`         | Each use                                                                     |

El controlador del servidor se excluyó de las pruebas unitarias porque sus operaciones se limitan a delegar en el servicio. Su comportamiento queda cubierto indirectamente mediante las pruebas de integración de las rutas HTTP.

**Fallos encontrados**

No se documentan identificadores PF/PX específicos de CdU20 en el diseño de pruebas. En la ejecución final de CI no se registraron fallos ni errores.

**Resultado:** `mvn clean verify` → BUILD SUCCESS · servidor: 1.822 tests (0 fallos, 0 errores, 13 omitidos) · cliente: 798 tests (0 fallos, 0 errores, 0 omitidos).

JaCoCo: los controles de cobertura del servidor se superaron. En el cliente se generó una advertencia, con un 42 % de cobertura global de líneas. Este porcentaje corresponde al módulo completo, no exclusivamente a las clases de CdU20.

**Nota sobre las pruebas de interfaz:** en GitHub Actions, `VentanaRealizarPruebaCdU20Test` no llegó a ejecutar casos (`Tests run: 0`) al no disponer el entorno de CI de una interfaz gráfica. Por tanto, el resultado satisfactorio del pipeline no acredita la ejecución de esas pruebas JavaFX.

**Observaciones de alcance y diseño:**

* Solo se permite registrar la realización de citas en estado `ASIGNADA` o `CONFIRMADA`. El estado `REPROGRAMADA` queda pendiente de integrar CdU26.
* Las incidencias son opcionales. La especificación no establece límites de longitud ni reglas adicionales de validación, por lo que no se inventan.
* Las instalaciones MySQL existentes deben incorporar la nueva tabla `realizacion_prueba`.
* El diseño deja anotada una diferencia entre repositorios: el repositorio en memoria no comprueba que la cita recibida tenga estado `REALIZADA`, mientras que el repositorio MySQL sí lo exige. Queda pendiente decidir si debe unificarse ese contrato.

---

### CdU26
**Reprogramar cita (RF-18)** · [Ver implementación](Implementación-por-caso-de-uso#cdu26--reprogramar-cita-rf-18) · Diseño: `docs/testing/CdU26-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica |
|---|---|---|
| Servidor | `ServicioReprogramacionCitasImplCdU26Test` | Each use, pairwise (PICT), valores límite, decisiones, MC/DC |
| Servidor | `CitaCdU26Test` | Each use, valores límite |
| Servidor | `CitaRepositorioEnMemoriaDisenoCdU26Test` | Each use, valores límite (solape) |
| Servidor | `CitaRepositorioMySqlDisenoCdU26Test` | Each use, conjetura de errores |
| Servidor | `ControladorReprogramacionCitasCdU26Test` | Each use |
| Cliente | `ControladorReprogramarCitaImplCdU26Test` | Each use, pairwise |
| Cliente | `ClienteReprogramacionCitasHttpCdU26Test` | Each use, conjetura de errores |
| Cliente | `VentanaReprogramarCitaCdU26Test` | Each use, valores límite, conjetura de errores |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PX-1 | La ventana aceptaba fechas inexistentes (31/02) | ✔ Corregido |
| PX-2 | Se aceptaba un motivo con solo caracteres de control | ✔ Corregido |
| PX-3 | Respuesta vacía del servidor no tratada | ✔ Corregido |
| PX-4 | URL del servidor sin `http://` no tratada | ✔ Corregido |
| PX-5 | Desbordamiento con la fecha máxima | ✔ Corregido |
| PX-6 | El solape excluyendo la propia cita daba resultados distintos en MySQL y en memoria | ✔ Corregido |
| PX-7 | No hay longitud máxima del motivo | ⏸ `@Disabled`, pendiente del equipo |
| PX-8 | La hora 24:00 se leía como las 00:00 | ✔ Corregido |
| Integración CdU27 | Las citas `CANCELADA` bloqueaban el hueco al reprogramar | ✔ Corregido |

**Resultado:** `mvn verify` → BUILD SUCCESS · servidor 2250 tests (16 omitidos) · cliente 1664 tests · 0 fallos · cobertura: `ServicioReprogramacionCitasImpl`, `ControladorReprogramacionCitas`, `ControladorReprogramarCitaImpl` y `ClienteReprogramacionCitasHttp` 100 % de líneas y ramas; `VentanaReprogramarCita` 89 % de líneas y 92 % de ramas (sin los diálogos).

**Nota:** `RutasReprogramacionCitas` se registra antes que `RutasRealizacionPrueba` (CdU20), porque `GET /citas/{idCita}` también encaja con `/citas/busqueda`.

---

### CdU04
**Cancelar cita (RF-02)** · [Ver implementación](Implementación-por-caso-de-uso#cdu04--cancelar-cita-rf-02) · Diseño: `docs/testing/CdU4-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Casos |
|---|---|---|---|
| Servidor | `ServicioCancelacionCitasPacienteImplCdU4Test` | Each use, pairwise, valores límite, decisiones, MC/DC | 101 |
| Servidor | `ControladorCancelacionCitasPacienteCdU4Test` | Each use (producto cartesiano) | 13 |
| Cliente | `ClienteCancelacionCitasPacienteHttpCdU4Test` | Each use, conjetura de errores | 48 |
| Cliente | `ControladorCancelarCitaPacienteImplCdU4Test` | Each use (producto cartesiano), decisiones | 23 |
| Cliente | `VentanaCancelarCitaPacienteCdU4Test` | Each use, pairwise, MC/DC | 25 |

Además, `RutasCancelacionCitasPacienteTest` (5 tests de integración de la ruta).

**Fallos encontrados:** ninguno. Con conjetura de errores se comprobó expresamente que no se puede cancelar una cita de otro paciente ni una guardada sin DNI, que si falla guardar la solicitud o el registro se deshace todo, y que la ventana no deja enviar campos con solo espacios.

**Resultado:** `mvn verify` → BUILD SUCCESS · 210 casos del CdU4 · cobertura de líneas: servidor 90 % · cliente 87 % · clases del CdU4: `ServicioCancelacionCitasPacienteImpl` y `ControladorCancelarCitaPacienteImpl` 100 % de líneas y ramas, `ControladorCancelacionCitasPaciente` 100 %, `ClienteCancelacionCitasPacienteHttp` 94 %, `RutasCancelacionCitasPaciente` 88 %, `VentanaCancelarCitaPaciente` 73 % (sus diálogos modales no se prueban en las pruebas unitarias).

---

### CdU03
**Solicitar cambio de cita (CU3)** · [Ver implementación](Implementación-por-caso-de-uso#cdu3--solicitar-cambio-de-cita-rf-2) · Diseño: `docs/testing/CdU3-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Casos |
|---|---|---|---|
| Servidor | `ServicioCambioCitasImplCdU3Test` | Each use, pairwise, valores límite, conjetura de errores y MC/DC (validación de texto, elegibilidad de cita, propuesta/pendientes) | 35 |
| Servidor | `ControladorCambioCitasCdU3Test` | Each use, pairwise y conjetura de errores (delegación, mapeo de excepciones de dominio/`IllegalStateException`) | 17 |
| Servidor | `SolicitudCambioCitaRepositorioMySqlCdU3Test` | Each use / conjetura de errores con dobles JDBC (`DataSource`/`Connection`/`PreparedStatement`/`ResultSet`) y constructor | 7 |
| Servidor | `SolicitudCambioCitaRepositorioEnMemoriaCdU3Test` | Each use y conjetura de errores (guardar/buscar, `null`) | 4 |
| Cliente | `ControladorSolicitarCambioCitaImplCdU3Test` | Each use, pairwise, MC/DC (filtro de fecha/estado y precondiciones) y conjetura de errores (doble pulsación, respuesta nula, error de comunicación) | 34 |
| Cliente | `ClienteCambioCitasHttpCdU3Test` | Each use, pairwise y conjetura de errores sobre HTTP/JSON (201/400, estados no aceptados, cuerpo vacío/mal formado, I/O, interrupción, URL/ID) | 21 |
| Cliente | `VentanaSolicitarCambioCitaCdU3Test` | Pairwise, valores límite y conjetura de errores en UI JavaFX (DNI/motivo, fecha/hora, formatos inválidos, acciones de botón y `mostrarCitas`) | 21 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| — | No se han registrado fallos durante la ejecución de las pruebas del CU3. | — |

**Resultado:** `mvn -pl cliente,servidor verify -Dtest=*CdU3Test -Dsurefire.failIfNoSpecifiedTests=false` (raíz del proyecto, JDK 23 / Maven 3.9.16) → BUILD SUCCESS · 139 casos del CdU3 (63 servidor + 76 cliente) · 0 fallos, 0 errores, 0 omitidos. Cobertura (JaCoCo, informe generado sobre la ejecución de la misma corrida): servidor — `ServicioCambioCitasImpl` 95,5 % líneas (42/44) y 96,2 % ramas (25/26), `ControladorCambioCitas` 100 % (13/13, 2/2), `SolicitudCambioCitaRepositorioEnMemoria` 100 % (8/8, sin ramas), `SolicitudCambioCitaRepositorioMySql` 77,6 % líneas (38/49) y 33,3 % ramas (2/6), DTOs/records (`DatosCambioCita`, `ResultadoCambioCita`, `SolicitudCambioCita`) 100 %; `RutasCambioCitas` 0 % (16 líneas, 2 ramas) al no incluirse suite de rutas en esta fase (exclusión justificada en diseño). Cliente — `ControladorSolicitarCambioCitaImpl` 94,7 % líneas (54/57) y 100 % ramas (24/24), `ClienteCambioCitasHttp` 94,1 % líneas (32/34) y 87,5 % ramas (7/8), `VentanaSolicitarCambioCita` 85,9 % líneas (61/71) y 78,6 % ramas (11/14; los dos `StringConverter` anónimos del `DatePicker` quedan parcialmente cubiertos: 2/10 líneas, 0/8 ramas), DTOs (`DatosCambioCita`, `ResultadoCambioCita`) 100 %.

**Cobertura:** servidor 88 % · cliente 85 %


# Iteración 4

---

### CdU15

**Gestionar estado de solicitudes y agenda (RF-10)** · [PR #135](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/pull/135) · Diseño: `docs/testing/CdU15-diseno-pruebas.md`

Se aplicaron clases de equivalencia, conjetura de errores, each use y pruebas de integración HTTP. No se aplicaron valores límite porque no existen máximos, mínimos ni intervalos numéricos definidos para los DNIs o identificadores. Tampoco se aplicó pairwise, ya que las combinaciones relevantes están restringidas por las reglas de propiedad y estado.

Las pruebas se implementaron con JUnit 5, separando las pruebas unitarias de las pruebas de integración HTTP. Se utilizaron repositorios en memoria, dobles de prueba para las dependencias y servidores HTTP locales para comprobar las rutas y la comunicación del cliente.

**Clases de prueba**

| Módulo   | Clase                                          | Técnica                                                                      |
| -------- | ---------------------------------------------- | ---------------------------------------------------------------------------- |
| Servidor | `ServicioGestionSolicitudesImplCdU15Test`      | Each use, clases de equivalencia y conjetura de errores                      |
| Servidor | `SolicitudRepositorioEnMemoriaCdU15Test`       | Each use                                                                     |
| Servidor | `RutasGestionSolicitudesCdU15Test`             | Integración HTTP, clases de equivalencia y conjetura de errores              |
| Servidor | `ServicioConsultaSeguimientoCdU15Test`         | Each use                                                                     |
| Cliente  | `ClienteGestionSolicitudesHttpCdU15Test`       | Each use, clases de equivalencia, conjetura de errores e integración HTTP    |
| Cliente  | `ControladorGestionarSolicitudesImplCdU15Test` | Each use y clases de equivalencia                                            |
| Cliente  | `VentanaConsultarEstadoCdU14Test`              | Each use y clases de equivalencia; incluye los casos VB-CdU15-01 a VB-CdU15-04 |
| Cliente  | `AplicacionClienteCdU15Test`                   | Integración JavaFX; caso AC-CdU15-01                                         |

**Pruebas de regresión y adaptaciones**

Para asegurar la compatibilidad con los casos de uso afectados también se adaptaron y ejecutaron pruebas del CdU12 y CdU14.

| Módulo   | Clase                                      | Finalidad                                                              |
| -------- | ------------------------------------------ | ---------------------------------------------------------------------- |
| Servidor | `ServicioSolicitudesImplCdU12Test`         | Comprobar la creación de solicitudes diagnósticas con DNI del médico   |
| Servidor | `SolicitudRepositorioMySqlCdU12Test`       | Verificar la persistencia de la autoría de las solicitudes             |
| Servidor | `ControladorSolicitudesCdU12Test`          | Comprobar el contrato del controlador de solicitudes                   |
| Servidor | `RutasSolicitudesTest`                     | Verificar la comunicación REST del CdU12                               |
| Servidor | `ServicioConsultaEstadoImplCdU14Test`      | Comprobar la consulta de solicitudes y estados                         |
| Servidor | `RutasConsultaEstadoTest`                  | Verificar las rutas de consulta del CdU14                              |
| Cliente  | `ControladorSolicitarPruebaImplCdU12Test`  | Comprobar el envío de solicitudes con el DNI del médico                |
| Cliente  | `ClienteSolicitudesHttpCdU12Test`          | Verificar el contrato HTTP del CdU12                                   |
| Cliente  | `DatosSolicitudPruebaCdU12Test`            | Comprobar el DTO de creación de solicitudes                            |
| Cliente  | `VentanaSolicitarPruebaCdU12Test`          | Verificar la adaptación de la interfaz del CdU12                       |
| Cliente  | `ClienteConsultaEstadoHttpCdU14Test`       | Comprobar la consulta de solicitudes del médico                        |
| Cliente  | `VentanaConsultarEstadoCdU14Test`          | Verificar la vista compartida por CdU14 y CdU15                        |

**Fallos encontrados**

No se documentan identificadores PF/PX específicos de CdU15 como fallos funcionales pendientes.

El diseño contempla expresamente escenarios de médico no registrado, solicitud ajena, identificadores vacíos o inválidos, recursos inexistentes, estados no cancelables, errores de persistencia y fallos de comunicación.

Se mantienen documentadas dos limitaciones de alcance:

* La validación del médico mediante `RegistroMedicos` no sustituye a un sistema de autenticación completo.
* Las solicitudes de seguimiento utilizan el repositorio en memoria existente; no se ha incorporado persistencia MySQL para este bloque.

**Resultado:** `mvn clean verify` → BUILD SUCCESS.

Ejecución local documentada el 03/12/2026:

* Servidor: 2.799 tests (0 fallos, 0 errores y 17 omitidos).
* Cliente: 2.159 tests (0 fallos, 0 errores y 0 omitidos).
* Cobertura global de líneas del cliente: 87,16 % (2.675 de 3.069 líneas).

Ejecución de GitHub Actions posterior a la integración de la PR #135:

* Servidor: 2.799 tests (0 fallos, 0 errores y 17 omitidos).
* Cliente: 1.323 tests (0 fallos y 0 errores).
* Resultado: BUILD SUCCESS.

JaCoCo: los controles de cobertura del servidor se superaron. En el cliente, GitHub Actions mostró un 45 % de cobertura global de líneas, por debajo del 75 % configurado. La comprobación global tiene `haltOnFailure=false`, por lo que esta advertencia no impide que la compilación termine correctamente.

**Nota sobre las pruebas de interfaz:** en GitHub Actions, el entorno no dispone de una pantalla para iniciar JavaFX. Por ello, las pruebas que requieren la interfaz gráfica no llegan a ejecutarse. En particular, `AplicacionClienteCdU15Test` aparece con `Tests run: 0`.

En la ejecución local sí se pudieron ejecutar las pruebas JavaFX. Por tanto, el porcentaje del 45 % de CI no representa la cobertura específica del CdU15, sino la cobertura del módulo cliente completo en un entorno donde no se ejecutan las pruebas de interfaz.

**Observaciones de alcance y diseño:**

* Solo se permite cancelar solicitudes diagnósticas en estado `PENDIENTE` y repeticiones de seguimiento en estado `PENDIENTE_CITA`.
* Cada repetición de seguimiento constituye una unidad independiente de cancelación. Las demás repeticiones y la solicitud completa se conservan.
* La cancelación es lógica: no se eliminan físicamente las solicitudes ni las repeticiones.
* Las solicitudes diagnósticas nuevas almacenan el DNI del médico creador. Los registros históricos cuyo propietario no se conoce permanecen con `dni_medico = NULL`.
* Las bases de datos MySQL existentes deben aplicar la migración para añadir `dni_medico` a la tabla `solicitud`.
* La cancelación de solicitudes de seguimiento utiliza el repositorio en memoria existente; no se ha añadido persistencia MySQL para este bloque.
* El DNI se valida mediante `RegistroMedicos`, pero esta comprobación no sustituye a la autenticación del usuario.
* La gestión de citas, agendas y prioridades continúa correspondiendo a los casos de uso administrativos correspondientes.


---

### CdU28
**Gestionar agenda médico (RF-19)** · [Ver implementación](Implementación-por-Caso-de-Uso#cdu28--gestionar-agenda-médico-rf-19) · Diseño: `docs/testing/CdU28-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Ejecuciones |
|---|---|---|---|
| Servidor | `ServicioAgendaMedicoImplCdU28Test` | Each use (7 + 15), pairwise (PICT: 30 casos), valores límite (22), decisiones y MC/DC (28), constructores (5) | 107 |
| Servidor | `AgendaMedicoCdU28Test` | Valores límite y MC/DC de `contiene` y `seSolapaCon` | 23 |
| Servidor | `ControladorAgendaMedicoCdU28Test` | Each use (una por respuesta del servicio), valores límite de fecha y horas, decisión, constructor | 31 |
| Servidor | `RutasAgendaMedicoTest` | Integración con el servidor arrancado (200, 403, 404, 409, 400) | 4 |
| Cliente | `ClienteAgendaMedicoHttpCdU28Test` | Each use (11), pairwise (PICT: 21 casos), constructores (4) | 36 |
| Cliente | `ControladorGestionarAgendaImplCdU28Test` | Each use, decisiones y MC/DC de las tres acciones, constructor | 22 |
| Cliente | `VentanaGestionarAgendaCdU28Test` | Valores límite de la fecha, MC/DC de los campos, mostrar/limpiar y botones | 17 |

**Fallos y temas pendientes**
| Id | Descripción | Estado |
|---|---|---|
| PF-1 | La prueba de rutas esperaba `"horaInicio":"09:00"` y el servidor envía `"09:00:00"` (formato ISO de Jackson); el fallo estaba en la prueba | ✔ Corregido |
| PX-1 | Dos administrativos guardan a la vez agendas solapadas de la misma sala (la comprobación y el guardado no son atómicos) | ⏸ Pendiente del equipo |
| PX-2 | Las agendas se pierden al reiniciar el servidor (solo en memoria) | ⏸ Pendiente del equipo |
| PX-3 | El CdU25 y el CdU26 no comprueban que la sala tenga agenda a esa hora | ✔ Cerrado en el CdU31 para los huecos bloqueados (D-027) |

**Resultado:** primera ejecución con `mvn verify` 1 fallo (PF-1, en la prueba de rutas); segunda ejecución, tras corregirla, todas correctas. `mvn verify` → BUILD SUCCESS · servidor 2964 tests · cliente 2234 tests · 0 fallos · reglas de JaCoCo cumplidas · cobertura: servidor 90 % instrucciones / 81 % ramas · cliente 87 % instrucciones / 88 % ramas.


---

### CdU7
**Notificar informe (Req2)** · [Ver implementación](Implementación-por-Caso-de-Uso#cdu7--notificar-informe-req2) · Diseño: `docs/testing/CdU7-diseno-pruebas.md` · Issues #142, #143, #144

**Clases de prueba**
| Módulo | Clase | Técnica | Tests |
|---|---|---|---|
| Servidor | `ServicioNotificacionInformeImplCdU7Test` | Each use, pairwise (PICT), valores límite, decisiones, MC/DC | 67 |
| Servidor | `ControladorNotificacionInformeCdU7Test` | Each use, decisiones | 10 |
| Servidor | `RutasNotificacionInformeCdU7Test` | Each use, valores límite, conjetura de errores | 17 |
| Cliente | `ControladorNotificarInformeImplCdU7Test` | Each use, valores límite, decisiones, MC/DC, conjetura de errores | 22 |
| Cliente | `ClienteNotificacionInformeHttpCdU7Test` | Each use, valores límite, conjetura de errores | 20 |
| Cliente | `VentanaNotificarInformeCdU7Test` | Each use, decisiones | 18 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PF-1 | Con una especialidad muy larga el aviso pasaba de 500 caracteres y no se enviaba | ✔ Corregido |
| PF-2 | El cliente HTTP daba por válido un resultado sin mensaje | ✔ Corregido |
| PF-3 | El controlador del cliente mostraba `null` o vacío y limpiaba el formulario | ✔ Corregido |
| PF-4 | Canal `null` → `NullPointerException` al preparar la petición | ✔ Corregido |

Primera ejecución (código sin corregir):** servidor 94 tests nuevos, 8 fallan (PF-1); cliente 57, 7 fallan (PF-2, PF-3 y PF-4).
Resultado:** `mvn verify` → BUILD SUCCESS · 154 tests nuevos (94 servidor, 60 cliente) · 0 fallos · 0 deshabilitados · cobertura: todas las clases del CdU7 al 100 % de líneas; ramas al 100 % salvo `VentanaNotificarInforme` (83 %) y `RutasNotificacionInforme` (75 %).

---

### CdU7
**Notificar informe (Req2)** · [Ver implementación](Implementación-por-Caso-de-Uso#cdu7--notificar-informe-req2) · Diseño: `docs/testing/CdU7-diseno-pruebas.md` · Issues #142, #143, #144

**Clases de prueba**
| Módulo | Clase | Técnica | Tests |
|---|---|---|---|
| Servidor | `ServicioNotificacionInformeImplCdU7Test` | Each use, pairwise (PICT), valores límite, decisiones, MC/DC | 67 |
| Servidor | `ControladorNotificacionInformeCdU7Test` | Each use, decisiones | 10 |
| Servidor | `RutasNotificacionInformeCdU7Test` | Each use, valores límite, conjetura de errores | 17 |
| Cliente | `ControladorNotificarInformeImplCdU7Test` | Each use, valores límite, decisiones, MC/DC, conjetura de errores | 22 |
| Cliente | `ClienteNotificacionInformeHttpCdU7Test` | Each use, valores límite, conjetura de errores | 20 |
| Cliente | `VentanaNotificarInformeCdU7Test` | Each use, decisiones | 18 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PF-1 | Con una especialidad muy larga el aviso pasaba de 500 caracteres y no se enviaba | ✔ Corregido |
| PF-2 | El cliente HTTP daba por válido un resultado sin mensaje | ✔ Corregido |
| PF-3 | El controlador del cliente mostraba `null` o vacío y limpiaba el formulario | ✔ Corregido |
| PF-4 | Canal `null` → `NullPointerException` al preparar la petición | ✔ Corregido |

**Primera ejecución (código sin corregir):** servidor 94 tests nuevos, 8 fallan (PF-1); cliente 57, 7 fallan (PF-2, PF-3 y PF-4).

**Resultado:** `mvn verify` → BUILD SUCCESS · 154 tests nuevos (94 servidor, 60 cliente) · 0 fallos · 0 deshabilitados · cobertura: todas las clases del CdU7 al 100 % de líneas; ramas al 100 % salvo `VentanaNotificarInforme` (83 %) y `RutasNotificacionInforme` (75 %).

---

### CdU23
**Modificar paciente (RF-16)** · [Ver implementación](Implementación-por-caso-de-uso#cdu23--modificar-paciente-rf-16) · Diseño: `docs/testing/CdU23-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Casos |
|---|---|---|---|
| Servidor | `ServicioModificacionPacientesImplCdU23Test` | Each use, pairwise, valores límite, decisiones, MC/DC | 98 |
| Servidor | `PacienteRepositorioCdU23Test` | Producto cartesiano, conjetura de errores | 12 |
| Servidor | `ControladorModificacionPacientesCdU23Test` | Each use (producto cartesiano) | 21 |
| Cliente | `ClienteModificacionPacientesHttpCdU23Test` | Each use, conjetura de errores | 37 |
| Cliente | `ControladorModificarPacienteImplCdU23Test` | Each use, decisiones, conjetura de errores | 22 |
| Cliente | `VentanaModificarPacienteCdU23Test` | Each use, pairwise, MC/DC | 39 |

Además, `RutasModificacionPacientesTest` (7 tests de integración de `GET` y `PUT /pacientes/{dni}`).

**Fallos encontrados:** ninguno. Con conjetura de errores se comprobó expresamente que un paciente borrado mientras se modifica da «no encontrado» y no se vuelve a crear, que un DNI con `../` no puede salir de `/pacientes/` en la URL, y que no se pueden guardar los datos de un paciente distinto al buscado.

**Resultado:** `mvn verify` → BUILD SUCCESS · 229 casos del CdU23 · cobertura de líneas: servidor 91 %, cliente 88 %

| Clase | Líneas | Ramas |
|---|---|---|
| `ServicioModificacionPacientesImpl` | 100 % | 100 % |
| `ControladorModificacionPacientes` | 100 % | sin ramas |
| `RutasModificacionPacientes` | 100 % | 100 % |
| `ControladorModificarPacienteImpl` | 100 % | 100 % |
| `ClienteModificacionPacientesHttp` | 89 % | 100 % |
| `VentanaModificarPaciente` | 88 % | 86 % |

`VentanaModificarPaciente.ConversorFecha` (lo que convierte el texto del calendario en fecha) se queda al 0 %, porque los tests ponen la fecha directamente en el calendario y no pasan por él. Queda pendiente para una tanda de pruebas posterior.

---

### CdU29
**Gestionar lista de espera (RF-20)** · [Ver implementación](Implementación-por-caso-de-uso#cu29--gestionar-lista-de-espera-rf-20) · Diseño: `docs/testing/CdU29-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Casos |
|---|---|---|---|
| Servidor | `ServicioListaEsperaImplCdU29Test` | Each use, pairwise y conjetura de errores (constructores, unión/orden de diagnósticas y seguimientos, validación de tipo/id/prioridad y delegación) | 11 |
| Servidor | `ControladorListaEsperaCdU29Test` | Each use, pairwise y conjetura de errores (datos nulos, éxito, datos inválidos, solicitud inexistente e `IllegalStateException`) | 6 |
| Servidor | `ServicioSolicitudesCdU29Test` | Pairwise y conjetura de errores sobre `setPrioridad` (cambio, prioridad igual, id inexistente e id vacío) | 4 |
| Servidor | `ServicioSolicitudSeguimientoCdU29Test` | Each use, pairwise y conjetura de errores (filtro de repeticiones pendientes, cambio, prioridad igual, id inexistente y datos inválidos) | 5 |
| Cliente | `ControladorGestionarListaEsperaImplCdU29Test` | Each use, pairwise y MC/DC de la condición de selección (constructores, selección/prioridad nulas, prioridad igual, éxito, rechazo, resultado nulo y error de comunicación) | 9 |
| Cliente | `ClienteListaEsperaHttpCdU29Test` | Pairwise y conjetura de errores sobre HTTP/JSON (200/400/500/418, cuerpo vacío o mal formado, `IOException`, constructores y URL) | 10 |
| Cliente | `VentanaGestionarListaEsperaCdU29Test` | Each use y decisión sobre el estado del botón (tabla, combo, `mostrarPrioridad`, `establecerEnviando` y callback de actualizar) | 1 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| — | No se han registrado fallos durante la ejecución de las pruebas del CU29. | — |

**Resultado:** `mvn verify` (raíz del proyecto, JDK 23 / Maven; ejecución desde una ruta sin `º` para evitar el problema conocido de JaCoCo descrito en `CdU22-diseno-pruebas.md`) → BUILD SUCCESS · 5.004 casos totales de la suite (2.825 servidor + 2.179 cliente), 0 fallos, 0 errores y 17 omitidos ajenos al CU29 · 46 casos del CU29 (26 servidor + 20 cliente) · 0 fallos, 0 errores, 0 omitidos. Cobertura (JaCoCo): servidor — `ServicioListaEsperaImpl` 100 % de líneas (24/24) y 81,8 % de ramas (9/11; una rama de la validación de `idSolicitud` y otra del `switch` de `TipoSolicitud`); `ControladorListaEspera` 92,3 % (12/13) y 100 % (2/2) (`cargarSolicitudPendientes` no ejercitado); `ServicioSolicitudesImpl` 95,1 % (39/41) y 82,1 % (23/28) (`listarSolicitudesPendientes` y ramas de `setPrioridad`/`solicitar` no cubiertas); `ServicioSolicitudSeguimientoImpl` 95,9 % (94/98) y 95,2 % (59/62) (ramas de `setPrioridad` y `generarRepeticiones`); `RutasListaEspera` 0 % (0/18, 0/4) por exclusión de pruebas unitarias e integración HTTP pendiente; `SolicitudPrueba`, `SolicitudSeguimiento`, `ResumenSolicitud`, `DatosSetPrioridad`, `ResultadoSetPrioridad`, `TipoSolicitud`, `PrioridadSolicitud` y excepciones del CU29 100 %. Cliente — `ControladorGestionarListaEsperaImpl` 87,1 % (27/31) y 83,3 % (10/12) (carga con error y `seleccionarSolicitud` no ejercitados); `ClienteListaEsperaHttp` 79,5 % (35/44) y 90 % (9/10) (constructor de una URL, `IOException` al serializar, `InterruptedException`, URL inválida y rama de cuerpo nulo no cubiertos); `VentanaGestionarListaEspera` 69,1 % (38/55) y 0 % (0/2) (getters, callbacks de recarga/selección, diálogos, `mostrarExito`/`mostrarError` y conversores de celda no ejecutados); DTOs y enums compartidos 100 %.

**Cobertura:** Cliente 86,5 % · Servidor 89,6 %

> Las clases `ServicioSolicitudesImpl` y `ServicioSolicitudSeguimientoImpl` son compartidas con otros casos de uso, por lo que parte de su cobertura procede de sus suites respectivas. La suite específica del CU29 no incluye `RutasListaEspera` ni los casos de carga/selección del controlador cliente previstos en el diseño; se reflejan como cobertura parcial.

---

# Iteración 5

---

### CdU30
**Gestionar prioridades (RF-21)** · [Ver implementación](Implementación-por-caso-de-uso#cdu30--gestionar-prioridades-rf-21) · Diseño: `docs/testing/CdU30-diseno-pruebas.md` · Issue #___

**Clases de prueba**
| Módulo | Clase | Técnica | Tests |
|---|---|---|---|
| Servidor | `ServicioGestionPrioridadesImplCdU30Test` | Each use, pairwise (PICT: 78 casos, 430 pares), valores límite (variante pesada en el motivo: 199/200/201), decisiones, MC/DC | 123 |
| Servidor | `CambioPrioridadRepositorioEnMemoriaCdU30Test` | Each use | 5 |
| Servidor | `CambioPrioridadRepositorioMySqlCdU30Test` | Each use, conjetura de errores | 7 |
| Servidor | `SolicitudRepositorioEnMemoriaCdU30Test` | Pairwise, decisiones, MC/DC (método atómico `cambiarPrioridadPendiente`) | 16 |
| Servidor | `SolicitudRepositorioMySqlCdU30Test` | Each use, valores límite (fecha null), conjetura de errores | 10 |
| Servidor | `SolicitudPruebaCdU30Test` | Each use | 5 |
| Servidor | `ServicioSolicitudesImplCdU30Test` | Each use | 3 |
| Servidor | `ControladorGestionPrioridadesCdU30Test` | Each use, valores límite (0, 1 y 2 resultados), decisiones | 13 |
| Cliente | `ControladorGestionarPrioridadesImplCdU30Test` | Each use, pairwise (PICT), valores límite, decisiones | 47 |
| Cliente | `ClienteGestionPrioridadesHttpCdU30Test` | Pairwise, conjetura de errores | 68 |
| Cliente | `VentanaGestionarPrioridadesCdU30Test` | Each use, pairwise, MC/DC | 20 |

Además, `RutasGestionPrioridadesTest` (13 tests de integración de `GET /solicitudes/prioridades` y `PUT /solicitudes/{idSolicitud}/prioridad`, que comprueban también que `GET /solicitudes/pendientes` del CdU25 sigue funcionando).

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PX-1 | Si otra operación citaba la solicitud entre la lectura y el guardado, el CdU30 la volvía a dejar PENDIENTE con la nueva prioridad y registraba el cambio (se podía citar dos veces) | ✔ Corregido |

**Primera ejecución (código sin corregir):** servidor 174 tests nuevos, 2 fallan (PX-1: SP-EU-24 y SP-PW-13); cliente 135, 0 fallan.

**Corrección:** nuevo método atómico `SolicitudRepositorio.cambiarPrioridadPendiente` (`UPDATE ... WHERE estado = 'PENDIENTE' AND prioridad = ?` en MySQL, `synchronized` en memoria), y la restauración de la SU-6 pasa a ser condicional. Se añaden 21 tests (SP-EU-25, MP, IP y QP).

**Resultado:** `mvn verify` → BUILD SUCCESS · servidor 3.279 tests (17 omitidos, de otros casos de uso) · cliente 2.449 tests · 0 fallos · 0 deshabilitados · 330 tests del CdU30 · reglas de JaCoCo cumplidas.

| Clase | Líneas | Ramas |
|---|---|---|
| `ServicioGestionPrioridadesImpl` | 100 % | 100 % |
| `ControladorGestionPrioridades` | 100 % | 100 % |
| `RutasGestionPrioridades` | 100 % | 88 % |
| `cambiarPrioridadPendiente` (memoria, default y MySQL) | 100 % | 100 % |
| `ControladorGestionarPrioridadesImpl` | 100 % | 100 % |
| `ClienteGestionPrioridadesHttp` | 95 % | 100 % |
| `VentanaGestionarPrioridades` | 85 % | 93 % |

Lo que falta son los diálogos de la ventana, el constructor que crea el `HttpClient` real y la lectura de variables de entorno del repositorio MySQL (excluidos en el diseño). La cobertura se ha medido en una copia del proyecto sin «º» en la ruta.

**Nota (D-021):** solo se gestionan las solicitudes diagnósticas PENDIENTES; las de seguimiento siguen en el CdU29.

---

### CdU34
**Configurar roles y permisos (RF-25)** · [Ver implementación](Implementación-por-caso-de-uso#cdu34--configurar-roles-y-permisos-rf-25) · Diseño: `docs/testing/CdU34-diseno-pruebas.md` · Issue #164

**Clases de prueba**
| Módulo | Clase | Técnica | Casos |
|---|---|---|---|
| Servidor | `ServicioRolesImplCdU34Test` | Each use, pairwise (PICT: 20 casos, 38 pares), valores límite, decisiones, MC/DC, conjetura de errores | 61 |
| Servidor | `RolRepositorioCdU34Test` | Each use, clases de equivalencia, conjetura de errores | 25 |
| Servidor | `ControladorRolesCdU34Test` | Producto cartesiano (operación × respuesta), decisiones | 18 |
| Cliente | `ClienteRolesHttpCdU34Test` | Each use, conjetura de errores | 20 |
| Cliente | `ControladorConfigurarRolesImplCdU34Test` | Each use, pairwise (PICT: 12 casos, 26 pares), decisiones | 27 |
| Cliente | `VentanaConfigurarRolesCdU34Test` | Each use, conjetura de errores | 13 |

Además, `RutasRolesTest` (7 tests de integración de `GET /roles` y de `PUT` y `DELETE /roles/{rol}/permisos`).

**Fallos encontrados**
| Id | Caso | Descripción | Estado |
|---|---|---|---|
| VB-1 | VB-EU-01 | Al cambiar de rol en la lista no se avisaba al controlador cuando la ventana no se estaba mostrando (`expected: <1> but was: <0>`). La ventana escuchaba el evento de acción de la `ComboBox`. | Corregido: ahora escucha su valor (`valueProperty`) |

Con conjetura de errores se comprobó además que:
- si un permiso no existe no se guarda ninguno;
- el administrador no puede quedarse sin la gestión de roles;
- configurar un rol no cambia los demás;
- un rol con `../` no puede salir de `/roles/` en la URL;
- con el idioma del sistema en turco (donde la «i» se pasa a mayúscula como «İ») se sigue reconociendo `medico`.

**Resultado:** `mvn verify` → BUILD SUCCESS · 164 casos del CdU34 · cobertura de líneas: servidor 91 %, cliente 88 %

| Clase | Líneas | Ramas |
|---|---|---|
| `ServicioRolesImpl` | 100 % | 100 % |
| `ControladorRoles` | 100 % | 100 % |
| `RutasRoles` | 100 % | sin ramas |
| `RolRepositorioEnMemoria` | 100 % | sin ramas |
| `ControladorConfigurarRolesImpl` | 100 % | 100 % |
| `ClienteRolesHttp` | 91 % | 100 % |
| `VentanaConfigurarRoles` | 84 % | 100 % |

Lo que queda sin cubrir son los diálogos de éxito y error de la ventana y algunas líneas de protección que nunca se ejecutan. El detalle está en el anexo C del diseño de pruebas.


---

### CdU8
**Comunicar incidencia (RF-05)** · [Ver implementación](Implementación-por-Caso-de-Uso#cdu8--comunicar-incidencia-rf-05) · Diseño: `docs/testing/CdU8-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Ejecuciones |
|---|---|---|---|
| Servidor | `ServicioIncidenciasImplCdU8Test` | Each use (8 + 5), pairwise (PICT: 30 casos), valores límite (4), decisiones, MC/DC y conjetura de errores (20), constructores (5) | 72 |
| Servidor | `ControladorIncidenciasCdU8Test` | Each use (una por respuesta del servicio), decisiones, constructor | 14 |
| Servidor | `RutasIncidenciasCdU8Test` | Integración con el servidor arrancado (200, 404, 400) | 3 |
| Cliente | `ClienteIncidenciasHttpCdU8Test` | Each use (10), pairwise (PICT: 21 casos), constructores (3) | 34 |
| Cliente | `ControladorComunicarIncidenciaImplCdU8Test` | Each use, decisiones y MC/DC, constructor | 14 |
| Cliente | `VentanaComunicarIncidenciaCdU8Test` | Each use y MC/DC de los campos, mostrar/limpiar y botones | 7 |

**Fallos y temas pendientes**
| Id | Descripción | Estado |
|---|---|---|
| PX-1 | Las incidencias se pierden al reiniciar el servidor (solo en memoria) | ⏸ Pendiente del equipo |
| PX-2 | Nadie puede todavía revisar ni cerrar una incidencia: siempre queda ABIERTA | ⏸ Pendiente: caso de uso del personal |

**Resultado:** primera ejecución (arnés local, sin ventana ni rutas) 134 correctas y 0 fallidas. `mvn clean verify` → BUILD SUCCESS, 0 fallos · cobertura del paquete `incidencia`: servidor 99 % instrucciones / 96 % ramas · cliente 96 % / 85 % · proyecto: servidor 78 % / 73 % (bajó por la eliminación de los tests antiguos) · cliente 86 % / 85 %.

---

### CdU6

**Notificar cita (RF-2)** · [Ver implementación](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/wiki/Implementaci%C3%B3n-por-Caso-de-Uso#cdu6--notificar-cita-rf-2) · Diseño: `docs/testing/CdU6-diseno-pruebas.md`

**Clases de prueba**

| Módulo   | Clase                                       | Técnica                                                  |
| -------- | ------------------------------------------- | -------------------------------------------------------- |
| Servidor | `ServicioReprogramacionCitasImplCdU6Test`   | Each use, clases de equivalencia, conjetura de errores   |
| Servidor | `RutasReprogramacionCitasCdU6Test`          | Integración HTTP local, clases de equivalencia           |
| Servidor | `ControladorReprogramacionCitasCdU26Test`   | Each use (integración con CdU26)                         |
| Cliente  | `ClienteReprogramacionCitasHttpCdU26Test`   | Each use, pairwise heredado                              |
| Cliente  | `ControladorReprogramarCitaImplCdU26Test`   | Each use                                                 |
| Cliente  | `VentanaReprogramarCitaCdU26Test`           | Each use                                                 |

**Fallos encontrados**

No constan fallos identificados mediante códigos PF/PX propios del CdU6. La corrección del tratamiento de errores internos de persistencia está comprobada mediante `RT-04`, pero no tiene un identificador formal de fallo.

**Resultado:** `xvfb-run -a mvn -B verify` → BUILD SUCCESS · servidor: 3.363 tests · cliente: 2.504 tests · .

**Informe completo:** `docs/testing/CdU6-diseno-pruebas.md`.

---

### CdU24
**Dar de baja paciente** · [Ver implementación](Implementación-por-caso-de-uso#cu24--dar-de-baja-paciente-rf-17) · Diseño: `docs/testing/CdU24-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Casos |
|---|---|---|---|
| Servidor | `ServicioPacientesImplCdU24Test` | Each use, valores límite y MC/DC (`dni == null \|\| dni.trim().isEmpty()`) | 18 |
| Servidor | `PacienteRepositorioEnMemoriaCdU24Test` | Each use, valores límite y conjetura de errores | 8 |
| Servidor | `PacienteRepositorioMySqlCdU24Test` | Each use, valores límite y conjetura de errores (`DataSource` nulo) | 9 |
| Servidor | `ControladorPacientesCdU24Test` | Each use y conjetura de errores (constructor con servicio nulo) | 7 |
| Servidor | `RutasPacientesCdU24Test` | Each use y conjetura de errores (integración HTTP DELETE `/pacientes/{dni}`) | 5 |
| Cliente | `ControladorBajaPacienteImplCdU24Test` | Each use, pairwise (modelo PICT), valores límite, decisión de DNI y constructor | 22 |
| Cliente | `ClientePacientesHttpCdU24Test` | Pairwise (modelo PICT), each use, MC/DC (`resultado == null`), valores límite y conjetura de errores | 15 |
| Cliente | `VentanaBajaPacienteCdU24Test` | Each use, valores límite/decisión del listener de DNI y conjetura de errores | 12 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| — | No se han registrado fallos durante la ejecución de las pruebas del CU24. | — |

**Resultado:** `mvn -pl servidor,cliente verify "-Dtest=*CdU24*Test" "-Dsurefire.failIfNoSpecifiedTests=false"` (ejecutado desde una ruta sin `º` mediante junction, por el problema conocido de JaCoCo descrito en `CdU22-diseno-pruebas.md`) → BUILD SUCCESS · 96 casos del CU24 (47 servidor + 49 cliente) · 0 fallos, 0 errores, 0 omitidos. Cobertura (JaCoCo, ejecución solo de las pruebas CU24): servidor — `ServicioPacientesImpl` 29,6 % de líneas (16/54) y 20,0 % de ramas (6/30) (solo se ejercita `darDeBaja`/constructor; el resto de métodos de la clase no pertenecen a CU24); `ControladorPacientes` 58,8 % de líneas (10/17) y sin ramas (solo `darDeBaja`); `RutasPacientes` 52,9 % (9/17) y 50,0 % (2/4) (solo la ruta DELETE); `PacienteRepositorioEnMemoria` 58,3 % (7/12) y 50,0 % (2/4) (solo `eliminar`); `PacienteRepositorioMySql` 17,1 % (12/70) y 11,1 % (2/18) (solo `eliminar`/constructor). Cliente — `ControladorBajaPacienteImpl` 100 % de líneas (46/46) y 100 % de ramas (20/20); `ClientePacientesHttp` 61,4 % (27/44) y 66,7 % (4/6) (solo `darDeBaja`/constructor; el resto de métodos HTTP no pertenecen a CU24); `VentanaBajaPaciente` 83,5 % (86/103) y 77,8 % (14/18) (los diálogos modales `confirmarBaja`/`mostrarExito`/`mostrarError` y algún camino de la conversión de fecha no se ejercitan en el test automatizado JavaFX).

**Cobertura:** Cliente 85,6 % · Servidor 80,2 %

> Las clases `ServicioPacientesImpl`, `ControladorPacientes`, `RutasPacientes`, `PacienteRepositorioEnMemoria`, `PacienteRepositorioMySql` y `ClientePacientesHttp` son compartidas con otros casos de uso; su cobertura reflejada proviene de la suite completa.

---

# Iteración 6

---

#CdU35

# Informes de pruebas

## 1. Objetivo

Esta página recoge los resultados de las ejecuciones de pruebas del proyecto, organizados por iteración y caso de uso.

Se incluyen los resultados de Surefire y JaCoCo, indicando el número de pruebas ejecutadas, fallos, errores, pruebas omitidas y cobertura obtenida en cada módulo.

El objetivo es mantener un seguimiento de la evolución de la calidad del software y comprobar el cumplimiento del umbral mínimo del **75 % de cobertura de sentencias** establecido para la práctica.

## 2. Herramientas utilizadas

Para la ejecución y generación de informes se utilizan las siguientes herramientas:

| Herramienta     | Finalidad                                                              |
| --------------- | ---------------------------------------------------------------------- |
| JUnit 6         | Diseño y ejecución de pruebas unitarias.                               |
| Maven Surefire  | Ejecución y generación de informes de pruebas.                         |
| JaCoCo          | Medición de cobertura de sentencias y ramas.                           |
| Maven           | Compilación, verificación y generación de informes.                    |
| GitHub Actions  | Ejecución automatizada de las pruebas durante la integración continua. |

Los informes se generan mediante Maven y se almacenan en los directorios `target/site` de los módulos correspondientes.

Comandos utilizados:

```bash
mvn verify
```

Para generar también los informes del sitio:

```bash
mvn verify site
```

## 3. Resumen de resultados por iteración

Los resultados se incorporan progresivamente conforme se completan los casos de uso y sus correspondientes pruebas.

| Fecha      | Caso de uso                                | Referencia                                                                       | Resultado     |
| ---------- | ------------------------------------------ | -------------------------------------------------------------------------------- | ------------- |
| 08/12/2026 | CdU35 – Auditoría de actividades y accesos | [PR #190](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/pull/190)     | BUILD SUCCESS |

## 4. Resultados detallados – CdU35

**Caso de uso:** CdU35 – Auditar actividades y acceso a datos.  
**Requisito:** RF-26.  
**Pull Request:** [PR #190](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/pull/190)  
**Commit de referencia:** `ffc13d1a7453318091cf0f32672c6db980c74174`  
**Fecha de ejecución documentada:** 08/12/2026.

### 4.1. Resultados de Surefire

La ejecución de `mvn clean verify` finalizó correctamente.

| Módulo       | Total de pruebas | Fallos | Errores | Omitidas |
| ------------ | ---------------: | -----: | ------: | -------: |
| Servidor     | 3.510            | 0      | 0       | 17       |
| Cliente      | 2.571            | 0      | 0       | 0        |
| **Total**    | **6.081**        | **0**  | **0**   | **17**   |

No se produjeron fallos ni errores durante la ejecución documentada.

Las 17 pruebas omitidas corresponden al módulo servidor. No se registraron pruebas omitidas en el cliente.

**Resultado global:** `BUILD SUCCESS`.

### 4.2. Cobertura JaCoCo

La cobertura global de líneas obtenida es la siguiente:

| Módulo   | Líneas cubiertas | Líneas totales | Cobertura |
| -------- | ---------------: | -------------: | --------: |
| Servidor | 3.418            | 4.032          | 84,77 %   |
| Cliente  | 4.146            | 4.851          | 85,47 %   |

Ambos módulos superan el umbral mínimo del 75 % de cobertura de sentencias.

### 4.3. Cobertura de las clases principales de CdU35

| Módulo   | Clase                       | Líneas cubiertas | Cobertura |
| -------- | --------------------------- | ---------------: | --------: |
| Servidor | `FiltroAuditoriaHttp`       | 159/171          | 93,0 %    |
| Servidor | `RutasAuditoria`            | 26/29            | 89,7 %    |
| Servidor | `AuditoriaRepositorioMySql` | 92/109           | 84,4 %    |
| Cliente  | `ClienteAuditoriaHttp`      | 50/63            | 79,4 %    |
| Cliente  | `ControladorAuditoriaImpl`  | 53/63            | 84,1 %    |
| Cliente  | `VentanaAuditoria`          | 90/108           | 83,3 %    |

Las clases principales de la funcionalidad presentan una cobertura superior al 75 %.

### 4.4. Cobertura de ramas

La cobertura de ramas debe recogerse de los informes JaCoCo de cada módulo.

| Módulo   | Cobertura de ramas                                                |
| -------- | ----------------------------------------------------------------- |
| Servidor | Pendiente de incorporar el porcentaje exacto del informe JaCoCo. |
| Cliente  | Pendiente de incorporar el porcentaje exacto del informe JaCoCo. |

No se incluyen porcentajes estimados, ya que deben corresponder a los valores reales del informe generado por Maven.

### 4.5. Diseño y técnicas de prueba

El diseño de pruebas de CdU35 se encuentra en:

`docs/testing/CdU35-diseno-pruebas.md`

Se han utilizado las siguientes técnicas y estrategias:

- Clases de equivalencia.
- Conjetura de errores.
- Pruebas de integración HTTP.
- Pruebas de persistencia.
- Pruebas de autorización.
- Pruebas de tratamiento de errores.
- Pruebas de comunicación cliente-servidor.
- Matriz de cobertura de rutas funcionales.

La matriz de rutas se encuentra en:

`docs/testing/CdU35-matriz-cobertura-auditoria.md`

Contiene 48 rutas funcionales y una ruta sintética adicional. Las pruebas realizan peticiones HTTP reales contra un servidor Javalin y comprueban el registro de eventos de inicio y finalización.

También se comprueba que los detalles de auditoría no contienen datos clínicos del cuerpo de las peticiones.

### 4.6. Fallos detectados y corregidos

Durante el desarrollo y la ampliación de las pruebas se han contemplado distintos escenarios de error:

| Escenario                                  | Comportamiento esperado                                                                 |
| ------------------------------------------ | --------------------------------------------------------------------------------------- |
| Fallo al guardar el evento inicial         | Se interrumpe la petición y se devuelve HTTP 503.                                       |
| Fallo al guardar el evento final           | Se devuelve HTTP 503 y se indica que la operación funcional podría haberse aplicado.    |
| Consulta sin identidad autenticada         | Se devuelve HTTP 401.                                                                   |
| Consulta sin permiso de auditoría          | Se devuelve HTTP 403.                                                                   |
| Error de persistencia SQL                  | Se gestiona el error y se revierte la transacción correspondiente.                      |
| Respuesta HTTP de error en el cliente      | El cliente no interpreta la respuesta como una operación satisfactoria.                 |
| Respuesta JSON inválida                    | Se gestiona el error de comunicación o conversión.                                      |

No quedan fallos de pruebas abiertos en la ejecución documentada de CdU35.

### 4.7. Incidencias y observaciones

Se mantienen las siguientes observaciones, que no impiden el resultado satisfactorio de las pruebas:

- `ControladorAltaPacienteImpl`, correspondiente al CdU22, presenta una cobertura inferior al umbral de su comprobación específica. No pertenece al alcance de CdU35.
- El POM raíz conserva un aviso preexistente por declaraciones duplicadas de Surefire.
- La identidad autenticada y la integración de la consulta administrativa con la navegación quedan pendientes de CdU38.
- La inmutabilidad debe reforzarse en el despliegue mediante permisos MySQL restringidos.
- Si existe una tabla de auditoría antigua, será necesaria una migración específica.

Estas observaciones están documentadas y no se consideran fallos de las pruebas ejecutadas para CdU35.

## 5. Evidencias de ejecución

Se deben adjuntar las siguientes evidencias a la página:

| Evidencia | Contenido                                                  |
| --------- | ---------------------------------------------------------- |
| Captura 1 | Resultado de `mvn clean verify` con `BUILD SUCCESS`.       |
| Captura 2 | Informe Surefire del módulo servidor.                      |
| Captura 3 | Informe Surefire del módulo cliente.                       |
| Captura 4 | Informe JaCoCo global del servidor.                        |
| Captura 5 | Informe JaCoCo global del cliente.                         |
| Captura 6 | Cobertura de las clases principales de CdU35.              |
| Captura 7 | Ejecución satisfactoria de GitHub Actions para la PR.      |

Los informes locales de Maven se encuentran en:

- `servidor/target/site/jacoco/index.html`
- `cliente/target/site/jacoco/index.html`
- `servidor/target/surefire-reports/`
- `cliente/target/surefire-reports/`

## 6. Referencias

- [Pull Request #190 – Implementación CdU35](https://github.com/CarlosMartinezCerro/ISO26-ISO2-3B2.03/pull/190)
- `docs/testing/CdU35-diseno-pruebas.md`
- `docs/testing/CdU35-matriz-cobertura-auditoria.md`
- `servidor/src/test/`
- `cliente/src/test/`

---

## 7. Conclusión

La ejecución documentada de CdU35 finaliza correctamente, con 6.081 pruebas ejecutadas, ningún fallo y ningún error. Los dos módulos superan el umbral mínimo del 75 % de cobertura de líneas.

Las pruebas verifican tanto el comportamiento de los componentes individuales como la integración HTTP del filtro de auditoría, la persistencia y la consulta de registros.

Las dependencias pendientes relacionadas con la identidad autenticada y la configuración de permisos de despliegue quedan documentadas para su tratamiento en las iteraciones correspondientes.

---

## CdU21
**Consultar estadísticas de mis solicitudes (RF-14)** · [Ver implementación](Implementación-por-Caso-de-Uso#cdu21--consultar-estadísticas-de-mis-solicitudes-rf-14) · Diseño: `docs/testing/CdU21-diseno-pruebas.md` · Issues #191, #192, #193 · PR #194

**Clases de prueba**
| Módulo | Clase | Técnica | Tests |
|---|---|---|---|
| Servidor | `ServicioEstadisticasMedicoImplCdU21Test` | Each use, pairwise (PICT), valores límite, conjetura, decisiones, MC/DC | 54 |
| Servidor | `ControladorEstadisticasMedicoCdU21Test` | Each use, decisiones | 7 |
| Servidor | `RutasEstadisticasMedicoCdU21Test` | Each use, conjetura de errores | 17 |
| Cliente | `ControladorEstadisticasMedicoImplCdU21Test` | Each use, valores límite, decisiones, MC/DC | 19 |
| Cliente | `ClienteEstadisticasMedicoHttpCdU21Test` | Each use, conjetura de errores | 20 |
| Cliente | `VentanaEstadisticasMedicoCdU21Test` | Each use, valores límite | 14 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PF-1 | Una cita anterior a su solicitud daba una espera negativa y bajaba la media | ✔ Corregido |

**Primera ejecución (código sin corregir):** servidor 78 tests nuevos, 3 fallan (PF-1); cliente 53, ninguno falla.

**Resultado:** `mvn verify` → BUILD SUCCESS · 131 tests nuevos (78 servidor, 53 cliente) · 0 fallos · 0 deshabilitados · cobertura: todas las clases del CdU21 al 100 % de líneas y ramas.

---

## CdU32
**Generar informes operativos (RF-23)** · [Ver implementación](Implementación-por-caso-de-uso#cdu32--generar-informes-operativos-rf-23) · Diseño: `docs/testing/CdU32-diseno-pruebas.md` · Issue #195

**Clases de prueba**
| Módulo | Clase | Técnica | Casos |
|---|---|---|---|
| Servidor | `ServicioInformesOperativosImplCdU32Test` | Clases de equivalencia, valores límite, each use, producto cartesiano (20), decisiones, MC/DC, conjetura de errores | 59 |
| Servidor | `ControladorInformesOperativosCdU32Test` | Each use | 4 |
| Cliente | `ClienteInformesOperativosHttpCdU32Test` | Each use, valores límite, conjetura de errores | 12 |
| Cliente | `FormatoInformeOperativoCdU32Test` | Pairwise (PICT: 9 casos, 37 pares), each use, valores límite | 15 |
| Cliente | `ControladorGenerarInformeImplCdU32Test` | Each use, MC/DC | 9 |
| Cliente | `VentanaInformesOperativosCdU32Test` | Clases de equivalencia, each use | 9 |

Además, `RutasInformesOperativosTest` (4 tests de integración de `GET /informes-operativos`).

**Fallos encontrados:** ninguno. Con conjetura de errores se comprobó además que:
- no se divide por cero sin agendas o sin citas;
- la ocupación no pasa del 100 % aunque haya dos citas a la misma hora;
- una cita anterior a su solicitud cuenta como espera 0;
- un mismo motivo escrito con espacios cuenta una sola vez;
- generar el informe no cambia ningún dato;
- la ventana no acepta el 29/02 de un año no bisiesto.

**Resultado:** `mvn verify` → BUILD SUCCESS · 108 casos del CdU32 · cobertura de líneas: servidor 89 %, cliente 88 %

| Clase | Líneas | Ramas |
|---|---|---|
| `ServicioInformesOperativosImpl` | 100 % | 100 % |
| `ControladorInformesOperativos` | 100 % | sin ramas |
| `RutasInformesOperativos` | 100 % | sin ramas |
| `ControladorGenerarInformeImpl` | 100 % | 100 % |
| `FormatoInformeOperativo` | 100 % | 100 % |
| `ClienteInformesOperativosHttp` | 93 % | 100 % |
| `VentanaInformesOperativos` | 89 % | 83 % |

Lo que queda sin cubrir es:
- el diálogo de error de la ventana;
- el conversor de fechas del calendario desplegable, porque los tests escriben la fecha a mano;
- el constructor del cliente HTTP que se conecta de verdad al servidor.

El detalle está en el anexo C del diseño de pruebas.

---

## CdU31
**Gestionar huecos de agenda (RF-22)** · [Ver implementación](Implementación-por-Caso-de-Uso#cdu31--gestionar-huecos-de-agenda-rf-22) · Diseño: `docs/testing/CdU31-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Ejecuciones |
|---|---|---|---|
| Servidor | `ServicioHuecosAgendaImplCdU31Test` | Each use (8), pairwise (PICT: 24 casos), valores límite (13), decisiones (13 + 8 + 9), MC/DC (13), conjetura de errores, constructores | 100 |
| Servidor | `BloqueoHuecoCdU31Test` | MC/DC del solapamiento (8), conjetura de errores, repositorio | 11 |
| Servidor | `CitasEnHuecoBloqueadoCdU31Test` | PX-3: asignar (CdU25) y reprogramar (CdU26) dentro y fuera del hueco bloqueado, regresión | 12 |
| Servidor | `ControladorHuecosAgendaCdU31Test` | Each use (un caso por código HTTP), valores límite de fecha y hora, decisiones, constructor | 28 |
| Servidor | `RutasHuecosAgendaCdU31Test` | Integración con el servidor arrancado (200, 403, 404, 409, 400) | 3 |
| Cliente | `ClienteHuecosAgendaHttpCdU31Test` | Each use, decisiones, MC/DC, constructores | 16 |
| Cliente | `ControladorGestionarHuecosImplCdU31Test` | Each use, decisiones y MC/DC de las tres acciones, constructor | 25 |
| Cliente | `VentanaGestionarHuecosCdU31Test` | Valores límite de la fecha, selección, detalle, mostrar/limpiar y botones | 14 |

**Fallos y temas pendientes**
| Id | Descripción | Estado |
|---|---|---|
| PX-3 (CdU28) | El CdU25 y el CdU26 no comprobaban los huecos de la agenda | ✔ Corregido para los huecos bloqueados (D-027) |
| PX-4 | Los bloqueos se pierden al reiniciar el servidor (solo en memoria, como las agendas) | ⏸ Pendiente del equipo |
| PX-5 | Al cerrar una agenda (CdU28) sus bloqueos se quedan guardados | ⏸ Pendiente del equipo |

**Resultado:** primera ejecución (ejecutor local, sin ventana ni rutas) 192 correctas y 0 fallidas. `mvn clean verify` → BUILD SUCCESS · servidor 3715 tests, cliente 2686, 0 fallos · reglas de JaCoCo cumplidas · cobertura: servidor 83 % instrucciones / 76 % ramas (paquete `cita` 92 % / 88 %) · cliente 87 % / 83 %.

---

## CdU33
**Configurar parámetros (RF-24)** · [Ver implementación](Implementación-por-caso-de-uso#cdu33--configurar-parámetros-rf-24) · Diseño: `docs/testing/CdU33-diseno-pruebas.md` · Issue #___

**Clases de prueba**
| Módulo | Clase | Técnica | Tests |
|---|---|---|---|
| Servidor | `ServicioConfiguracionImplCdU33Test` | Each use, pairwise (PICT: SH 96 casos y 290 pares, SA 49, SM 28), valores límite (variante pesada en la duración: 9/10/11 y 59/60/61, y en el nombre: 99/100/101), decisiones, MC/DC | 213 |
| Servidor | `ParametrosRepositorioEnMemoriaCdU33Test` | Each use | 8 |
| Servidor | `ParametrosRepositorioMySqlCdU33Test` | Each use, conjetura de errores, decisiones, MC/DC | 16 |
| Servidor | `CatalogoTiposPruebaConfigurableCdU33Test` | Each use, decisiones, MC/DC | 8 |
| Servidor | `ParametrosSistemaCdU33Test` | Each use, decisiones | 10 |
| Servidor | `ParametrosConfiguradosCdU33Test` | Each use (CdU12, CdU13, CdU26 y CdU28 con la configuración) | 13 |
| Servidor | `ControladorConfiguracionCdU33Test` | Each use | 17 |
| Cliente | `ControladorConfigurarParametrosImplCdU33Test` | Each use, pairwise (PICT), valores límite, decisiones | 91 |
| Cliente | `ClienteConfiguracionHttpCdU33Test` | Each use, pairwise, conjetura de errores | 68 |
| Cliente | `VentanaConfigurarParametrosCdU33Test` | Each use, pairwise, valores límite, decisiones, MC/DC | 50 |

Además, `RutasConfiguracionTest` (15 tests de integración de `/parametros`, `/parametros/horario` y `/parametros/tipos-prueba`, que comprueban también que `GET /pruebas-disponibles` del CdU12 usa el catálogo configurado).

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PX-1 | Los nombres de los tipos de prueba se comparaban sin quitar las tildes: «Ecografia» no se reconocía como «Ecografía», y en MySQL un alta así modificaba otro tipo sin avisar | ✔ Corregido |
| PX-2 | Con la tabla `tipo_prueba` vacía se mostraban los 5 tipos por defecto, pero desaparecían al dar de alta el primero | ✔ Corregido |
| PX-3 | Se sospechaba que un tipo con «/» no se podría modificar por la URL; la prueba demostró que Javalin descodifica `%2F` y funciona | — Descartado (no es un fallo) |

**Primera ejecución (código sin corregir):** servidor 299 tests nuevos, 9 fallan (7 de PX-1 y 2 de PX-3); cliente 209, 0 fallan.

**Correcciones:** `TipoPrueba.normalizar` quita las tildes (`Normalizer` NFD), y `ParametrosRepositorioMySql.guardarTipoPrueba` guarda antes los tipos por defecto si la tabla está vacía (2 tests nuevos). En los oráculos se corrigió el formato de las horas del JSON (`"08:00:00"`), que no era un fallo del código.

**Resultado:** `mvn verify` → BUILD SUCCESS · servidor 3.861 tests (17 omitidos, de otros casos de uso) · cliente 2.840 tests · 0 fallos · 0 deshabilitados · 509 tests del CdU33 · reglas de JaCoCo cumplidas.

| Clase | Líneas | Ramas |
|---|---|---|
| `ServicioConfiguracionImpl` | 100 % | 100 % |
| `CatalogoTiposPruebaConfigurable` | 100 % | 100 % |
| `ControladorConfiguracion` | 100 % | 100 % |
| `RutasConfiguracion` | 100 % | 80 % |
| `ParametrosRepositorioMySql` | 85 % | 71 % |
| `ControladorConfigurarParametrosImpl` | 100 % | 100 % |
| `ClienteConfiguracionHttp` | 94 % | 100 % |
| `VentanaConfigurarParametros` | 90 % | 93 % |

Lo que falta son los diálogos de la ventana, los constructores que leen variables de entorno o crean un `HttpClient` real y la rama de cuerpo mal formado en las rutas de tipos de prueba (excluidos en el diseño). La cobertura se ha medido en una copia del proyecto sin «º» en la ruta.

---

## CdU39
**Guardar informe local (RF-11)** · [Ver implementación](Implementación-por-caso-de-uso#cdu39--guardar-informe-local) · Diseño: `docs/testing/CdU39-diseno-pruebas.md` · Issue #___

**Clases de prueba**
| Módulo | Clase | Técnica | Tests |
|---|---|---|---|
| Cliente | `ControladorGuardarInformeLocalImplCdU39Test` | Each use (30), pairwise (PICT: CG 49 casos y 989 pares; CD 15), valores límite (DNI vacío / 1 carácter), conjetura de errores, decisiones, MC/DC, constructor, integración con el almacén real (5) | 93 |
| Cliente | `AlmacenInformesLocalJsonCdU39Test` | Each use (19), pairwise (PICT: AG 24 casos y 54 pares), valores límite (variante pesada en la longitud del nombre: 254/255/256), conjetura de errores, decisiones, MC/DC. Todo en `@TempDir` | 41 |
| Cliente | `VentanaGuardarInformeLocalCdU39Test` | Each use, pairwise (fecha × confirmación, 36), valores límite de la fecha (29/02, 30/02, 31/04, 31/12, 32/12, 00/12, mes 13), decisiones, MC/DC | 46 |

El CdU39 es solo de cliente: no tiene tests de servidor ni de rutas.

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PX-8 | La fecha se leía con el estilo `SMART`: `29/02/2026` o `31/04/2026` se convertían en silencio en otro día | ✔ Corregido |
| PX-9 | `limpiar()` no reponía la fecha de hoy si el texto escrito no se había confirmado | ✔ Corregido |
| PX-10 | Al confirmar una fecha mal escrita, JavaFX vaciaba el campo: el médico perdía lo escrito y veía «falta la fecha» en vez del aviso de formato | ✔ Corregido |
| PX-11 | Si el destino era una carpeta, se le añadía `.json` y se creaba un fichero hermano en lugar de dar error | ✔ Corregido |

**Primera ejecución (código sin corregir):** cliente 179 tests nuevos, 14 fallan (6 de PX-8, 5 de PX-10, 1 de PX-9, 1 de PX-11 y 1 de oráculo).

**Correcciones:**
- `VentanaGuardarInformeLocal` lee la fecha con `dd/MM/uuuu` y `ResolverStyle.STRICT`, conserva el texto de una fecha no válida al confirmar y repone la fecha en el editor al limpiar.
- `AlmacenInformesLocalJson` rechaza un destino que es una carpeta antes de añadir la extensión (1 test nuevo).
- En los oráculos, los casos de fecha ponen antes otra fecha en el campo, para que el resultado no dependa del día en que se ejecutan. No era un fallo del código.

**Resultado:** `mvn test` → BUILD SUCCESS · servidor 3.939 tests (17 omitidos, de otros casos de uso) · cliente 3.073 tests · 0 fallos · 0 deshabilitados · 180 tests del CdU39.

| Clase | Líneas | Ramas |
|---|---|---|
| `ControladorGuardarInformeLocalImpl` | 100 % | 100 % |
| `ErrorGuardadoLocalException` | 100 % | — |
| `VentanaGuardarInformeLocal` | 88 % | 70 % |
| `AlmacenInformesLocalJson` | 77 % | 60 % |

Lo que falta son el `FileChooser` y los diálogos de la ventana, el movimiento no atómico y los `catch` del almacén que no se pueden provocar de forma portable (excluidos en el apartado 2 del diseño).

## CdU36
**Generar estadísticas (RF-28)** · [Ver implementación](Implementación-por-caso-de-uso#cdu36--generar-estadísticas-rf-28) · Diseño: `docs/testing/CdU36-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Casos |
|---|---|---|---|
| Servidor | `ServicioEstadisticasImplCdU36Test` | Each use, pairwise, MC/DC y conjetura de errores (constructor, consolidación por subsistema, mapas/valores nulos, aislamiento de fallos y combinaciones de dependencias) | 28 |
| Servidor | `ControladorEstadisticasCdU36Test` | Each use, cobertura de decisiones y MC/DC (avisos null/vacíos/con contenido, excepción del servicio y resultado null) | 9 |
| Servidor | `RutasEstadisticasCdU36Test` | Each use, pairwise y conjetura de errores (registro de ruta, app null, resultado correcto/incorrecto y respuesta null del controlador) | 5 |
| Servidor | `EstadisticasCdU36Test` | Each use, pairwise y conjetura de errores (copia defensiva/inmutabilidad, colecciones null y rechazo de null internos) | 7 |
| Servidor | `ResultadoEstadisticasCdU36Test` | Each use (factoría `error`, conservación de mensaje y mensaje null) | 2 |
| Cliente | `ControladorEstadisticasImplCdU36Test` | Each use, pairwise y MC/DC (carga correcta, resultado null/incorrecto, mensaje ausente, estadísticas null, error de comunicación y excepción inesperada con `finally`) | 14 |
| Cliente | `ClienteEstadisticasHttpCdU36Test` | Each use, pairwise, MC/DC y conjetura de errores (URL normalizada, GET, JSON válido/inválido, propiedades desconocidas, IOException, URL inválida e interrupción) | 18 |
| Cliente | `EstadisticasCdU36Test` | Each use, pairwise y conjetura de errores (copia defensiva, colecciones null y rechazo de null internos) | 7 |
| Cliente | `ResultadoEstadisticasCdU36Test` | Each use (conservación de campos) | 1 |
| Cliente | `VentanaEstadisticasCdU36Test` | Each use, pairwise y conjetura de errores sobre JavaFX (acción del botón, carga, renderizado de estadísticas/parciales, avisos, acción null, estadísticas null y diálogo de error) | 20 |

**Fallos encontrados**
| Id | Descripción | Estado |
|---|---|---|
| PX-1 | Con mapa de prioridades vacío o parcial, `VentanaEstadisticas` mostraba "No disponible" para claves ausentes en lugar de `0`; el oráculo esperaba `0` y reservar "No disponible" solo para mapa null. | ✔ Corregido (Fase 3, ver `CdU36-diseno-pruebas.md`) |

**Resultado:** `mvn verify -pl servidor,cliente` → BUILD SUCCESS (JDK 23 / Maven 3.9.16, Windows 11) · 2.613 casos totales del cliente y suite completa de servidor en la verificación completa, 0 fallos, 0 errores, 0 omitidos · 111 casos del CdU36 (51 servidor + 60 cliente) ejecutados con `-Dtest=*CdU36*Test`, 0 fallos, 0 errores, 0 omitidos; los logs ERROR/stack traces observados en servidor corresponden a escenarios de error provocados por las propias pruebas. Cobertura (JaCoCo, medida con la suite del CdU36 y agente JaCoCo): servidor — `ServicioEstadisticasImpl` 100 % de líneas (71/71) y 100 % de ramas (10/10); `ControladorEstadisticas` 100 % (12/12) y 100 % (4/4); `RutasEstadisticas` 100 % (9/9) y 100 % (2/2); `Estadisticas` 100 % (5/5) y 100 % (6/6); `ResultadoEstadisticas` 100 % (2/2); `PuntuacionMedia` y `PuntuacionMedico` 100 % (records de datos). Cliente — `ControladorEstadisticasImpl` 100 % (16/16) y 100 % (10/10); `ClienteEstadisticasHttp` 100 % (27/27) y 100 % (6/6); `VentanaEstadisticas` 100 % de líneas (127/127) y 88,1 % de ramas (37/42, ramas no ejercitadas en rutas internas de JavaFX/ramificación residual del renderizado); `Estadisticas` 100 % (5/5) y 100 % (6/6); `ResultadoEstadisticas` 100 % (1/1); `ErrorComunicacionException`, `PuntuacionMedia` y `PuntuacionMedico` 100 %.

**Cobertura:** Cliente 84,77 % · Servidor  61,85 %

> Las clases `ServicioPacientesImpl`, `ControladorPacientes`, `RutasPacientes`, `PacienteRepositorioEnMemoria`, `PacienteRepositorioMySql` y `ClientePacientesHttp` son compartidas con otros casos de uso; su cobertura reflejada proviene de la suite completa. La confirmación y avisos modales de `VentanaBajaPaciente` quedan fuera del test automatizado por requerir interacción JavaFX modal.

# Iteración 7

---

## CdU37
**Registrar admisión (RF-27)** · [Ver implementación](Implementación-por-Caso-de-Uso#cdu37--registrar-admisión-rf-27) · Diseño: `docs/testing/CdU37-diseno-pruebas.md`

**Clases de prueba**
| Módulo | Clase | Técnica | Ejecuciones |
|---|---|---|---|
| Servidor | `ServicioAdmisionImplCdU37Test` | Each use (21), pairwise (18 casos, 149 pares), valores límite (8), MC/DC (4), decisiones (6), conjetura de errores (6), consulta (3), constructores (6) | 72 |
| Servidor | `AdmisionRepositorioEnMemoriaCdU37Test` | Each use, conjetura de errores (claves, null, 8 hilos a la vez) | 8 |
| Servidor | `SistemaAdmisionSimuladoCdU37Test` | Each use, valores límite del día | 4 |
| Servidor | `ControladorAdmisionesCdU37Test` | Each use (un caso por código HTTP), valores límite de la fecha y del mensaje, constructor | 22 |
| Servidor | `RutasAdmisionesCdU37Test` | Integración con el servidor arrancado (200, 404, 409, 400) | 3 |
| Cliente | `ClienteAdmisionesHttpCdU37Test` | Each use, conjetura de errores, constructores | 16 |
| Cliente | `ControladorRegistrarAdmisionImplCdU37Test` | Each use, decisiones y MC/DC, sin conexión, constructor | 18 |
| Cliente | `VentanaRegistrarAdmisionCdU37Test` | Valores límite de la fecha y del mensaje, campos, mostrar/limpiar y botones | 13 |

**Fallos y temas pendientes**
| Id | Descripción | Estado |
|---|---|---|
| PX-1 | Las admisiones se pierden al reiniciar el servidor (solo en memoria) | ⏸ Pendiente del equipo |
| PX-2 | Si dos administrativos admiten la misma cita a la vez, el hospital recibe dos avisos (solo se guarda uno) | ⏸ Pendiente: anular en el sistema real |
| PX-3 | Si falla el guardado después de avisar al hospital, el episodio no consta aquí | ⏸ Pendiente: anular en el sistema real |

**Resultado:** primera ejecución (ejecutor local, sin ventana ni rutas) 140 correctas y 0 fallidas. `mvn clean verify` → BUILD SUCCESS · servidor 4269 tests, cliente 3040, 0 fallos · reglas de JaCoCo cumplidas · cobertura: servidor 85 % instrucciones / 78 % ramas (paquete `admision` 99 % / 96 %) · cliente 87 % / 84 % (paquete `admision` 96 % / 100 %).

---
# CdU38 — Iniciar sesión (`RF-27`)

[Ver implementación](#) · **Diseño:** `docs/testing/CdU38-diseno-pruebas.md` · **Issue:** `#214`

## Clases de prueba

| Módulo | Clase | Técnica | Tests |
| :--- | :--- | :--- | :---: |
| Servidor | `AutenticacionCdU38Test` | *Each use*: autenticación correcta e incorrecta, cuenta inexistente y deshabilitada; pruebas de credenciales y hash; sesiones aisladas, recuperación e invalidación; expiración mediante reloj controlable (31 minutos); integración HTTP de inicio y cierre de sesión, cookies y autorización. | 4 |
| Servidor | `PropiedadCitasCdU38Test` | Integración HTTP con Javalin y repositorios en memoria; pruebas de propiedad de citas, confirmación, cancelación y cambio; valores propios y ajenos, intentos de suplantación y acceso sin sesión; comprobación de los efectos sobre los datos. | 4 |
| Cliente | `AplicacionClientePermisosTest` | Pruebas unitarias de decisiones: asociación de CdU32 con `GENERAR_INFORMES_OPERATIVOS` y CdU37 con `GESTIONAR_PACIENTES`. | 2 |

Las pruebas específicas de CdU38 comprueban tanto el funcionamiento de la autenticación y las sesiones como su integración con la autorización de operaciones sobre citas y los permisos visibles en el cliente.

## Fallos encontrados

| Id | Descripción | Estado |
| :--- | :--- | :---: |
| `CDU38-001` | Las rutas de confirmación, cancelación y cambio de citas utilizaban el DNI recibido en el cuerpo de la petición sin contrastarlo con la identidad autenticada. Un paciente podía intentar operar sobre citas ajenas. | ✔️ Corregido |
| `CDU38-002` | `AplicacionCliente.permisoMenu` no asociaba CdU32 ni CdU37 con sus permisos correspondientes, por lo que las opciones podían quedar ocultas para usuarios autorizados. | ✔️ Corregido |

### Correcciones realizadas
* `RutasConfirmacionCitas`, `RutasCancelacionCitasPaciente` y `RutasCambioCitas` utilizan la identidad autenticada de la sesión para determinar el DNI del paciente. Si se envía un DNI distinto, la petición se rechaza con `HTTP 403`.
* `GestorSesiones` permite inyectar un `Clock`, manteniendo el constructor original. Esto permite probar la expiración sin esperas reales.
* `AplicacionCliente.permisoMenu` incorpora las asociaciones de CdU32 y CdU37.
* Se añade `PropiedadCitasCdU38Test` para comprobar mediante peticiones HTTP que un paciente no puede confirmar, cancelar ni solicitar cambios sobre citas de otro paciente.
* Se amplían las pruebas de `AutenticacionCdU38Test` con la expiración de sesiones y se incorpora `AplicacionClientePermisosTest` para verificar los permisos del menú.

## Resultados y cobertura

> **Ejecución:** `mvn clean verify` → `BUILD SUCCESS`  
> **Resumen:** Servidor: `4.277` tests (`17` omitidos) · Cliente: `3.042` tests · `0` fallos · `0` errores (**Total:** `7.319` tests ejecutados).

### Cobertura global JaCoCo

| Módulo | Líneas | Ramas |
| :--- | :---: | :---: |
| Servidor | 84,26 % | 72,80 % |
| Cliente | 85,54 % | 82,49 % |

*Estas cifras corresponden a los módulos completos, no exclusivamente a las clases de CdU38. Las reglas globales de JaCoCo se cumplieron. Se mantiene una advertencia heredada de CdU22 en `ControladorAltaPacienteImpl` (68 % de líneas y 50 % de ramas), que no corresponde a este caso de uso.*

## Limitaciones de las pruebas

* No se ha probado el repositorio de cuentas contra una instancia MySQL real ni la persistencia y provisión de cuentas en un despliegue real.
* Tampoco se ha realizado una prueba visual completa de JavaFX ni una matriz exhaustiva de permisos para todas las rutas.
* Las pruebas de propiedad de citas utilizan Javalin real y repositorios en memoria; no sustituyen las pruebas de persistencia MySQL.

---

## CdU40
**Guardar imagen local** · [Ver implementación](Implementación-por-caso-de-uso#cdu40--guardar-imagen-local) · Diseño: `docs/testing/CdU40-diseno-pruebas.md` · Issue #215

**Clases de prueba (cliente)**
| Clase | Técnica | Casos |
|---|---|---|
| `AlmacenImagenesLocalJsonCdU40Test` | Each use, decisiones, conjetura de errores | 18 |
| `ControladorGuardarImagenLocalImplCdU40Test` | Clases de equivalencia, valores límite, each use, pairwise (PICT: 12 casos, 89 pares), decisiones, MC/DC | 38 |
| `VentanaGuardarImagenLocalCdU40Test` | Each use | 7 |

**Fallos encontrados:** ninguno. Con conjetura de errores se comprobó además que:
- si se elige una carpeta como destino, no se crea un fichero «carpeta.json» al lado;
- no se crea una carpeta que no existe;
- no quedan ficheros temporales;
- una imagen de 2 MB se guarda completa;
- los mensajes de error que ve el médico se entienden;
- si la imagen se borra después de elegirla, se avisa de que no se puede leer.

**Resultado:** `mvn clean verify` → BUILD SUCCESS · 63 casos del CdU40 · cobertura de líneas del cliente: 85 %

| Clase | Líneas | Ramas |
|---|---|---|
| `ControladorGuardarImagenLocalImpl` | 97 % | 97 % |
| `AlmacenImagenesLocalJson` | 80 % | 77 % |
| `VentanaGuardarImagenLocal` | 78 % | 60 % |
| `ErrorGuardadoImagenLocalException` | 100 % | sin ramas |

Lo que queda sin cubrir son los diálogos de JavaFX (elegir fichero y avisos) y algunos errores del disco que no se pueden provocar en una prueba:
- que falle la escritura a mitad;
- que el sistema no permita mover el fichero de golpe;
- que no se pueda borrar el temporal.

El detalle está en el anexo C del diseño de pruebas.