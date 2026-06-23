# Épicas y backlog priorizado — CitaSalud

**Objetivo del MVP:** reducir retrasos y reprocesos en la entrega de cuadros finales, promociones y abanderados mediante una fuente central de datos, validaciones y documentos listos para revisión.

## Orden de prioridad

1. **E-01 · Fuente académica vigente por período.** Sin una fuente única y períodos diferenciados, la secretaria seguiría comparando versiones y podría trabajar sobre información desactualizada.
2. **E-02 · Datos académicos corregibles antes de documentos.** Detectar y mostrar inconsistencias ataca directamente los errores que retrasan el cierre.
3. **E-03 · Información de abanderados validada.** Protege un reconocimiento sensible al impedir su listado final cuando faltan datos o hay promedios inconsistentes.
4. **E-04 · Documentos confiables para revisión y firma.** Convierte los datos validados en cuadros trazables y evita enviar a rectoría versiones con problemas o cambios posteriores.

## E-01 · Fuente académica vigente por período

**Valor (outcome):** La secretaria usa una única fuente identificable para cada período y deja de preparar documentos desde archivos dispersos o cruzados.

**Origen:** `mvp-canvas.md` (carga centralizada y control básico de versión); US-01, US-08; R-01, R-07, R-11; `personas.md` (dolores de secretaria y rectora).

**Prioridad:** 1

**Historias:** US-01, US-08

## E-02 · Datos académicos corregibles antes de documentos

**Valor (outcome):** La secretaria identifica los registros y tipos de error antes de generar documentos oficiales, reduciendo la revisión manual y los reprocesos.

**Origen:** `mvp-canvas.md` (validación de inconsistencias y datos faltantes); US-02, US-07; R-02, R-03, R-09; `evidence-map.json` (`data-inconsistente`, `revision-manual-lenta`, `falta-de-validacion-automatica`).

**Prioridad:** 2

**Historias:** US-02, US-07

## E-03 · Información de abanderados validada

**Valor (outcome):** La secretaria puede detectar información incompleta o promedios inconsistentes para evitar errores en los reconocimientos estudiantiles.

**Origen:** `mvp-canvas.md` (validación específica para abanderados); US-03; R-04; `personas.md` (stakeholder: estudiantes reconocidos como abanderados).

**Prioridad:** 3

**Historias:** US-03

**Pregunta abierta:** Las reglas exactas institucionales para determinar abanderados deben confirmarse; el MVP solo respalda verificar completitud y consistencia.

## E-04 · Documentos confiables para revisión y firma

**Valor (outcome):** Rectoría recibe documentos generados desde datos validados, con estado visible para firma y sin riesgo de usar un avance desactualizado.

**Origen:** `mvp-canvas.md` (generación desde datos validados y estado listo para firma); US-04, US-05, US-06; R-05, R-06, R-08, R-10, R-12; `evidence-map.json` (`riesgo-de-firma-con-errores`, `versiones-distintas-de-documentos`).

**Prioridad:** 4

**Historias:** US-05, US-06, US-04

## Diagrama del backlog

```mermaid
flowchart TB
  classDef epic fill:#0F766E,color:#ffffff,stroke:#115E59;
  classDef story fill:#F3E8FF,color:#3B0764,stroke:#A855F7;

  E01[E-01 · Fuente académica vigente]:::epic
  E02[E-02 · Datos corregibles]:::epic
  E03[E-03 · Abanderados validados]:::epic
  E04[E-04 · Documentos confiables]:::epic

  U01[US-01 · Cargar fuente central]:::story
  U08[US-08 · Separar períodos]:::story
  U02[US-02 · Detectar inconsistencias]:::story
  U07[US-07 · Detectar faltantes y duplicados]:::story
  U03[US-03 · Validar abanderados]:::story
  U05[US-05 · Generar cuadros validados]:::story
  U06[US-06 · Alertar cambios posteriores]:::story
  U04[US-04 · Revisar versión para firma]:::story

  E01 --> U01
  E01 --> U08
  E02 --> U02
  E02 --> U07
  E03 --> U03
  E04 --> U05
  E04 --> U06
  E04 --> U04
```
