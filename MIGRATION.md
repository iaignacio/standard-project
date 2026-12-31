# Nota de migración — de 0.1.0 a la versión 0.2.0

**Estado:** documento informativo de migración a la versión 0.2.0, publicada y etiquetada como `v0.2.0` el 2026-12-31 (cierre documental de la Fase 9, [ADR-0015](decisions/0015-cierre-documental-y-candidata-0.2.0.md)). `VERSION` es `0.2.0`.

**Nota 0.2.1:** corrección documental y de procedimiento nacida de la primera aplicación real; corrige el estado de publicación, aclara la adopción de perfiles y refuerza la plantilla de informe de auditoría. No cambia reglas ni umbrales y no exige reclasificar ningún proyecto (ver ADR-0016). **No crea obligaciones nuevas ni sustituye a `CHANGELOG.md`, `README.md` ni a las fuentes normativas.**

## 1. Qué era el estándar 0.1.0

Un estándar para proyectos de software: CORE de diez reglas (`CORE-01`…`CORE-10`), modelo de madurez L1/L2/L3 con dimensiones orientadas a software, cuatro perfiles opt-in (`PY`, `DCK`, `PG`, `SQL`), cinco workflows (`INIT`, `AUDIT`, `NORMALIZE`, `VALIDATE`, `MAINTAIN`), checklist manual de validación y skills opcionales.

## 2. Qué cambia en la versión 0.2.0

- **Objeto global multi-naturaleza:** el estándar se aplica a proyectos personales de cualquier naturaleza, no solo software.
- **Constitución y Núcleo Común:** marco meta-normativo (`core/constitucion.md`) y mapa de lectura (`core/nucleo-comun.md`), sin obligaciones propias de checklist.
- **Dominios experimentales:** cinco fichas orientativas (Software, Web, Documentación y formación, Hardware y dispositivos físicos, Infraestructura y automatización), sin obligaciones ni perfiles de dominio. Las tecnologías siguen siendo perfiles **opt-in**.
- **Riesgo universal:** dimensiones D1–D8 neutralizadas, contexto transversal `Cliente` como modulador y umbrales D1/D3/D6 con semántica corregida (ADR-0011 y ADR-0015), **pendientes de validación empírica (O-08)**. Pueden reclasificar un componente.
- **Workflows retirados:** `INIT`, `AUDIT` y `NORMALIZE` se retiraron en la Fase 7 (ADR-0013); sus procedimientos viven en las skills `standard-project-init` y `standard-project-adopt`. Quedan `VALIDATE` y `MAINTAIN`, por disparador y sin presuponer Git, Docker, tests ni CI.
- **Checklist, plantillas y ejemplos:** checklist por disparador (incluye `CORE-05`, `CORE-06` y `L2-01` con alcance condicional definitivo «solo si hay código»), plantillas mínimas condicionales y `guides/ejemplos.md` con ejemplos universales y contraejemplos.
- **Agentes:** contrato común portable (`guides/contrato-de-agentes.md`) y OpenCode como adaptador **Experimental**; ningún otro agente tiene ficha ni compatibilidad probada.
- **Licencias:** sin cambios respecto a lo decidido en ADR-0006 (CC BY 4.0, CC0 1.0 delimitado y terceros excluidos).

## 3. Qué se conserva

- `CORE-01`…`CORE-10` con texto, ID, alcance y evidencia intactos; la redacción software de `CORE-01`, `CORE-02` y `CORE-08` sigue pendiente de adaptación (F8-02, deuda declarada).
- `L2-01`…`L2-09` y `L3-01`…`L3-07` con sus IDs y contenido.
- Perfiles `PY`, `DCK`, `PG`, `SQL` y sus IDs estables; ningún ID se reutiliza.
- Licencias y exclusión de terceros (ADR-0006).

## 4. Qué ya no se presupone

Software, repositorio, Git, CI ni `docs/` como estructura obligatoria. El registro único de estado admite registro equivalente único y localizable cuando el soporte natural no es un repositorio. Cada regla se evalúa solo cuando su disparador concurre.

## 5. Qué sigue experimental

Los cinco dominios, el adaptador OpenCode, las skills en vivo (O-17), las categorías del taller, el patrón de base de conocimiento viva y los umbrales de clasificación sin validación empírica (O-08). Un piloto sintético no promueve ninguno.

## 6. Limitaciones de compatibilidad

- **No hay migración automática ni equivalencia entre estructuras.**
- Los cambios de semántica de clasificación de D1/D3/D6 pueden mover un componente de nivel (incluido L2→L3 o L3→L2).
- Un proyecto que declara `0.1.0` no queda obligado por la versión `0.2.0` hasta que actualiza su declaración de versión.
- No hay instalador, CLI ni sincronización automática; la actualización es manual y guiada por este documento y `CHANGELOG.md`.

## 7. Qué debe revisar quien tiene un proyecto 0.1.0

1. **Reclasificar** su componente desplegable con las dimensiones y umbrales vigentes (D1, D3 y D6 con semántica corregida; contexto `Cliente` si existe) y registrar la justificación por dimensión media/alta.
2. **Redeclarar** la versión aplicada en su registro único; `0.2.0` (fuente `VERSION`).
3. **Repasar el checklist** por disparadores: sin código no aplican `CORE-05`, `CORE-06` ni `L2-01`; sin Git no se exige `CORE-08` en su parte de control de versiones; sin dependencias no aplica `CORE-04`.
4. **Recopiar plantillas actualizadas** sin sobrescribir personalizaciones y sin duplicar reglas.
5. **Revisar el reemplazo de los workflows retirados** (`INIT`, `AUDIT`, `NORMALIZE`) por las skills `standard-project-init` y `standard-project-adopt`, y adoptar `VALIDATE`/`MAINTAIN` adaptados.

---
**Límites:** documento informativo; no crea obligaciones, IDs ni plantillas. Las obligaciones viven en `core/` y en los perfiles adoptados.
