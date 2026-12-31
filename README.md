# standard-project

Sistema común en evolución para organizar, desarrollar, documentar, operar y colaborar con agentes en proyectos personales de distinta naturaleza. La **versión 0.2.0 está publicada y etiquetada** (`v0.2.0`, 2026-12-31; migración documental cerrada en ADR-0015): el objeto del sistema ya es global, pero el CORE vigente conserva redacción y controles orientados a software y la especialización se mantiene mediante capas, dominios experimentales y perfiles **opt-in**. Incluye modelo de exigencia por riesgo (L1/L2/L3), plantillas copiables, workflows operativos, checklist manual de validación e integración portable con agentes de IA.

**Versión:** `0.2.1` (fuente única: [`VERSION`](VERSION)), corrección documental y de procedimiento sobre la 0.2.0 publicada y etiquetada como `v0.2.0` el 2026-12-31. Historial: [`CHANGELOG.md`](CHANGELOG.md).

> Este README es la puerta de entrada y documentación de soporte. **No crea obligaciones**: las obligaciones viven en [`core/`](core/README.md) y en los perfiles adoptados. El marco meta-normativo está en [`core/constitucion.md`](core/constitucion.md) y el mapa de lectura en [`core/nucleo-comun.md`](core/nucleo-comun.md).

---

## 1. Propósito y principios

- **Normativo ligero:** obligaciones verificables, recomendaciones y guías separadas; autodeclaración con evidencia y exenciones explícitas; sin certificación externa.
- **Proporcional al riesgo:** el nivel se asigna por componente desplegable con ocho dimensiones universales aplicables a cualquier dominio y al contexto Cliente; L1 es el nivel por defecto y no depende del tamaño ni de las líneas de código.
- **Tecnológicamente agnóstico:** el CORE no impone herramientas ni ecosistemas. Los perfiles (`PY`, `DCK`, `PG`, `SQL`) son candidatos cuando el proyecto usa la tecnología y solo obligan cuando el propietario los adopta y la adopción queda registrada con fecha en el registro de estado.
- **Sin obligaciones accidentales:** guías, plantillas, workflows, checklist, Skills y adaptadores no crean requisitos nuevos.
- **Portable y reutilizable:** Markdown y formato abierto; OpenCode es el primer consumidor, no una dependencia del estándar.
- **Opcional en IA:** el contrato portable `AGENTS.md` aplica si se usan agentes; las Skills son opcionales en todos los niveles.

## 2. Cómo adoptar el estándar

1. **Declara la versión** del estándar que aplicas en el registro de estado de tu proyecto: sección «Nivel y estado» del README en L1 o `docs/state.md` en L2/L3. Declara `0.2.1` (fuente `VERSION`); la 0.2.0 quedó publicada y etiquetada como `v0.2.0`; ver [`MIGRATION.md`](MIGRATION.md).
2. **Clasifica** tu componente desplegable con las ocho dimensiones y la regla de [`core/maturity-model.md`](core/maturity-model.md).
3. **Adopta solo los perfiles** que correspondan a tecnologías que ya usas (Python, Docker, PostgreSQL con extensiones compatibles MariaDB/MySQL, SQL Server/T-SQL) y registra la adopción con fecha en el registro de estado: usar una tecnología convierte su perfil en candidato, no en obligación; sin adopción registrada, el perfil no obliga.
4. **Copia las plantillas** que necesites de [`templates/`](templates/) y adáptalas a tu proyecto; no copies el CORE ni las reglas de perfil.
5. **Consulta las reglas en su fuente** (`core/` y `profiles/`) y no las dupliques dentro del proyecto.
6. **Usa el checklist manual** [`validation/checklist.md`](validation/checklist.md) en `WF-VALIDATE` o desde las skills [`standard-project-init`](skills/standard-project-init/SKILL.md) y [`standard-project-adopt`](skills/standard-project-adopt/SKILL.md) para autodeclarar tu nivel con evidencia.
7. Para actualizar a una versión posterior, revisa [`CHANGELOG.md`](CHANGELOG.md) y aplica los cambios como un cambio normal del proyecto.

No hay instalador, CLI, sincronización automática ni dependencias externas en la versión vigente. La actualización es manual y guiada por el CHANGELOG.

## 3. Mapa del estándar

