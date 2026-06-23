# Arquitectura propuesta — Validador de cuadros académicos

## Decisión de arquitectura

Se propone un **monolito modular** para el MVP. Sus módulos separan el flujo de negocio sin introducir servicios distribuidos: registro y versión académica, validación, generación de cuadros y revisión para firma. Esta estructura es suficiente para centralizar la información, impedir documentos desde datos no validados y conservar la trazabilidad requerida.

**Valor y simplicidad:** responde al flujo de secretaria y rectoría con una única fuente de datos y reduce el trabajo no necesario: no requiere integración externa, firma digital formal ni un portal adicional para el MVP.

## Componentes

```mermaid
flowchart LR
  classDef component fill:#0F766E,color:#ffffff,stroke:#115E59;
  classDef data fill:#F3E8FF,color:#3B0764,stroke:#A855F7;
  classDef actor fill:#ECFDF5,color:#134E4A,stroke:#0F766E;

  S[Secretaria académica]:::actor
  R[Rectoría]:::actor
  UI[Interfaz de gestión académica]:::component
  V[Registro y versión por período]:::component
  VAL[Validación de datos y abanderados]:::component
  GEN[Generación de cuadros y estado para firma]:::component
  D[(Datos académicos, versiones y resultados de validación)]:::data
  DOC[(Documentos generados y su trazabilidad)]:::data

  S --> UI
  R --> UI
  UI --> V
  UI --> VAL
  UI --> GEN
  V --> D
  VAL --> D
  GEN --> D
  GEN --> DOC
```

## Responsabilidades y trazabilidad

| Componente | Responsabilidad | Historias / requisitos de origen |
|---|---|---|
| Registro y versión por período | Centraliza la carga, identifica el período y conserva la versión vigente. | US-01, US-08; R-01, R-07, R-11 |
| Validación | Identifica inconsistencias, faltantes, duplicados y condiciones de abanderados antes de generar. | US-02, US-07, US-03; R-02, R-03, R-04 |
| Generación y revisión | Genera cuadros desde una versión validada, alerta cambios posteriores y expone el estado para firma. | US-05, US-06, US-04; R-05, R-06, R-08, R-10, R-12 |

## Flujo de control

1. La secretaria carga datos en un período identificable y se determina la versión vigente.
2. La validación registra inconsistencias abiertas o confirma que no las hay.
3. Solo una versión sin inconsistencias abiertas puede generar cuadros oficiales y quedar disponible para revisión de rectoría.
4. Una corrección posterior marca el avance previo para nueva revisión, evitando que se use como final.

## Decisiones pendientes / fuera de alcance

- La tecnología concreta de interfaz, servidor, persistencia y formato de documentos no se decide todavía: el discovery no la respalda.
- No se implementa firma digital formal, integración automática con sistemas externos, portal de estudiantes o representantes, reportes históricos avanzados ni gestión documental posterior a la firma.
- La automatización completa del cálculo normativo de abanderados queda pendiente de la confirmación institucional de sus reglas; el MVP valida únicamente información faltante o promedios inconsistentes.

## ADRs

- [ADR-0001 · Monolito modular](adr/ADR-0001-monolito-modular.md)
- [ADR-0002 · Generación condicionada a validación](adr/ADR-0002-generacion-desde-version-validada.md)
- [ADR-0003 · Trazabilidad por período y versión](adr/ADR-0003-trazabilidad-por-periodo-y-version.md)
