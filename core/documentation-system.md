# Sistema documental

**Estado:** documento vigente (0.2.0) que materializa el sistema documental; no crea obligaciones nuevas ni reglas propias.
**Alcance:** proyectos y componentes que adoptan el estándar, en L1, L2 y L3.
**Relación:** el vocabulario, las capas y la precedencia se rigen por [core/README.md](README.md); las obligaciones universales están en [core/core-rules.md](core-rules.md); los requisitos por nivel, refuerzos y exenciones están en [core/maturity-model.md](maturity-model.md). Las obligaciones citadas por ID viven en esos documentos; este documento organiza y concreta su aplicación documental sin añadir requisitos ni identificadores nuevos.
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md).
**Decisiones aplicadas:** D-5, H-1, H-2, H-3, H-4, I-6, C-5 (R-01) y C-3.

---

## 0. Categorías de lectura

| Categoría | Significado | Dónde se declara |
|---|---|---|
| **Obligatorio** | Práctica exigible por una regla `CORE-*`, `L2-*` o `L3-*` aplicable. Incumplirla sin exención registrada es una brecha y no permite declarar cumplimiento del nivel. | Capas normativas 0–3 ([core/README.md](README.md) §2 y §4). |
| **Recomendado** | Práctica sugerida que no obliga: si se omite no requiere exención ni bloquea la validación; si se adopta no se convierte en requisito. | Notas y criterios explicativos. |
| **Opcional** | Alternativa o medio admitido que no es exigible; su ausencia no incumple la regla mientras se cumpla el comportamiento obligatorio. | Capas normativas y criterios explicativos. |
| **No aplica** | La condición de aplicación de la regla no se da en el proyecto o componente. Se registra con su motivo; no es una exención ni requiere aprobación de exención. | [core/README.md](README.md) §1 y §3.2; [core/maturity-model.md](maturity-model.md) §8.1. |

Cuando una parte de este documento no incluye un ID de regla `CORE-*`, `L2-*` o `L3-*`, es guía o recomendación práctica del diseño y **no crea una obligación normativa**. Las plantillas mínimas corresponden a MVP-05 y no se crean aquí.

---

## 1. Principios y objetivos

El sistema documental define cómo organizar, crear, mantener y validar la documentación de un proyecto según su nivel de madurez, con una fuente única por tipo de información y sin burocracia innecesaria.

**Aplicación a proyectos no software:** este sistema rige cualquier proyecto del estándar, con repositorio o sin él (documentación, formación, hardware, infraestructura). El [Núcleo común](nucleo-comun.md) ofrece el mapa de lectura y el [mapa del taller](../guides/mapa-taller-y-esqueleto.md) orienta sobre lugares posibles; este documento no los duplica ni impone `docs/` ni una organización común de carpetas. El soporte natural del proyecto (curso, carpeta compartida, dispositivo) es el lugar de trabajo, y el estado único puede vivir en un registro equivalente único y localizable cuando no exista repositorio (§16).

Objetivos:

- Facilitar que cualquier persona o agente comprenda, ejecute, opere, mantenga o decida sobre el proyecto.
- Mantener la documentación veraz, comprobable y actualizada, de modo que el estado del proyecto pueda reconstruirse desde el repositorio tras una pausa.
- Adaptar la exigencia al riesgo real del componente: L1 cabe en el README; L2 añade lo mínimo para operar y mantener; L3 añade arquitectura, decisiones, operación y cumplimiento cuando aplique.
- Evitar duplicidades, contradicciones y documentos que envejecen sin control.

Principios de diseño (orientación para aplicar las reglas existentes, no obligaciones nuevas):

1. **Documentación útil, no burocracia:** solo se crea un documento si alguien lo va a usar para comprender, ejecutar, operar, mantener o decidir. Lo aspiracional va al estado o a pendientes, nunca al README o `AGENTS.md` como si existiera.
2. **Fuente única y enlaces:** un dato se declara una vez y el resto lo enlaza; si dos documentos necesitan el mismo dato, uno es canónico y el otro lo referencia o verifica su coincidencia.
3. **Descriptivo y veraz:** se documenta lo que existe; comandos, cifras y enlaces deben poder comprobarse (CORE-02).
4. **Adaptado al nivel:** cada nivel incluye íntegramente los requisitos del anterior; no se exige documentación de L3 a un componente L1.
5. **Idioma del proyecto o del usuario (H-4):** el contenido usa el idioma del proyecto; los términos técnicos y nombres convencionales (`AGENTS.md`, `SKILL.md`, `README.md`, `CHANGELOG.md`) permanecen en inglés (B-5).
6. **Pocos documentos vivos:** retirar o archivar antes de añadir; marcar estado y fecha de revisión cuando ayude a saber qué sigue vigente.
7. **Docs as Code:** los documentos viven versionados en el repositorio y siguen el mismo flujo de revisión y validación que el código (FW-10).

---

## 2. Taxonomía, ubicación y fuente única

Tabla de documentos del sistema documental. Las condiciones de obligatoriedad se detallan en §3; las reglas normativas aplicables figuran por ID.

