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
| Caso de uso | Clases de prueba | Fallos encontrados | Corregidos | Pendientes | Cobertura | Resultado |
|---|---|---|---|---|---|---|
| [CdU22](#cdu22) | 7 | 7 | 4 | 3 | ___ | ✔ BUILD SUCCESS |
| [CdU13](#cdu13) | 13 | 8 | 5 | 2 (+1 sin caso) | ___ | ✔ BUILD SUCCESS |
| [CdU10](#cdu10) | 5 (+1 de integración) | 4 | 4 | 0 | ___ | ✔ BUILD SUCCESS |
| [CdU11](#cdu11) | 5 (+1 de integración) | 4 (+1 regresión) | 5 | 0 | ___ | ✔ BUILD SUCCESS |

---

## CdU22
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

## CdU13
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