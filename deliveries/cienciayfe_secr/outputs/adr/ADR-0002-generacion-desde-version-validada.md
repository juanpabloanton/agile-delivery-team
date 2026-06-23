# ADR-0002 · Generar documentos solo desde una versión validada
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza

Secretaría necesita corregir inconsistencias antes de emitir documentos oficiales y rectoría requiere saber que una versión no tiene inconsistencias abiertas antes de firmar. Fuentes: US-02, US-04, US-05; R-02, R-05, R-06, R-12; `mvp-canvas.md` (estado “listo para firma”).

## Decisión

La generación de cuadros finales y promociones se habilita únicamente para versiones sin inconsistencias abiertas. El resultado se identifica como listo para revisión y firma solo bajo esa misma condición.

## Alternativas consideradas

- Permitir generar documentos con inconsistencias y advertir después — no se adopta: mantiene el riesgo de devolución y firma con errores.
- Revisión exclusivamente manual antes de generar — no se adopta: no cumple el objetivo de reducir revisión manual.

## Consecuencias

Se evita producir documentos oficiales desde datos pendientes de corrección y se hace visible el criterio para avanzar a firma. La secretaria debe resolver las inconsistencias registradas antes de generar.