| Ruta | Qué contiene |
|---|---|
| [`core/README.md`](core/README.md) | Vocabulario, capas heredadas 0–10, mapa de zonas, dependencia y precedencia. |
| [`core/constitucion.md`](core/constitucion.md) | Constitución meta-normativa: invariantes, principio, regla madre y formato de regla. No crea obligaciones de checklist por sí sola. |
| [`core/nucleo-comun.md`](core/nucleo-comun.md) | Núcleo común: mapa de lectura de una página, sin obligaciones propias. |
| [`core/core-rules.md`](core/core-rules.md) | `CORE-01`…`CORE-10`, reglas CORE vigentes con adaptación al sistema global pendiente. |
| [`core/maturity-model.md`](core/maturity-model.md) | Ocho dimensiones universales de riesgo, contexto Cliente, niveles L1/L2/L3 (L1 por defecto), refuerzos, `L2-01`…`L2-09`, `L3-01`…`L3-07` y exenciones. |
| [`core/documentation-system.md`](core/documentation-system.md) | Taxonomía documental proporcional, mínimos por nivel, fuentes únicas y mantenimiento. |
| [`dominios/`](dominios/README.md) | Dominios experimentales (orientativos, sin obligaciones): Software, Web, Documentación y formación, Hardware y dispositivos físicos, Infraestructura y automatización; distinción dominio/tecnología/contexto. |
| [`profiles/`](profiles/) | Perfiles opt-in: [`python.md`](profiles/python.md), [`docker.md`](profiles/docker.md), [`postgresql.md`](profiles/postgresql.md), [`sql-server.md`](profiles/sql-server.md). |
| [`templates/`](templates/) | Plantillas copiables: README, `AGENTS.md`, ADR, estado del proyecto, Definition of Done y Skill. |
| [`workflows/`](workflows/) | Procedimientos: [`VALIDATE`](workflows/VALIDATE.md) y [`MAINTAIN`](workflows/MAINTAIN.md); el inicio y la adopción corresponden a las skills `standard-project-init` y `standard-project-adopt` (los antiguos `INIT`, `AUDIT` y `NORMALIZE` se retiraron en la Fase 7, ADR-0013). |
| [`validation/`](validation/) | [`checklist.md`](validation/checklist.md) manual CORE, niveles, documentación, seguridad, perfiles, trazabilidad, exenciones y gates; evidencia de pilotos en [`pilotos-skills-2026-12-29.md`](validation/pilotos-skills-2026-12-29.md) y pilotos de la Fase 8 en [`pilotos-fase8-2026-12-31.md`](validation/pilotos-fase8-2026-12-31.md). |
| [`guides/`](guides/) | Guías no normativas: [`methodology.md`](guides/methodology.md), [`opencode.md`](guides/opencode.md), [`skills.md`](guides/skills.md), [`opencode-standard-project-skills.md`](guides/opencode-standard-project-skills.md). |
| [`guides/contrato-de-agentes.md`](guides/contrato-de-agentes.md) | Contrato común multiagente portable (orientativo; aplica CORE-09/CORE-10 por remisión) y adaptadores finos. |
| [`guides/mapa-taller-y-esqueleto.md`](guides/mapa-taller-y-esqueleto.md) | Guía orientativa: esqueleto adaptable de proyecto y mapa del taller; no crea obligaciones. |
| [`guides/ejemplos.md`](guides/ejemplos.md) | Ejemplos sintéticos universales (software, documentación con Cliente, hardware con infraestructura, web con Cliente) y contraejemplos; orientativo, sin obligaciones. |
| [`skills/project-documentation-audit/SKILL.md`](skills/project-documentation-audit/SKILL.md) | Skill funcional opcional de solo lectura (ampliación autorizada de MVP-08, O-16). |
| [`skills/standard-project-init/SKILL.md`](skills/standard-project-init/SKILL.md) | Skill opcional para proyectos nuevos: entrevista, clasificación L1/L2/L3 y creación mínima tras aprobación. |
| [`skills/standard-project-adopt/SKILL.md`](skills/standard-project-adopt/SKILL.md) | Skill opcional para proyectos existentes: auditoría en solo lectura y migración por tandas aprobadas. |
| [`decisions/`](decisions/README.md) | Registro vivo de decisiones (ADR), trazabilidad y [`procedencia`](decisions/provenance.md). |
| [`MIGRATION.md`](MIGRATION.md) | Nota de migración de 0.1.0 a la versión 0.2.0: cambios, conservación, limitaciones de compatibilidad y qué revisar. |

