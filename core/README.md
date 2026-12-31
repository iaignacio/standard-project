# `core/` — Vocabulario, capas y regla de dependencia

**Estado:** documento normativo vigente (0.2.0) para vocabulario y capas heredadas; incorpora el mapa de zonas del sistema global y no añade reglas de conducta.
**Alcance:** todo el estándar y los proyectos que lo adoptan.
**Contenido:** fija el lenguaje común, las reglas de capa, dependencia y precedencia, y el mapa de zonas. Las obligaciones universales están en `core/core-rules.md` (`CORE-01`…`CORE-10`) y los requisitos por nivel y exenciones en `core/maturity-model.md`; este documento no los copia ni los amplía. Marco meta-normativo: [core/constitucion.md](constitucion.md). Mapa de lectura: [core/nucleo-comun.md](nucleo-comun.md).

---

## 1. Vocabulario fundamental

| Término | Definición |
|---|---|
| **Práctica** | Comportamiento, medida o hábito que un proyecto puede adoptar para reducir un riesgo o mejorar calidad, documentación, operación o mantenimiento. Si se formaliza como regla en una capa normativa es obligatoria o condicional según su alcance; si no, es recomendación o guía y no crea obligación. |
| **Regla** | Unidad normativa con identificador estable (`CORE-NN`, `L2-NN`, `L3-NN`, `<PERFIL>-NN`) que define una obligación o requisito, su alcance, forma de validación y exención posible. Cada obligación tiene una sola definición y un único ID; los IDs son estables y no se reutilizan. |
| **Obligación (obligatoria)** | Práctica exigible por una regla de CORE, de los requisitos del nivel efectivo o de un perfil adoptado. Incumplirla sin exención registrada es una brecha y no permite declarar cumplimiento del nivel. |
| **Recomendación** | Práctica sugerida que no obliga: si se omite no requiere exención ni bloquea la validación, y si se adopta no se convierte en requisito. |
| **Guía** | Documento explicativo que orienta sobre cómo aplicar reglas, con opciones y ejemplos; nunca crea obligaciones. Si una práctica debe ser obligatoria, se eleva antes a una capa normativa. |
| **Capa** | Nivel de la arquitectura del estándar con responsabilidad y carácter propios (normativa, explicativa, soporte u operativa). Solo las capas normativas pueden crear obligaciones; ver §2 y §3. |
| **Nivel de madurez** | Grado de exigencia asignado a un componente desplegable según su riesgo real, no por tamaño ni líneas de código: **L1 — Básico**, **L2 — Estándar** o **L3 — Avanzado**. Cada nivel incluye íntegramente los requisitos de los niveles anteriores. |
| **Componente desplegable** | Unidad que se despliega, entrega, opera o mantiene por separado (servicio, sitio, curso, dispositivo, automatización, script); la definición no presupone software y el término se conserva. Si no se puede separar razonablemente, se clasifica el conjunto. El nivel se asigna por componente desplegable. |
| **Nivel base** | Nivel de un componente resultante de clasificar sus ocho dimensiones de riesgo con la regla del modelo de madurez. |
| **Nivel efectivo** | Máximo entre el nivel base de un componente y los refuerzos aplicables a una regla o área. Determina qué requisitos deben cumplirse. |
| **Refuerzo por área** | Nivel adicional de exigencia que se aplica a un área o conjunto de reglas a partir de una dimensión alta, sin reducir el nivel base del componente. Un refuerzo identifica controles adicionales o atención prioritaria; nunca rebaja, limita ni sustituye las obligaciones del nivel base (si el nivel base es L3, todas las áreas mantienen nivel efectivo L3; ver [core/maturity-model.md](maturity-model.md) §5.2–§5.3). |
| **Exención** | Autorización explícita y registrada para no aplicar una regla obligatoria concreta. Requiere motivo, alcance, fecha y revisión, y la aprobación que corresponda al nivel; nunca es implícita. Es la única vía para no cumplir una regla obligatoria. |
| **No aplica** | Estado de una regla cuya condición de aplicación no se da en el proyecto o componente (por ejemplo, no hay agentes, dependencias externas o uso de la tecnología de un perfil). No es una exención. |
| **Evidencia** | Registro verificable de qué se comprobó, cómo (comando, CI, revisión, documento o configuración), cuándo y con qué resultado; no expone secretos. Sin evidencia no se declara cumplimiento. |
| **Validación** | Comprobación de las reglas aplicables frente a evidencia, con estados y resultados registrados (revisión manual/checklist, comandos, tests y puertas de calidad). Es autodeclaración; no constituye certificación externa. |
| **Perfil tecnológico** | Adaptador normativo opt-in para un stack concreto que extiende CORE y niveles sin relajarlos ni duplicarlos. Sus reglas obligan solo si el proyecto lo adopta y usa la tecnología; ningún proyecto debe adoptar una tecnología que no usa. |
| **Documento secundario** | Documento de las capas 4–8 (guías, plantillas, workflows, sistema de validación e integración IA/adaptadores). Explica, ejemplifica, orquesta o verifica reglas existentes y no puede crear obligaciones nuevas. |
| **Zona** | Agrupación funcional de la arquitectura de la candidata 0.2.0: Constitución, Núcleo común, Dominios, Tecnologías, Adaptadores de agente y Plantillas/skills. Solo las reglas con identificador, disparador y evidencia crean obligaciones; las zonas no crean obligaciones por sí mismas. |
| **Constitución** | Documento meta-normativo que fija invariantes, principio, regla madre y formato de regla; no crea por sí solo obligaciones de checklist para proyectos. |
| **Núcleo común** | Mapa de lectura universal de un proyecto; no impone estructura interna ni crea obligaciones. |
| **Dominio** | Especialización por naturaleza del trabajo y necesidades propias; no la define la tecnología. Se documenta en [dominios/README.md](../dominios/README.md) como taxonomía experimental, sin obligaciones propias. |
| **Tecnología** | Perfil opt-in asociado a una herramienta o stack usado por el proyecto; solo obliga si se adopta y se usa. |
| **Adaptador de agente** | Integración concreta y sustituible con un agente o herramienta; no es dependencia arquitectónica del estándar. |