| Documento / tipo | Propósito | Dónde vive | Carácter por nivel | Fuente de verdad | Se actualiza cuando… | Respaldo |
|---|---|---|---|---|---|---|
| **README** | Puerta de entrada y contrato mínimo. | `README.md` raíz. | Obligatorio en L1/L2/L3. | El propio README. | Cambia propósito, requisitos, ejecución, configuración, tests, licencia o estado. | CORE-02, CORE-08. |
| **Documentación funcional / de uso** | Qué hace para el usuario, casos de uso, ejemplos. | README si es corta; `docs/usage.md` o similar si crece. | L1: opcional (sección del README si aporta). L2/L3: condicional cuando existen usuarios o flujo no obvio; no exige archivo separado. | README/docs de uso. | Cambia comportamiento o interfaz de usuario. |; L2-03/L2-09 cuando aplique. |
| **Instalación y configuración** | Requisitos, puesta en marcha, variables/entorno, valores de ejemplo. | README; guía separada en L2/L3 si es extensa. | Mínimo en README obligatorio en L1/L2/L3; guía ampliada L2/L3 condicional si la configuración es compleja. | README/guía de configuración y `.env.example`. | Cambian dependencias, entorno o configuración. | CORE-02, CORE-03; L2-09. |
| **Documentación técnica** | Cómo está organizado el código, módulos, flujos de datos, conceptos no obvios. | Sección breve en README o `docs/` según tamaño. | L1: opcional si no es evidente. L2: breve. L3: junto con arquitectura. | Código y docs técnicos. | Cambian estructura, flujos o conceptos clave. | L2-03, L3-01. |
| **Arquitectura** | Contexto, contenedores/componentes, integraciones y datos relevantes. | `docs/architecture.md` o equivalente. | L1: no exigida (opcional si aporta). L2: obligatoria breve (diagrama/esquema + integraciones/datos). L3: completa con riesgos y decisiones. | Docs de arquitectura + ADR. | Cambian componentes, integraciones, datos o riesgos. | L2-03, L3-01, H-2. |
| **ADR / registro de decisiones** | Por qué se tomó una decisión significativa, alternativas y consecuencias. | `docs/adr/` (índice en `docs/adr/README.md` si hay varios) o registro equivalente versionado. | L1: recomendado. L2: obligatorio para decisiones significativas, formato ligero. L3: obligatorio con formato MADR/ADR. | ADR; no se copia en README. | Se toma una decisión; los ADR aceptados no se editan salvo enlaces o erratas. | L2-03, L3-01. |
| **CHANGELOG y versiones** | Qué cambió entre versiones y trazabilidad de releases. | `CHANGELOG.md` (+ `VERSION` o manifiesto del ecosistema). | L1: no obligatorio. L2: recomendado en todo L2 y obligatorio cuando hay releases versionadas o consumidores externos. L3: hereda L2. | `CHANGELOG.md` y tag/versión del proyecto. | Cada release o cambio relevante. | L2-05, H-3, CORE-08. |
| **Testing** | Cómo se ejecutan las pruebas, qué cubren y estrategia por riesgo. | README (comando) + `docs/testing.md` si la estrategia es compleja. | Comando en README obligatorio en L1/L2/L3 cuando hay tests; estrategia escrita L2/L3 condicional cuando hay integración/E2E. | Comando documentado y suite de tests. | Cambian tests, herramientas o estrategia. | CORE-02, CORE-06, L2-02, L3-03. |
| **Operación y mantenimiento** | Despliegue, logs, healthchecks, backups/restauración, rollback, runbooks, diagnóstico. | `docs/operations.md`, `docs/runbooks/`, `docs/troubleshooting.md` según necesidad. | L1: backups y restauración exigibles cuando existen datos no regenerables. L2: logs que evitan datos sensibles; healthchecks exigibles cuando se despliega como servicio; backups y restauración comprobada exigibles cuando existen datos no regenerables; rollback documentado conforme a `L2-07`. L3: runbooks, observabilidad, mantenimiento. | Runbooks/docs de operación. | Cambian despliegue, infraestructura, backups o procedimientos. | L2-07, L3-04, L3-05. |
| **Documentación de APIs** | Contrato de API: endpoints, entradas/salidas, errores, autenticación, versión. | `docs/api/` o generada desde contrato (OpenAPI si es HTTP). | L1: no exigida. L2/L3: condicional cuando existe una API expuesta a otros consumidores. | Contrato/definición de API. | Cambia el contrato. | L2-09; refuerzo por integraciones. |
| **Guía para agentes (`AGENTS.md`)** | Contrato breve para agentes: propósito, comandos, convenciones no obvias, límites, enlaces. | `AGENTS.md` raíz; subdirectorios solo si está justificado en L3/monorepo. | L1: recomendado si se usan agentes. L2/L3: obligatorio si se usan agentes. Sin agentes: no aplica (registrado). | `AGENTS.md`; detalle en docs enlazados. | Cambian comandos, convenciones, límites o alcance. | CORE-10, L2-08 (titular), L2-09 remite; D-5, I-6. |
| **Estado, nivel y exenciones** | Nivel de riesgo, perfiles, estado actual, en curso, pendientes, próximo paso, exenciones y última validación. | L1: sección «Nivel y estado» del README. L2/L3: `docs/state.md` (el README enlaza). | L1: clasificación de las ocho dimensiones recomendada; registro de exenciones obligatorio cuando existen exenciones. L2/L3: visible y actualizado. | Registro de estado/exenciones. | Cambia nivel, alcance, próximo paso, exención o cierre de ronda. | C-5/DR-05, C-3; L2-09, L2-03, L3-01; [core/maturity-model.md](maturity-model.md) §8–§9. |
| **Licencia / decisión legal** | Licencia del proyecto o declaración de ausencia; documentación legal aplicable. | `LICENSE` o sección en README; docs legales en L3 si aplica. | L1/L2/L3: decisión explícita obligatoria (archivo `LICENSE` válido o decisión en el README, sin duplicación). Docs legales L3 condicional cuando exista obligación aplicable. | Archivo de licencia/README/docs legales. | Cambia la licencia o el marco legal aplicable. | CORE-08, L3-06. |