## 4. Gobernanza, versionado y distribución

Esta sección describe el gobierno del estándar (decisión K-1). No impone obligaciones a los proyectos consumidores.

### 4.1 Versionado semántico

Se usa **SemVer `MAJOR.MINOR.PATCH`** (`VERSION` es la fuente única; los tags de Git se mantendrán sincronizados solo si el propietario los autoriza):

- **MAJOR** (o **MINOR en 0.x**): cambios incompatibles, marcados explícitamente en el CHANGELOG como «Cambio incompatible» con notas de migración. Incluye eliminar/renombrar reglas o IDs, convertir una recomendación en obligatoria para proyectos existentes, añadir obligaciones a CORE/niveles que afecten a adoptantes actuales o cambiar el formato de distribución/plantillas de forma incompatible.
- **MINOR:** cambios compatibles (nuevo perfil opt-in, guía, plantilla opcional, workflow no obligatorio, aclaración sin cambio de obligación, nueva regla no retroactiva limitada a una nueva dimensión/perfil y correcciones compatibles).
- **PATCH:** erratas, enlaces rotos, formato y aclaraciones que no cambian significado, obligación ni evidencia.
- **IDs estables:** `CORE-NN`, `L2-NN`, `L3-NN`, `PY-NN`, etc. no se reutilizan ni se renumeran; una regla retirada se marca como deprecada en el CHANGELOG.
- **Antes de 1.0:** el estándar está en evolución inicial; un cambio incompatible se incrementa en MINOR y se marca como «Cambio incompatible».

### 4.2 Proceso de cambios (K-1)

1. **Propuesta:** problema real, cambio deseado, alternativas y coste esperado.
2. **Evidencia:** datos de pilotos, incidencias, fricción documentada o fuentes verificadas; no se inventa evidencia.
3. **Piloto:** probar en un proyecto o simulación cuando sea viable. Las erratas triviales no requieren piloto; los cambios urgentes de seguridad pueden omitirlo justificándolo.
4. **Aprobación:** decisión del propietario registrada como ADR en [`decisions/`](decisions/README.md).
5. **Publicación de versión:** actualizar documentos afectados, `VERSION`, `CHANGELOG.md` y notas de migración; crear tag/release **solo con autorización expresa**. En este repositorio la preparación de 0.1.0 no implica publicación ni tag.

Criterios para una regla nueva o cambio obligatorio: problema real observado; formulación tecnológicamente agnóstica en CORE (o perfil/guía si no); verificación objetiva y proporcional; vía de exención explícita y coste aceptable; no solapamiento innecesario; impacto en consumidores y versión; evidencia o piloto suficiente (si no, recomendación).

### 4.3 ADR y registro de decisiones

- Las decisiones importantes del estándar se registran como ADR en [`decisions/`](decisions/README.md), con contexto, decisión, consecuencias y referencia a la decisión de origen (`DR-*`, anexo B–K, D-* o decisión del propietario). La decisión de licencias por material está en [`ADR-0006`](decisions/0006-licencias-por-material.md).
- La trazabilidad viva y las decisiones formalizadas viven en `decisions/` y `CHANGELOG.md`.
- Un ADR aceptado no se reescribe; una decisión posterior lo reemplaza y lo referencia. Las decisiones pendientes **no se crean como ADR aprobados**; se mantienen en el registro de decisiones hasta que el propietario decida.

### 4.4 Revisión periódica

- **Revisión anual del estándar (K-1):** reglas, perfiles, plantillas, exenciones recurrentes, incidencias de pilotos, líneas abiertas (A-1, R-1…R-6, portabilidad) y roadmap. Fecha de última revisión registrada y próximo responsable: propietario del estándar (v0.1: el autor).
- **Revisión extraordinaria:** incidente de seguridad relevante, cambio tecnológico/legal significativo, exenciones crecientes sobre una regla o resultados adversos de pilotos.
- El resultado es una decisión registrada (mantener, modificar, deprecar o retirar), con nueva versión si aplica. No se revisa «por costumbre» sin entrada ni salida.

### 4.5 Distribución por versión y copia de plantillas

Modelo v0.1: **referencia de versión + copia inicial de plantillas** (decisión DR-04, implementada documentalmente; aprobación formal pendiente del propietario).