---

## 2. Capas y responsabilidades

El estándar se organiza en once capas (0–10). **Solo las capas normativas pueden crear obligaciones:** capas 0, 1 y 2, y capa 3 únicamente para los perfiles que el proyecto adopta. Las demás explican, ejemplifican, orquestan, verifican, registran o soportan la evolución del estándar y no crean obligaciones.

| Capa | Componente | Carácter | Responsabilidad | ¿Crea obligaciones? |
|---|---|---|---|---|
| 0 | Vocabulario y modelo de madurez | Normativa | Define práctica, regla, nivel, obligatoriedad, refuerzo, exención y evidencia; clasifica por riesgo y fija los requisitos por nivel. En v0.1, vocabulario y capas en `core/README.md`; modelo de madurez y requisitos en `core/maturity-model.md`. | Sí, mediante las reglas y requisitos del modelo de madurez; las definiciones de este README no crean obligaciones de conducta |
| 1 | CORE | Normativa | Diez reglas universales obligatorias (`CORE-01`…`CORE-10`) aplicables en todos los niveles; tecnológicamente agnósticas. | Sí |
| 2 | Requisitos por nivel (L2/L3) | Normativa | Añade garantías y requisitos según el nivel efectivo y los refuerzos por área (`L2-*`, `L3-*`). | Sí |
| 3 | Perfiles tecnológicos | Normativa solo si el proyecto adopta el perfil | Adapta CORE y niveles a un stack concreto sin duplicar ni relajar reglas; solo se activa si el proyecto usa la tecnología. | Sí, únicamente las reglas del perfil adoptado |
| 4 | Guías | Explicativa | Explica cómo aplicar las reglas, opciones y ejemplos; nunca obligaciones nuevas. | No |
| 5 | Plantillas | Soporte | Formatos mínimos copiables para README, `AGENTS.md`, ADR/MADR, registro de nivel/estado/exención y DoD; no crean obligaciones. | No |
| 6 | Workflows | Operativa | Procedimientos repetibles para validar y mantener; el inicio y la adopción corresponden a las skills `standard-project-init` y `standard-project-adopt`; citan reglas existentes y no crean obligaciones. | No |
| 7 | Sistema de validación | Operativa | Comprueba reglas con evidencia objetiva y define estados y puertas de calidad; las puertas comprueban reglas existentes y no crean obligaciones. | No |
| 8 | Integración con IA | Operativa portable y adaptadores | Contrato portable (`AGENTS.md`), autonomía, permisos, secretos y revisión humana; adaptadores por herramienta. Aplica reglas existentes (CORE-10 y requisitos de nivel) y no crea obligaciones. | No |
| 9 | Distribución, versionado y gobernanza | Soporte normativo | Cómo se consume, versiona, cambia, depreca y publica el estándar (SemVer, CHANGELOG, revisión anual y proceso de cambio). Rige la evolución del estándar; no añade obligaciones de conducta a los proyectos consumidores. | No (para proyectos consumidores) |
| 10 | Trazabilidad y decisiones | Soporte | Relaciona evidencia, fuentes, decisiones, reglas y validaciones; registra las decisiones del estándar. | No |