### 2.1 Regla de no duplicación

Criterios para mantener una fuente única:

- **README enlaza, no copia guías extensas** (CORE-02).
- **`AGENTS.md` enlaza a README y docs**; solo repite comandos esenciales si aporta valor inmediato y deben coincidir con la fuente canónica (L2-08, CORE-10).
- **La arquitectura se documenta una vez**; el ADR registra decisiones, no repite el diagrama completo.
- **El CHANGELOG no sustituye al estado/pendientes**; el estado no repite el historial de versiones.
- **Las cifras que puedan generarse** (número de tests, líneas, etc.) no se escriben a mano en documentos; se enlaza al comando o salida.
- **El registro de estado es único por proyecto:** sección del README en L1 y `docs/state.md` en L2/L3; el otro lugar solo enlaza (C-5/DR-05; [core/maturity-model.md](maturity-model.md) §9).
- **Un dato, un lugar:** si dos documentos necesitan el mismo dato, se declara cuál es canónico y el otro lo referencia o comprueba coincidencia.

---

## 3. Estructura documental y mínimos por nivel

Esta sección concreta `L2-09` y los mínimos documentales; no añade obligaciones distintas. Cada nivel incluye íntegramente los requisitos del anterior ([core/maturity-model.md](maturity-model.md) §2). Las condiciones «no aplica» se registran como tales y no son exenciones.

### 3.1 L1 — Básico

| Documento | Contenido mínimo | Respaldo / trazabilidad |
|---|---|---|
| `README.md` | Propósito, requisitos, cómo ejecutar, cómo configurar (o «no requiere configuración»), cómo probar (o declaración de ausencia justificada). Decisión de licencia documentada conforme a CORE-08: archivo `LICENSE` válido o decisión explícita en el README («uso interno / sin licencia»); si ya existe un `LICENSE` válido, no es necesario duplicar la licencia en el README. Enlaces a docs si existen (práctica recomendada según). | CORE-02, CORE-08. |
| `AGENTS.md` | Recomendado si se usan agentes; contenido breve según `core/documentation-system.md` §15. | CORE-10, D-5; recomendación en L1. |
| Registro de nivel/exenciones | Clasificación de las ocho dimensiones y nivel: recomendada. Registro de exenciones: obligatorio cuando existen exenciones. Vive en la sección «Nivel y estado» del README (canónica en L1). | C-5/DR-05, C-3; [core/maturity-model.md](maturity-model.md) §8–§9. |
| Backup/recuperación | Solo si hay datos no regenerables: aplica `L2-07` y debe existir procedimiento documentado y restauración comprobada. | L2-07; [core/maturity-model.md](maturity-model.md) §3 y §6.4. |

### 3.2 L2 — Estándar

Todo lo de L1, más:

| Documento | Contenido mínimo | Respaldo / trazabilidad |
|---|---|---|
| `AGENTS.md` | Obligatorio si se usan agentes: propósito, comandos exactos, convenciones no obvias, límites y enlaces. | L2-08 (titular), L2-09 remite; CORE-10. |
| Arquitectura breve | Contexto/contenedores o equivalente + integraciones y datos relevantes (texto + un diagrama o esquema). | L2-03, H-2. |
| ADR/MADR | Para decisiones significativas, formato ligero. | L2-03. |
| Configuración / API | Guía de configuración si hay varias variables o flujos; documentación de API si existe API. | L2-09, CORE-02/CORE-03. |
| Estado / pendientes | `docs/state.md` canónico con nivel, exenciones, estado, en curso, pendientes/próximo paso, última revisión y última validación; el README enlaza y no duplica. | L2-09, C-5/DR-05; [core/maturity-model.md](maturity-model.md) §9. |
| CHANGELOG | Cuando hay releases versionadas o consumidores externos; recomendado en todo L2. | L2-05, H-3. |
| Operación | Logs que evitan datos sensibles; healthchecks exigibles cuando se despliega como servicio; backups automáticos y restauración comprobada exigibles cuando existen datos no regenerables; rollback documentado. | L2-07. |
| Testing | Estrategia breve por riesgo y pruebas de integración si aplica. | L2-02, CORE-06. |
| Deuda técnica | Lista breve registrada en el estado/docs con impacto, responsable y siguiente paso. | L2-03, L2-09; [core/maturity-model.md](maturity-model.md) §10. |

### 3.3 L3 — Avanzado

Todo lo de L2, más:

| Documento | Contenido mínimo | Respaldo / trazabilidad |
|---|---|---|
| Índice documental | Mapa con estado (`vigente` / `histórico` / `por verificar`) y fecha de revisión; fuente de verdad declarada. | L3-01. |
| Arquitectura completa | Contexto/contenedores/componentes relevantes, integraciones, datos, riesgos y decisiones; no se exige C4 nivel 4. | L3-01, H-2. |
| ADR | Obligatorios para decisiones significativas, con consecuencias y estado. | L3-01. |
| Runbooks y operación | Despliegue, rollback, backup/restauración, alertas, diagnóstico y respuesta a incidentes. | L3-05, L3-04. |
| Postmortems | Para incidentes relevantes, sin culpabilización y con acciones. | L3-04. |
| Documentación legal / privacidad | Cuando aplique según `L3-06`; incluye evaluación humana y medidas, no certificación. | L3-06. |
| Estrategia de pruebas y mantenimiento | Estrategia por riesgo, E2E críticos, gestión de flaky, calendario de mantenimiento y caducidades. | L3-03, L3-05, L3-01. |
| `AGENTS.md` (y subdirectorios si aplica) | Contrato verificado; en L3 con agentes, auditoría/sandbox se documentan en el área de operación/IA. | L2-08, L3-07, CORE-10. |