| Material | ¿Se copia al proyecto? | Fuente de verdad |
|---|---|---|
| Reglas CORE, modelo de madurez y sistema documental | No (se referencian por versión) | `core/` |
| Perfiles tecnológicos | No (se adoptan y referencian) | `profiles/` |
| Plantillas (`README`, `AGENTS.md`, `ADR`, estado, DoD, Skill) | Sí, una vez, adaptadas | `templates/` |
| Workflows y checklist | No (se consultan/enlazan) | `workflows/`, `validation/` |
| Guías y adaptadores | No (se consultan) | `guides/` (adaptadores ejecutables fuera de v0.1) |

**Actualizar un proyecto:** revisar `CHANGELOG.md` y [`MIGRATION.md`](MIGRATION.md); determinar PATCH/MINOR/MAJOR; aplicar como cambio normal con validación y aprobación humana; actualizar plantillas propias **sin sobrescribir personalizaciones**; ejecutar `WF-VALIDATE` y actualizar versión declarada y estado. Un cambio incompatible requiere decisión explícita del propietario y puede posponerse registrando deuda y versión aplicada. No hay submódulos, subtree, sincronización selectiva ni instalador en v0.1.

### 4.6 Compatibilidad y deprecación

- **Compatible por defecto:** los cambios incompatibles se anuncian en el `CHANGELOG.md` y en [`MIGRATION.md`](MIGRATION.md).
- **Deprecación:** una regla, perfil o plantilla a retirar se marca `deprecada` en su documento y en el CHANGELOG, con alternativa y versión de retirada prevista.
- **Ventana mínima:** al menos una versión publicada de aviso antes de la retirada, salvo vulnerabilidad urgente justificada. En 0.x la retirada puede ocurrir en la siguiente versión que la anuncie.
- **No reescritura silenciosa:** los cambios de significado de una regla obligatoria se documentan como MINOR/MAJOR y se reflejan en la validación.
- Un proyecto que declara `0.1.0` no queda obligado por reglas de `0.2.0` hasta que actualiza su declaración; la validación indica la versión evaluada.

### 4.7 Evolución del estándar

- **v0.1 (MVP):** CORE, modelo de madurez, sistema documental, perfiles `PY`/`DCK`/`PG`/`SQL`, plantillas, workflows `INIT`/`AUDIT`/`NORMALIZE`/`VALIDATE`/`MAINTAIN`, checklist manual, integración IA portable y Skills portables opcionales, gobernanza mínima y registro de decisiones/trazabilidad. En la Fase 7 (versión 0.2.0) se retiran `INIT`, `AUDIT` y `NORMALIZE` por duplicar las skills actuales y quedan `VALIDATE` y `MAINTAIN` adaptados (ADR-0013).
- **V1 (tras pilotos, con decisión expresa):** `WF-UPDATE` detallado, scripts/checks y plantillas de CI, perfiles Linux/infraestructura/Web/APIs/Automatización, guías extensas, starter/template repo, checklist MCP opt-in, plantilla SDD, prueba comparativa de portabilidad con segunda herramienta y adaptadores documentados.
- **FUTURO:** catálogo general de Skills, MCP operativo como requisito, instalador/CLI, sincronización automática, certificación externa, paneles y métricas avanzadas.
- **Mantenedor:** el propietario del estándar (v0.1: el autor). Perfiles, plantillas y checklist se actualizan junto con las reglas que concretan; una regla sin verificación en el checklist no está completa.
- **Licencias:** decididas por el propietario el 2026-12-27 y registradas en [`ADR-0006`](decisions/0006-licencias-por-material.md) y §6.

## 5. Validación y estado de la versión 0.2.0

- La validación de construcción es documental y manual; no hay scripts ni CI del estándar en v0.1.
- La validación de proyectos consumidores se realiza con [`validation/checklist.md`](validation/checklist.md) y `WF-VALIDATE`; no es certificación externa.
- Estado de la versión `0.2.0` (actualizado 2026-12-31): **publicada y etiquetada como `v0.2.0`**; `VERSION` es `0.2.0` y la migración documental está cerrada (ADR-0015). Las aclaraciones de umbral D1/D3 (ADR-0015) y D6 (ADR-0011) son cambios de semántica de clasificación pendientes de validación empírica (O-08). Observaciones del proyecto abiertas (ver `decisions/README.md` y §7): O-07 (trazabilidad de CORE-01), O-08 (validación empírica del modelo pendiente de pilotos), O-11 (confirmación de estructura documental), O-17 (pilotos de Skills en OpenCode y segunda herramienta).