---

### 2.1 Zonas del sistema (desde la 0.2.0)

Las zonas son agrupaciones funcionales sin numeración propia:

| Zona | Dónde vive | Referencia |
|---|---|---|
| **Constitución** | Marco meta-normativo: invariantes, principio, regla madre y formato de regla. | [core/constitucion.md](constitucion.md) |
| **Núcleo común** | Mapa de lectura de una página y reglas y requisitos comunes existentes (`core/core-rules.md`, `core/maturity-model.md`, `core/documentation-system.md`). | [core/nucleo-comun.md](nucleo-comun.md) |
| **Dominios** | Taxonomía experimental por naturaleza del trabajo, separada de tecnologías y contextos transversales. | [dominios/README.md](../dominios/README.md) |
| **Tecnologías** | Perfiles opt-in existentes en `profiles/`. | `profiles/` |
| **Adaptadores de agente** | Contrato común portable, plantilla del contrato del proyecto y adaptadores por agente; OpenCode es consumidor, no centro arquitectónico. | [guides/contrato-de-agentes.md](../guides/contrato-de-agentes.md); [templates/AGENTS.md](../templates/AGENTS.md); [guides/opencode.md](../guides/opencode.md) |
| **Plantillas/skills** | Plantillas copiables y skills opcionales existentes. | `templates/`; `skills/` |

### 2.2 Correspondencia con las capas heredadas 0–10

Las capas 0–10 de la v0.1 se conservan como arquitectura heredada y no se renumeran. Su correspondencia con las zonas es la siguiente:

| Capa heredada | Zona o soporte |
|---|---|
| 0 — Vocabulario y modelo de madurez | Constitución / Núcleo común y soporte |
| 1 — CORE | Núcleo común |
| 2 — Requisitos por nivel (L2/L3) | Núcleo común |
| 3 — Perfiles tecnológicos | Tecnologías (y futura zona Dominios) |
| 4 — Guías | Soporte |
| 5 — Plantillas | Plantillas/skills |
| 6 — Workflows | Soporte |
| 7 — Sistema de validación | Soporte |
| 8 — Integración con IA | Adaptadores de agente y soporte |
| 9 — Distribución, versionado y gobernanza | Soporte |
| 10 — Trazabilidad y decisiones | Soporte |