La exención típica de `L3-01` para sistemas pequeños con una sola dimensión reforzada no es automática: requiere registro conforme a [core/maturity-model.md](maturity-model.md) §6.3 y §8.

### 3.4 Aplicación práctica

Orientación para aplicar los mínimos anteriores (no crea obligaciones):

- **Proyecto L1 nuevo:** completar los bloques mínimos del README; añadir `.gitignore`, `.env.example` si hay configuración y documentar la licencia/decisión (`LICENSE` válido o decisión explícita, sin duplicar); registrar opcionalmente la clasificación breve recomendada en el README; si se usa un agente, añadir `AGENTS.md` breve; ejecutar la validación con el autochequeo de L1. Resultado: un README útil y verificable, sin `docs/` vacío ni formularios.
- **Proyecto L2 existente (adaptación incremental, B-4):** no reescribir toda la documentación; crear/ajustar el README con los mínimos que falten; crear `docs/state.md` como registro canónico con nivel, exenciones, deuda y próximo paso; añadir arquitectura breve y ADR para decisiones futuras significativas; documentar la deuda existente en el estado y aplicar el estándar a los cambios nuevos; enlazar desde el README y no duplicar.
- **Proyecto L3:** además de lo anterior, índice con estados, ADR, runbooks, operación y documentación legal si aplica. El estado y los pendientes viven en un único lugar; los planes cerrados se archivan como históricos.

---

## 4. README como punto de entrada

El README raíz es la puerta de entrada y el contrato mínimo del proyecto (CORE-02; D-5).

Contenido mínimo, sin secciones rígidas ni longitudes impuestas:

| # | Bloque | Contenido | Carácter |
|---|---|---|---|
| 1 | **Propósito** | Qué resuelve el proyecto en una o dos frases. | Obligatorio (CORE-02). |
| 2 | **Requisitos** | Lenguaje, dependencias del sistema, servicios necesarios. | Obligatorio (CORE-02). |
| 3 | **Ejecución** | Comando(s) exactos para arrancar. | Obligatorio (CORE-02). |
| 4 | **Configuración** | Variables/archivos necesarios y enlace a `.env.example`; si no requiere, decirlo. | Obligatorio (CORE-02, CORE-03). |
| 5 | **Tests** | Comando exacto o declaración de que no hay tests y por qué (script lineal, prototipo, etc.). | Obligatorio (CORE-02, CORE-06). |
| 6 | **Licencia / decisión** | Decisión documentada conforme a CORE-08: archivo `LICENSE` válido o «uso interno / sin licencia» explícito. Si existe un `LICENSE` válido, no es necesario duplicar la licencia en el README; puede omitirse o enlazarse. | Obligatorio decidir y documentar (CORE-08); no obliga a duplicar en el README. |
| 7 | **Enlaces** | Documentación adicional, estado/nivel si existe, agentes si existe `AGENTS.md`. | Recomendado práctico; no es una sección rígida obligatoria. |

Reglas de contenido:

- Los comandos documentados deben existir y ser ejecutables; el contenido describe lo que existe, no lo que se desea (CORE-02).
- Un proyecto privado o interno puede omitir información sensible (URLs internas, credenciales), pero no los bloques mínimos (CORE-02, `Exenciones permitidas`).
- El README no copia guías extensas ni el contenido de `docs/`; enlaza (CORE-02).
- En L1, cuando se registra nivel o exención, la sección «Nivel y estado» del README es la ubicación canónica; la clasificación de las ocho dimensiones es recomendada y el registro de exenciones es obligatorio cuando existen exenciones (C-5/DR-05, C-3). En L2/L3 el README enlaza `docs/state.md` y no copia la tabla (§16).
- El contenido usa el idioma del proyecto o del usuario y los nombres convencionales en inglés (H-4, B-5).
- La plantilla mínima de README corresponde a MVP-05 (H-1); este documento no la crea.

---

## 5. Documentación funcional y de uso

Describe qué hace el sistema para el usuario, casos de uso y ejemplos.

- **Dónde vive:** sección del README si es corta; `docs/usage.md` o similar si crece.
- **Carácter:** no es un documento universal obligatorio. En L1 puede ser una sección del README; en L2/L3 es condicional cuando existen usuarios o flujos no obvios, y puede seguir residiendo en el README (L2-03/L2-09 cuando aplique).
- **Prohibición de duplicar:** no repite la configuración ni el contrato de API; enlaza a sus fuentes.
- **Actualización:** cambia el comportamiento o la interfaz de usuario.

---

## 6. Documentación técnica

Explica cómo está organizado el código, módulos, flujos de datos y conceptos no obvios.

- **Ubicación:** sección breve en README o `docs/` según el tamaño del proyecto.
- **Carácter por nivel:** L1 opcional (solo si no es evidente); L2 breve obligatoria (L2-03); L3 junto con la documentación de arquitectura (L2-03/L3-01).
- **Fuente de verdad:** el código y los documentos técnicos; no se duplican comandos ni decisiones ya cubiertos por README/ADR.
- **Actualización:** cambian la estructura, los flujos o los conceptos clave.

