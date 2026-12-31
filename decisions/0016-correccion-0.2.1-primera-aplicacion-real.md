# ADR-0016 — Corrección 0.2.1 nacida de la primera aplicación real

- **Fecha:** 2026-12-31
- **Estado:** aceptada por el propietario para preparar la corrección 0.2.1. El lanzamiento —`VERSION` a `0.2.1`, commit, push y etiqueta `v0.2.1`— fue autorizado expresamente por el propietario el 2026-12-31. No promueve dominios ni el adaptador OpenCode y no crea obligaciones ni identificadores normativos nuevos.
- **Referencias:** `README.md`; `CHANGELOG.md`; `MIGRATION.md`; `profiles/`; `skills/standard-project-adopt/`; `templates/project-state.md`; `validation/checklist.md`; ADR-0015.

## Contexto

La 0.2.0 se publicó y etiquetó como `v0.2.0` el 2026-12-31. Su primera aplicación real, la auditoría de adopción de un proyecto existente, demostró carencias que afectan a la normalización y gestión de proyectos: la puerta de entrada afirmaba un estado de publicación falso, la adopción de perfiles opt-in era ambigua entre perfil y skill, la plantilla de informe no pedía la evidencia que el procedimiento exige, la auditoría no trazaba entrypoints hasta su efecto y se mezclaban nivel exigido, objetivo y declarado.

## Decisión

1. **Estado veraz:** `README.md`, `MIGRATION.md`, cabecera de `CHANGELOG.md` y `decisions/README.md` reflejan la 0.2.0 publicada y etiquetada. Las entradas históricas de fase y ADR anteriores no se reescriben.
2. **Perfiles candidatos:** usar una tecnología convierte su perfil en candidato; obliga solo tras adopción del propietario registrada con fecha en el registro de estado. En auditoría, los perfiles candidatos se evalúan como «brechas si se adopta» y la adopción se pregunta, nunca se presume. Aclaración sin cambio de obligación.
3. **Informe con evidencia:** la plantilla de informe exige línea base reproducible, las ocho dimensiones por componente y tabla requisito a requisito; «cumple» sin evidencia es `Pendiente de evidencia`.
4. **Trazado de entrypoints:** la auditoría sigue cada comando o procedimiento principal hasta su efecto observable y lo contrasta con lo documentado.
5. **Tres niveles separados:** nivel exigido por clasificación, nivel objetivo elegido y estado de cumplimiento, en plantilla de estado e informe.
6. **Coherencia de versiones internas:** cabeceras de estado y ejemplo del checklist alineados con la versión vigente, sin tocar cuerpos normativos ni notas históricas fechadas.

## Fuera de esta decisión

- Recalibración de D3, D5 y del umbral de composición de nivel: cambio incompatible de clasificación para una 0.3.0 con nota de migración, no una corrección PATCH.
- Texto, ID, alcance y evidencia de reglas `CORE-*`, `L2-*`, `L3-*` y de perfil.
- Promoción de dominios o del adaptador OpenCode; validación empírica de umbrales (O-08 sigue abierta).

## Consecuencias

- **Positivas:** la fuente de verdad deja de contener un estado falso; la adopción de perfiles tiene un acto explícito y auditable; el procedimiento de auditoría se puede seguir entero con su plantilla.
- **Negativas / deuda:** la calibración del modelo de riesgo sigue pendiente de datos de más pilotos; la plantilla de informe completa cuesta más que la auditoría resumida, a cambio de evidencia.
- **Seguimiento:** completar el piloto en curso con la plantilla nueva y registrar indicadores para la 0.3.0.
