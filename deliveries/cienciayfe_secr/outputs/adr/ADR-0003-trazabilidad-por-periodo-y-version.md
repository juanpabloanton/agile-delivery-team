# ADR-0003 · Trazabilidad obligatoria por período y versión
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza

Existen riesgos de cruzar el cierre 2025-2026 con avances 2026-2027 y de usar documentos desactualizados tras correcciones posteriores. Fuentes: US-06, US-08; R-07, R-08, R-10, R-11; `evidence-map.json` (`cruce-de-periodos-academicos`, `falta-de-control-de-versiones`).

## Decisión

Asociar cada carga, resultado de validación y documento generado a un período académico y a la versión de datos que lo respalda. Una corrección posterior marca los avances asociados para nueva revisión.

## Alternativas consideradas

- Identificar únicamente el documento final — no se adopta: no permite rastrear los datos validados que lo originaron.
- Mantener avances sin indicar cambios posteriores — no se adopta: permite que una versión desactualizada se use como final.

## Consecuencias

Rectoría puede revisar el período y la versión que respaldan un documento, y secretaría recibe una señal clara cuando un avance requiere revisión. Se requiere conservar la relación entre datos, validación y documentos generados.