---

## 7. Documentación de arquitectura

Describe contexto, contenedores/componentes, integraciones y datos relevantes (H-2).

- **Ubicación:** `docs/architecture.md` o equivalente.
- **L2:** obligatoria breve: contexto/contenedores o equivalente + integraciones y datos relevantes (texto + un diagrama o esquema). No se exige una arquitectura formal completa (`L2-03`; H-2).
- **L3:** completa con riesgos y decisiones, sin exigir C4 nivel 4 (`L3-01`; H-2).
- **Fuente de verdad:** documentos de arquitectura + ADR. La arquitectura se documenta una vez; el ADR registra por qué se decidió y no repite el diagrama completo.
- **L1:** no exigida; opcional si aporta.
- **Actualización:** cambian componentes, integraciones, datos o riesgos.

---

## 8. ADR y registro de decisiones

Registra por qué se tomó una decisión significativa, las alternativas consideradas y sus consecuencias.

- **Cuándo:** decisiones significativas de arquitectura, seguridad, datos, infraestructura, historial o versionado. L1 recomendado; L2 obligatorio para decisiones significativas con formato ligero (L2-03); L3 obligatorio (L3-01).
- **Formato MADR ligero:** título, fecha, estado (`propuesta` / `aceptada` / `reemplazada` / `obsoleta`), contexto, opciones consideradas, decisión y consecuencias.
- **Ubicación:** `docs/adr/NNNN-title.md` o registro equivalente versionado; índice breve si hay varios.
- **Regla de uso:** no se reescribe un ADR aceptado; una decisión posterior lo reemplaza y lo referencia. El estándar no exige una herramienta de generación de ADR; la plantilla Markdown basta (su formato corresponde a MVP-05).
- **Separación:** el ADR no sustituye al CHANGELOG; el CHANGELOG dice qué cambió y el ADR por qué.

---

## 9. CHANGELOG y gestión de versiones

Registra qué cambió entre versiones y la trazabilidad de releases (L2-05; H-3).

- **Obligatoriedad:** L1 no obligatorio; L2 recomendado en todo L2 y obligatorio cuando hay releases versionadas o consumidores externos; L3 hereda L2 (L2-05, H-3).
- **Ubicación:** `CHANGELOG.md` (+ `VERSION` o manifiesto del ecosistema). El formato puede ser Keep a Changelog o equivalente (L2-05).
- **Versionado:** SemVer para librerías, APIs y artefactos con consumidores (E-4); los tags y versiones apuntan a commits integrados (CORE-08; L2-05). En servicios, changelog y trazabilidad del despliegue cuando corresponda; no se impone SemVer obligatorio a un servicio sin consumidores versionados (L2-05, exención típica).
- **Commits:** Conventional Commits recomendado; obligatorio solo si el changelog o versionado automatizado dependen de él (E-3).
- **Separación de fuentes:** el CHANGELOG no sustituye al estado/pendientes y el estado no repite el historial de versiones.
- **Actualización:** cada release o cambio relevante; no se escriben contadores manuales que envejezcan.

---

## 10. Instalación y configuración

Documenta requisitos, puesta en marcha, variables/entorno y valores de ejemplo (CORE-02, CORE-03).

- **Mínimo obligatorio en README (L1/L2/L3):** requisitos, cómo ejecutar, cómo configurar o indicar que no requiere configuración (CORE-02). Si hay configuración, existe `.env.example` o ejemplo equivalente sin valores reales (CORE-03).
- **Guía ampliada:** en L2/L3 cuando la configuración es compleja o hay varias variables/flujos (L2-09); puede vivir en documento separado enlazado desde el README.
- **Secretos:** ningún secreto real en repositorio, historial, logs ni ejemplos versionados (CORE-03); los ejemplos usan valores ficticios y no funcionales.
- **Fuente de verdad:** README/guía de configuración y `.env.example`. El resto de documentos enlaza; no duplica la lista de variables.
- **Actualización:** cambian dependencias, entorno o configuración.

---

## 11. Uso y operación

Cubre cómo se usa el sistema y cómo se despliega, observa, respalda y recupera.

- **Uso:** documentación funcional/de uso (§5) y README; sin duplicar entre ambos.
- **L1:** solo si hay datos no regenerables, procedimiento documentado de backup/recuperación con restauración comprobada (activa L2-07 por dimensión 2; [core/maturity-model.md](maturity-model.md) §3 y §6.4).
- **L2:** logs que evitan datos sensibles; healthchecks exigibles cuando se despliega como servicio; backups automáticos y restauración comprobada exigibles cuando existen datos no regenerables; rollback documentado conforme a `L2-07`.
- **L3:** runbooks de despliegue, rollback, backup/restauración, alertas, diagnóstico y respuesta a incidentes; observabilidad, mantenimiento y caducidades planificados (L3-04, L3-05).
- **Ubicación:** `docs/operations.md`, `docs/runbooks/` o `docs/troubleshooting.md` según necesidad; no se crean carpetas o documentos vacíos.
- **Fuente de verdad:** runbooks y documentos de operación.
- **Actualización:** cambian despliegue, infraestructura, backups o procedimientos.

---

## 12. Testing y validación

Documenta cómo se ejecutan las pruebas, qué cubren y la estrategia por riesgo.

