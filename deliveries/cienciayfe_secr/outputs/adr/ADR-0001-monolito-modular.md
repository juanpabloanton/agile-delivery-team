# ADR-0001 · Monolito modular para el MVP
**Estado:** aceptado
**Fecha:** 2026-06-20

## Contexto y fuerza

El MVP debe centralizar datos académicos, validarlos y generar documentos listos para revisión, para reducir comparaciones manuales y devoluciones antes de firma. El alcance excluye integración automática con sistemas externos y firma digital formal. Fuentes: `mvp-canvas.md` (funcionalidades mínimas y fuera de alcance); E-01 a E-04; R-01 a R-12.

## Decisión

Organizar el MVP como un monolito modular con límites lógicos entre registro y versión académica, validación, y generación/revisión de documentos.

## Alternativas consideradas

- Servicios independientes por módulo — no se adopta: el discovery no exige integración, escalado independiente ni complejidad distribuida.
- Proceso basado en archivos sin fuente central — no se adopta: contradice R-01 y no resuelve las versiones desactualizadas.

## Consecuencias

Se obtiene un flujo único y simple de operar, con separación suficiente para evolucionar los módulos si aparece evidencia de nuevas necesidades. Se acepta que todos los módulos se despliegan y evolucionan conjuntamente durante el MVP.
