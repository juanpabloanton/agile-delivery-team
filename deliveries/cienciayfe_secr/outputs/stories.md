# Historias refinadas — Ciencia y Fe Secretaría

Todas las historias cumplen Definition of Ready: tienen criterios verificables, estimación y no mantienen preguntas abiertas bloqueantes.

## E-01 · Fuente académica vigente por período

### US-01 · Centralizar información académica · épica E-01 · 5 pts

**Como** secretaria académica, **quiero** cargar la información académica en una única fuente para el período seleccionado, **para** preparar cuadros finales, promociones y abanderados sin trabajar con archivos dispersos.

Criterios de aceptación (Gherkin):

- Dado un archivo de datos académicos, cuando la secretaria lo carga para un período seleccionado, entonces queda registrado como fuente central de ese período.
- Dado que existe información cargada, cuando la secretaria consulta el período, entonces visualiza la versión vigente disponible para revisión.

Origen: US-01, R-01.

### US-08 · Distinguir períodos académicos · épica E-01 · 3 pts

**Como** rectora, **quiero** distinguir la información y los documentos de cada período académico, **para** evitar cruces entre el cierre 2025-2026 y los avances 2026-2027.

Criterios de aceptación (Gherkin):

- Dado que existen datos de más de un período, cuando se consulta la información, entonces cada registro pertenece a un período académico identificable.
- Dado que se genera un documento, cuando se revisa su encabezado o metadatos, entonces el período académico aparece asociado al documento.

Origen: US-08, R-11.

## E-02 · Datos académicos corregibles antes de documentos

### US-02 · Identificar inconsistencias académicas · épica E-02 · 5 pts

**Como** secretaria académica, **quiero** detectar inconsistencias en nombres, cursos, promociones y promedios, **para** corregirlas antes de generar documentos oficiales.

Criterios de aceptación (Gherkin):

- Dado un conjunto de datos cargado, cuando se ejecuta la validación, entonces se listan inconsistencias en nombres, cursos, promociones y promedios.
- Dado que existen inconsistencias, cuando se revisa el resultado, entonces cada una muestra el registro afectado y el tipo de problema.

Origen: US-02, R-02.

### US-07 · Detectar faltantes y duplicados · épica E-02 · 3 pts

**Como** desarrollador de solución, **quiero** detectar datos faltantes y estudiantes duplicados en la información cargada, **para** que la secretaria pueda priorizar correcciones antes de generar documentos.

Criterios de aceptación (Gherkin):

- Dado un conjunto de datos cargado, cuando se ejecutan validaciones técnicas, entonces se reportan registros incompletos y posibles duplicados.
- Dado un reporte de validación, cuando la secretaria lo revisa, entonces puede identificar las correcciones necesarias antes de generar documentos.

Origen: US-07, R-03.

## E-03 · Información de abanderados validada

### US-03 · Verificar información de abanderados · épica E-03 · 5 pts

**Como** secretaria académica, **quiero** validar la información necesaria para abanderados, **para** evitar errores en los reconocimientos estudiantiles.

Criterios de aceptación (Gherkin):

- Dado un período con datos cargados, cuando se ejecuta la validación de abanderados, entonces se indica si faltan datos o existen promedios inconsistentes.
- Dado que la validación encuentra errores, cuando se intenta generar el listado final, entonces se advierte que la información requiere corrección.

Origen: US-03, R-04, mvp-canvas.md (riesgos y supuestos).

## E-04 · Documentos confiables para revisión y firma

### US-05 · Generar cuadros desde datos validados · épica E-04 · 5 pts

**Como** secretaria académica, **quiero** generar cuadros finales y cuadros de promociones desde una versión validada, **para** reducir reprocesos y retrasos en la entrega.

Criterios de aceptación (Gherkin):

- Dado que la información del período está validada, cuando se generan los cuadros finales, entonces se producen documentos basados en esa versión.
- Dado que la información del período no está validada, cuando se intenta generar documentos oficiales, entonces se solicita resolver las inconsistencias primero.

Origen: US-05, R-05.

### US-06 · Alertar cambios posteriores · épica E-04 · 3 pts

**Como** secretaria académica, **quiero** identificar correcciones posteriores a un avance generado, **para** no continuar trabajando con una versión desactualizada.

Criterios de aceptación (Gherkin):

- Dado que existe un avance generado, cuando se carga una corrección posterior, entonces se marca que el avance debe revisarse nuevamente.
- Dado que hay cambios posteriores, cuando se consulta el estado del documento, entonces se indica que la versión anterior no debe usarse como final.

Origen: US-06, R-08.

### US-04 · Revisar versión para firma · épica E-04 · 3 pts

**Como** rectora, **quiero** revisar una versión validada de cuadros finales, promociones y abanderados, **para** firmar documentos oficiales con mayor confianza.

Criterios de aceptación (Gherkin):

- Dado que se generan documentos desde datos validados, cuando rectoría revisa la versión final, entonces puede verificar que no existen inconsistencias abiertas.
- Dado que existen inconsistencias pendientes, cuando se intenta enviar una versión a firma, entonces se muestra que no está lista para firma.

Origen: US-04, R-06, R-10, R-12.