- **Comando en README:** obligatorio en todos los niveles cuando hay tests (CORE-02, CORE-06). Si no hay tests, se declara en el README y se justifica el motivo (CORE-02; exención de script lineal en CORE-06).
- **Estrategia escrita:** en L2/L3 cuando hay integración o E2E o la estrategia es compleja; puede vivir en `docs/testing.md` enlazado desde el README (L2-02, L3-03).
- **Alcance por nivel:** L1 unitarios de lógica no trivial y regresión; L2 añade integración si hay persistencia/integraciones; L3 añade E2E críticos, estrategia por riesgo, gestión de flaky y pruebas de seguridad/carga cuando aplique. Sin umbral global obligatorio de cobertura (F-3; L2-02, L3-03).
- **Validación de la documentación:** los comandos documentados se ejecutan (manual en L1; en L2+ puede apoyarse en la puerta de calidad `L2-01`, con CI si existe o comandos locales registrados, sin que la CI sea obligatoria). La comprobación de enlaces y coherencia versión/tag/CHANGELOG puede automatizarse en V1, no es requisito de la v0.1 (R-02).
- **Fuente de verdad:** comando documentado y suite de tests.
- **Actualización:** cambian tests, herramientas o estrategia.

---

## 13. Mantenimiento y resolución de problemas

Documenta el mantenimiento planificado y el diagnóstico de problemas.

- **Ubicación:** `docs/operations.md`, `docs/runbooks/` o `docs/troubleshooting.md` según necesidad; no son obligatorios si no existen procedimientos o problemas que documentar.
- **L2:** rollback documentado (L2-07); la deuda técnica y las tareas pendientes se registran en el estado/docs con impacto, responsable y siguiente paso (L2-03, L2-09).
- **L3:** runbooks, mantenimiento y caducidades planificados, diagnóstico y respuesta a incidentes (L3-05, L3-04); postmortems para incidentes relevantes, sin culpabilización y con acciones (L3-04).
- **Troubleshooting:** guía práctica para problemas recurrentes relevantes; enlaza a runbooks y no duplica procedimientos de operación.
- **Fuente de verdad:** runbooks y documentos de operación.
- **Actualización:** cambian procedimientos o un incidente revela una laguna; los planes cerrados pasan a históricos.

---

## 14. Documentación de APIs (cuando corresponda)

Documenta el contrato de una API expuesta a otros consumidores.

- **Aplicabilidad:** condicional a que exista una API expuesta a otros consumidores (L2/L3). Si no existe API, se registra «no aplica» y no se crea el documento (L2-09: «proyectos sin interfaz/API no necesitan doc de API»).
- **Contenido:** endpoints, entradas/salidas, errores, autenticación y versión.
- **Ubicación:** `docs/api/` o documentación generada desde el contrato (OpenAPI si es HTTP).
- **Fuente de verdad:** contrato/definición de API; README y guías enlazan, no copian el contrato.
- **Actualización:** cambia el contrato.
- **Trazabilidad:** `L2-09` («guía de configuración/API si aplica») y refuerzo por integraciones cuando aplique.

---

## 15. Documentación y agentes de IA

`AGENTS.md` es el contrato portable y breve para agentes del proyecto.

- **Obligatoriedad:** L1 recomendado si se usan agentes; L2/L3 obligatorio si se usan agentes (L2-08 es la regla titular; L2-09 remite a L2-08; CORE-10; D-5). Si no se usan agentes, no aplica y se registra.
- **Contenido mínimo** (I-6; D-5): propósito, comandos exactos (arranque, tests, lint/formato, verificación; si no hay alguno, decirlo), convenciones no obvias, límites (qué no puede hacer y qué requiere confirmación humana) y enlaces a README, estado, arquitectura, ADR y docs relevantes. Sin secciones rígidas ni límite duro de extensión; 40–100 líneas es una referencia orientativa de brevedad, no bloqueante.
- **Mapa de información:** el propósito y los comandos viven en README/`AGENTS.md` (si se repiten deben coincidir); nivel/estado/pendientes en el registro canónico (§16); arquitectura y decisiones en sus docs/ADR; `AGENTS.md` solo resume lo necesario y enlaza.
- **Actualización:** cambian comandos, convenciones, límites o alcance; se revisa al cerrar ronda/release y en la reentrada.
- **L3:** subdirectorios de `AGENTS.md` solo si hay instrucciones realmente locales; auditoría y sandbox se documentan en el área de operación/IA (L3-07).
- **Seguridad y responsabilidad:** `AGENTS.md` es declarativo y no es una barrera de seguridad; los permisos efectivos de la herramienta y las aprobaciones humanas aplican conforme a CORE-09, CORE-10. Un agente no modifica sus propias reglas, permisos o límites sin revisión y aprobación humana.
- **Plantilla:** la plantilla mínima de `AGENTS.md` corresponde a su componente en el Incremento 4 (MVP-08) según el plan; este documento no la crea.

---

## 16. Registro de estado, nivel y exenciones (C-5 resuelta)

Ubicación canónica única (R-01; [core/maturity-model.md](maturity-model.md) §9):