## 6. Licencia

Decisión del propietario del 2026-12-27, registrada en [`ADR-0006`](decisions/0006-licencias-por-material.md):

- **Contenido original no ejecutable:** [`LICENSE`](LICENSE) raíz con **CC BY 4.0** (atribución, enlace a la licencia e indicación de cambios). Incluye el texto del estándar, guías, workflows, validación, decisiones, README, CHANGELOG y las aportaciones originales de las demás carpetas.
- **Plantillas copiables (`templates/**`):** **CC0 1.0 Universal** conforme a [`templates/LICENSE`](templates/LICENSE).
- **Skill funcional (`skills/project-documentation-audit/**`):** **CC0 1.0 Universal** conforme a [`skills/project-documentation-audit/LICENSE`](skills/project-documentation-audit/LICENSE).
- **Skills `standard-project-init` y `standard-project-adopt`:** quedan bajo la **licencia general del repositorio** ([`LICENSE`](LICENSE), CC BY 4.0), sin licencia propia.
- **Material de terceros:** **excluido** de CC BY 4.0 y CC0 1.0; se rige por su licencia o términos originales. La exclusión no concede permiso para redistribuirlo. Hay referencias, citas y material potencialmente derivado de terceros en `guides/`, `templates/` y `skills/`; antes de publicar deben revisarse los permisos y limitaciones descritos en `ADR-0006`. No se han obtenido permisos ni se ha eliminado o alterado contenido histórico.
- **Código ejecutable futuro:** el código que se incorpore en el futuro (scripts, validadores, adaptadores) se reserva para **MIT**, que se añadirá cuando exista. La v0.1 no contiene código ejecutable ni licencia MIT vigente.
- **Sin licencias ni avisos por carpeta** fuera de las excepciones indicadas; las aportaciones originales se rigen por el alcance general del `LICENSE` raíz y los terceros quedan excluidos.
- **Versión etiquetada y copias anteriores:** la nueva licencia rige la versión que se etiquete en el futuro. Sustituir el `LICENSE` MIT anterior no revoca permisos MIT ya concedidos sobre copias obtenidas con anterioridad.
- La versión 0.2.0 se publicó y etiquetó como `v0.2.0` el 2026-12-31 con autorización expresa del propietario; futuras versiones requieren la misma autorización para etiquetar y publicar.

## 7. Restricciones y límites conocidos de esta versión

- **Umbrales pendientes de validación empírica:** la 0.2.0 está publicada y etiquetada (`v0.2.0`, 2026-12-31), pero los umbrales D1/D3/D6 siguen pendientes de validación empírica (O-08). La exclusión de terceros de CC BY/CC0 no autoriza su redistribución; ver permisos y limitaciones en `ADR-0006`.
- **Perfiles sin evidencia directa completa:** PostgreSQL y SQL Server/T-SQL no tienen evidencia directa en proyectos reales; se validarán en pilotos junto con los umbrales C-1/C-2 (O-08).
- **Portabilidad de Skills:** probada solo parcialmente; O-17 sigue abierta para el descubrimiento/carga en OpenCode CLI/TUI y la prueba con segunda herramienta (DR-13 pendiente de elección del propietario).
- **Contrato multiagente y adaptadores:** el contrato común es orientativo y no promete obediencia; OpenCode es el único adaptador documentado y está en estado **Experimental** (descubrimiento de skills en vivo sin confirmar); OpenClaw, Hermes, agente en Raspberry, Alfred y futuros agentes son solo nombres candidatos, sin ficha ni estado.
- **Trazabilidad parcial aceptada:** `L2-03`, `L3-01`, `L3-06` (O-09) y `CORE-01` (O-07) no tienen necesidad `N-*` específica; no se inventan relaciones.
- **Sin automatizaciones:** scripts, validadores, CI del estándar, adaptadores ejecutables, MCP operativo, catálogo general de Skills, plantilla SDD, instaladores e integraciones funcionales adicionales están fuera de v0.1.
- **Skills:** la Skill `project-documentation-audit` y las plantillas de Skills son opcionales y no crean obligaciones normativas.