Las referencias existentes a «capas 0–3» o a la numeración 0–10 mantienen su validez histórica hasta que los documentos correspondientes se revisen en su fase.

---

## 3. Regla de dependencia y precedencia normativa

### 3.1 Dependencias permitidas

- **CORE** no depende de niveles, perfiles, herramientas, guías, plantillas, workflows, validación ni adaptadores. Es universal y agnóstico de tecnología.
- Los **requisitos L2/L3** extienden CORE; no lo sustituyen ni lo reducen. Un nivel superior incluye íntegramente los requisitos de los niveles anteriores.
- Los **perfiles adoptados** extienden CORE y los niveles aplicables; no pueden relajarlos, no duplican reglas y citan por ID la regla que adaptan o concretan.
- **Guías, plantillas, workflows, sistema de validación, integración IA y adaptadores** dependen de las reglas normativas y las citan; nunca son fuente de obligaciones. Las capas normativas no dependen de documentos secundarios para definir una obligación.
- Si una capa no normativa necesita una obligación nueva, debe elevar la propuesta a la capa normativa mediante el proceso de cambio del estándar. Mientras no exista como regla con ID, validación y exención, no es obligatoria.
- El material histórico de investigación y diseño no forma parte de la distribución pública y no es normativo. Para el consumo, la fuente normativa es el documento materializado en `core/`, `profiles/`, `workflows/` y `validation/`.

### 3.2 Precedencia y conflicto

1. Todo proyecto cumple siempre el CORE, además de los requisitos de su nivel efectivo y de los perfiles que adopta.
2. Si CORE, nivel y perfil coinciden en una obligación, se cumple una vez y se documenta una vez.
3. Ante dos reglas aplicables, se cumple la **más exigente**. Ningún perfil ni nivel puede relajar CORE.
4. Una exención solo aplica a una regla obligatoria concreta y debe estar registrada con motivo, alcance, fecha, revisión y aprobador según el nivel. No existen exenciones implícitas. Una regla no aplicable se registra como «no aplica», que no es una exención.
5. Ninguna guía, plantilla, workflow, validación, integración IA o adaptador puede crear, modificar o relajar obligaciones. Si contradice una regla aplicable, prevalece la regla.
6. Una herramienta concreta nunca es la única forma de cumplir una regla: la regla describe el comportamiento o resultado verificable; la herramienta es un ejemplo o una implementación admitida.

---

## 4. Obligación, recomendación y guía

| Categoría | ¿Crea obligación? | Si no se aplica o se omite | ¿Exige exención registrada? | Dónde puede aparecer |
|---|---|---|---|---|
| **Obligación** | Sí, si la regla es aplicable al proyecto, componente o área | Es una brecha y no permite declarar cumplimiento del nivel | Sí, solo mediante exención registrada | CORE, requisitos L2/L3, perfiles adoptados (capas 0–3) |
| **Recomendación** | No | No bloquea ni exige exención | No | Guías, notas y textos de apoyo; también observaciones etiquetadas como recomendación en otros documentos |
| **Guía** | No | No es objeto de validación como requisito | No | Capa 4 (documento explicativo) |

**Regla frente a documentos secundarios:** guías, plantillas, workflows, sistema de validación, integración IA y adaptadores no crean obligaciones nuevas. Si formulan una práctica que debe ser obligatoria, debe existir previamente como regla en CORE, en los requisitos de nivel o en un perfil adoptado, con ID, definición única, validación y exención. Las puertas de calidad y el checklist comprueban reglas existentes; no añaden requisitos.

---

## 5. Referencias de procedencia

La procedencia y evolución del estándar se describen en [decisions/provenance.md](../decisions/provenance.md). Para el consumo, las fuentes normativas son este documento, [core/core-rules.md](core-rules.md), [core/maturity-model.md](maturity-model.md) y [core/documentation-system.md](documentation-system.md); las decisiones vigentes están en [decisions/](../decisions/README.md).