- **L1:** la clasificación de las ocho dimensiones en L1 es recomendada. El registro de exenciones es obligatorio cuando existen exenciones (C-3). La sección «Nivel y estado» del README es la ubicación canónica en L1 y puede incluir fecha, versión del estándar, dimensiones/nivel, perfiles adoptados, exenciones (si hay) y próximo paso; no se añaden obligaciones documentales adicionales para L1.
- **L2/L3:** `docs/state.md` como fuente única, o registro equivalente único y localizable cuando el soporte natural del proyecto no es un repositorio (curso, dispositivo, carpeta compartida). El invariante es la fuente única, no el nombre del archivo. Contiene nivel, refuerzos, exenciones (tabla con los campos de [core/maturity-model.md](maturity-model.md) §8), estado actual, en curso, pendientes/decisiones, último cierre/próximo paso y última validación. El README o la entrada enlaza y no copia la tabla (L2-09; C-5/DR-05).
- **Sin duplicidad:** no se crean dos registros (README y archivo, o dos registros equivalentes) con datos contradictorios; el canónico es el indicado por nivel y el otro solo enlaza.
- **Formato:** el formato exacto de la plantilla se cierra en Fase 2/MVP-05 y se ajusta con los pilotos sin cambiar la fuente única.
- **Separación del CHANGELOG:** el estado registra situación, pendientes y próximo paso; el CHANGELOG registra cambios por versión.

---

## 17. Reglas para mantener la documentación actualizada y fresca

Los mecanismos de este apartado se aplican según el nivel y la regla que los respalda; cuando no hay ID de regla, son criterio de mantenimiento del sistema documental.

| Mecanismo | Regla práctica | Respaldo / carácter |
|---|---|---|
| **Fecha de revisión** | Los documentos importantes (README, estado, arquitectura, runbooks, `AGENTS.md`) llevan fecha de última revisión o declaración equivalente. | Criterio; en el índice L3 es requisito de L3-01. |
| **Estados** | En L3, cada documento del índice es `vigente`, `histórico` o `por verificar` (L3-01). En L1/L2, no dejar documentos obsoletos sin marcar. | L3-01 para L3; criterio para L1/L2. |
| **Disparadores de actualización** | Al cerrar ronda/release, al cambiar comandos, estructura o configuración, al cambiar exposición o datos, al retomar tras una pausa y al actualizar el estándar. | Criterio del sistema; complementa CORE-02, L2-01 y §2 de este documento. |
| **Revisión de reentrada** | Checklist de reentrada: leer README y estado; ejecutar comandos documentados; revisar seguridad; verificar `AGENTS.md` contra la configuración real; comprobar Git; registrar siguiente paso. | Criterio de reentrada; base del workflow `MAINTAIN` (futuro). |
| **Verificación** | Los comandos documentados se ejecutan: manual en L1; en L2+ puede apoyarse en `L2-01` (CI si existe o comandos locales registrados). Enlaces y coherencia versión/tag/CHANGELOG pueden automatizarse en V1. | CORE-02; L2-01. |
| **Retirar antes de añadir** | Si un documento no se usa o duplica a otro, se elimina o se marca/archiva como histórico. En el estándar no existe carpeta `archive/`. | Criterio del sistema; L3-01 para estados del índice. |
| **Sin cifras manuales** | No escribir contadores que envejecen; enlazar al comando o generar la cifra. | Criterio del sistema. |

Actualización por documento: usar la columna «Se actualiza cuando…» de §2 y los disparadores anteriores.

---

## 18. Criterios para evitar duplicidades y contradicciones

### 18.1 Fuente única por tipo de información

| Información | Fuente canónica | Dónde solo se enlaza o se verifica coincidencia |
|---|---|---|
| Versión, tags y releases | `CHANGELOG.md`, `VERSION`/manifiesto y tag del proyecto (CORE-08, L2-05) | README/docs que citen la versión. |
| Nivel, estado, pendientes y exenciones | Sección «Nivel y estado» del README en L1; `docs/state.md` o registro equivalente único y localizable en L2/L3 (C-5/DR-05) | README en L2/L3 y demás documentos. |
| Comandos de arranque, test y lint | README (CORE-02) | `AGENTS.md` puede repetir los esenciales y deben coincidir; docs enlazan. |
| Arquitectura | `docs/architecture.md` o equivalente (L2-03, L3-01) | README, `AGENTS.md`, ADR (este registra decisiones, no el diagrama completo). |
| Decisiones | ADR/MADR | Estado (pendientes) y otros docs que enlacen la decisión. |
| Contrato de API | `docs/api/` o contrato de la API | README y guías de uso. |
| Variables de configuración | `.env.example` o equivalente sin valores reales (CORE-03) | README/guía de configuración que enlazan. |
| Estrategia de pruebas | README/docs de testing | Otros documentos que enlazan al comando o estrategia. |
| Licencia/decisión legal | `LICENSE` o sección del README (CORE-08), sin duplicar | Resto de documentos. |
| Operación y runbooks | `docs/operations.md`, `docs/runbooks/` | README, `AGENTS.md` y guías de uso. |

### 18.2 Criterios de deduplicación y resolución

1. **Antes de crear un documento:** comprobar si la información ya existe y si alguien la va a usar; si existe, enlazar en lugar de copiar.
2. **Un dato, un lugar:** si dos documentos necesitan el mismo dato, declarar uno como canónico y hacer que el otro lo referencie o verifique su coincidencia.
3. **Contradicciones normativas:** aplicar la precedencia de [core/README.md](README.md) §3.2: se cumple la regla más exigente; solo las capas normativas crean obligaciones; una exención solo aplica a una regla concreta y registrada; ningún documento secundario crea, modifica o relaja obligaciones.
4. **Contradicciones de datos:** prevalece la fuente canónica de §18.1; el documento obsoleto se corrige o se retira. No se mantienen dos versiones contradictorias del mismo dato.
5. **Duplicados detectados:** consolidar en la fuente canónica y eliminar o marcar como histórico el duplicado («retirar antes de añadir», §17).
6. **Documento que propone una obligación nueva:** no se convierte en requisito por aparecer en una guía, plantilla o README; debe elevarse al proceso de cambio del estándar (K-1) y existir como regla con ID, validación y exención antes de ser obligatoria ([core/README.md](README.md) §2 y §4).

---

## 19. Antipatrones documentales a evitar

Antipatrones documentales a evitar:

- README que declara prácticas no aplicadas (por ejemplo, linter inexistente o seguridad no cumplida).
- `AGENTS.md` como manual duplicado de 300 líneas que deriva de la configuración real.
- Documentos clave fuera de Git (planes, runbooks, estado sin commitear).
- Estado y pendientes repartidos en cinco documentos solapados.
- Cifras escritas a mano que contradicen al código.
- Documentación con secciones vacías o «licencia» sin decisión.
- Crear carpetas y documentos plantilla vacíos para todo por adelantado.
- Exigir diagramas formales o documentación legal sin que exista el riesgo que los justifica.

---

## 20. Referencias y trazabilidad con las decisiones de diseño

Sin identificadores nuevos: los IDs normativos citados existen en `core/`; los identificadores históricos se explican en [decisions/provenance.md](../decisions/provenance.md) y [decisions/traceability.md](../decisions/traceability.md). Las decisiones pendientes del propietario no se resuelven en este documento.

| Bloque de este documento | CORE / niveles afectados | Decisiones aprobadas | Necesidades |
|---|---|---|---|
| Principios y objetivos (§1) | CORE-02, CORE-08 (veracidad y trazabilidad en Git) | B-5, H-4, D-5 | N-02, N-03, N-23, N-24 |
| Taxonomía y no duplicación (§2, §18) | CORE-02; L2-03, L2-08, L2-09, L3-01 | D-5, H-1, H-2, H-3, C-5/DR-05, I-6 | N-02, N-03, N-08, N-09 |
| Mínimos L1 (§3.1) | CORE-02, CORE-08, CORE-10; L2-07 condicional | D-5, C-3, C-5/DR-05, H-1 | N-02, N-03, N-12 |
| Mínimos L2 (§3.2) | CORE-02, CORE-06, CORE-08, CORE-10; L2-02, L2-03, L2-05, L2-07, L2-08, L2-09 | D-5, H-1, H-2, H-3, H-4, C-3, C-5/DR-05, I-6 | N-02, N-03, N-08, N-09, N-12 |
| Mínimos L3 (§3.3) | CORE-09, CORE-10; L3-01, L3-03, L3-04, L3-05, L3-06, L3-07 | H-2, H-3, K-1, C-3, C-5/DR-05 | N-03, N-09, N-12, N-17 |
| Aplicación práctica (§3.4) | CORE-02; L2-03, L2-09; L3-01 | B-4 | N-03, N-13 |
| README (§4) | CORE-02, CORE-08 | D-5, H-1, H-4 | N-02, N-23 |
| Funcional, técnica y arquitectura (§5–§7) | L2-03, L3-01; H-2 | H-2 | N-03 |
| ADR (§8) | L2-03, L3-01 | K-1 | N-03 |
| CHANGELOG y versiones (§9) | CORE-08; L2-05 | E-3, E-4, H-3, K-1 | N-08 |
| Instalación y configuración (§10) | CORE-02, CORE-03; L2-09 | D-5, G-2 | N-01, N-02 |
| Uso, operación y mantenimiento (§11, §13) | L2-07, L3-04, L3-05 | J-4 | N-12, N-17 |
| Testing y validación (§12) | CORE-02, CORE-06; L2-01, L2-02, L3-03 | D-2, D-3, F-3, F-4, F-5, DR-06 | N-04, N-05, N-18 |
| Documentación de APIs (§14) | L2-09; refuerzo por integraciones | — | N-03 |
| Agentes de IA (§15) | CORE-09, CORE-10; L2-08, L3-07 | D-5, I-1, I-3, I-4, I-6, I-7 | N-09, N-10, N-14 |
| Estado, nivel y exenciones (§16) | CORE-09 (aprobación humana); L2-09, L2-03, L3-01 | C-3, C-5/DR-05 | N-03, N-11 |
| Mantenimiento y frescura (§17) | CORE-02; L2-01, L3-01 | B-4, K-1 | N-03, N-13 |
| Antipatrones (§19) | — (guía) | B-2, D-5 | N-24 |
| Límites y plantillas (§21) | — (apoyo MVP-05) | H-1 | N-03 |

Decisiones aplicadas: D-5, H-1, H-2, H-3, H-4, I-6, C-5 (R-01) y C-3.

---

## 21. Límites de este documento y relación con las plantillas

- Este documento **no crea plantillas**, workflows, validadores, scripts ni automatizaciones. Las cinco plantillas mínimas (README, ADR/MADR, `AGENTS.md`, registro de nivel/estado/exención y Definition of Done ligera) corresponden a MVP-05 y a los componentes del plan según sus dependencias con; su formato exacto se cierra en Fase 2 y se ajusta con los pilotos sin cambiar la ubicación canónica del estado.
- Las plantillas son apoyo: no crean obligaciones nuevas; los mínimos proceden de CORE y de los niveles.
- Este documento no modifica `core/README.md`, `core/core-rules.md` ni `core/maturity-model.md`, y no sustituye sus reglas: en caso de conflicto, prevalece la capa normativa y la regla más exigente conforme a [core/README.md](README.md) §3.2.
- Las decisiones que requieran aprobación del propietario y cualquier contradicción o laguna detectada se registran en el registro de decisiones sin alterar el diseño aprobado.
