# Mapa del taller y esqueleto común de proyecto

**Estado:** guía orientativa vigente desde la 0.2.0. **No crea obligaciones, no modifica reglas ni introduce identificadores nuevos.**
**Alcance:** proyectos personales de cualquier naturaleza y el conjunto del taller que los agrupa.
**Relación:** las responsabilidades esenciales están en [el Núcleo Común](../core/nucleo-comun.md); la taxonomía documental, los mínimos por nivel y las fuentes únicas en [el sistema documental](../core/documentation-system.md); los niveles y disparadores en [el modelo de madurez](../core/maturity-model.md); las reglas vigentes en [CORE](../core/core-rules.md). Esta guía enlaza esos documentos y no los repite.

---

## 1. Dos organizaciones distintas

- **Organización interna:** cómo se ordena cada proyecto según su naturaleza. Es adaptable y no exige nombres ni carpetas universales.
- **Mapa del taller:** clasificación conceptual para localizar proyectos por encima del repositorio o carpeta. No presupone Git, ni una única ubicación física o tecnológica, y **no implica mover, renombrar ni reorganizar nada**.

---

## 2. Lugares posibles dentro de un proyecto

Ningún lugar es una carpeta obligatoria. Cada uno se crea cuando existe contenido real que lo justifica. Los nombres recomendados van en español; `README.md` y `AGENTS.md` son convenciones admitidas. Las rutas existentes en inglés o con `docs/` siguen siendo válidas: no es necesario renombrar proyectos existentes.

| Lugar | Para qué sirve | Cuándo se crea | Cuándo no crear todavía |
|---|---|---|---|
| **Entrada** | Identificar el proyecto, su propósito y dónde está lo real. Convención: `README.md` o equivalente. | Siempre que el proyecto deba ser comprensible y localizable. | No crear una entrada extensa ni secciones vacías; no aplica «no tener entrada». |
| **Instrucciones para agentes** | Contrato breve para agentes: comandos, convenciones, límites y enlaces. Convención: `AGENTS.md`. | Solo si un agente va a intervenir en el proyecto. | Si no se usan agentes o solo se prevé usarlos en el futuro. |
| **Estado actual y siguiente paso** | Saber qué hay, qué está en curso y cuál es el próximo paso. | Cuando aporta para retomar tras pausa, relevo o varios frentes, o cuando lo activa el nivel aplicable. En L1 no es un registro general obligatorio. | Si el proyecto es pequeño y la entrada ya lo explica con claridad; no crear dos registros con datos distintos. |
| **Decisiones** | Conservar por qué se tomó una decisión relevante, alternativas y consecuencias. | Cuando hay decisiones significativas que costaría reconstruir o justificar. | Sin decisiones reales que conservar, o para documentar cada cambio menor. |
| **Procedimientos y recuperación** | Operar, desplegar, revertir, respaldar, recuperar o diagnosticar. | Cuando existe una operación repetida, un riesgo relevante o un procedimiento que otra persona debe poder seguir. | Sin procedimiento real ni operación que lo justifique; no crear runbooks anticipados. |
| **Trabajo vivo** | El contenido real del proyecto en su forma natural (código, cuaderno, documento, esquema, firmware, carpeta de trabajo). | Existe por definición; no requiere un artefacto documental adicional. | No duplicarlo en carpetas «de documentación» ni forzar una forma ajena al trabajo. |
| **Materiales** | Assets, fuentes, datos, piezas, inventario o recursos que se organizan y reutilizan. | Cuando hay materiales reales que necesitan orden o de los que dependen entregables o procedimientos. | Si no hay materiales que organizar o caben sin ruido en el trabajo vivo. |
| **Entregables** | Resultados diferenciados del trabajo interno: versiones, salidas o entregas a terceros. | Cuando hay resultados que se entregan o versionan aparte, o cuando lo exige un tercero. | Si el trabajo no se entrega por separado; no duplicar el trabajo vivo como entregable. |
| **Archivo** | Contenido histórico o retirado que se conserva fuera del flujo activo. | Cuando hay material que debe conservarse y estorba en lo activo; el historial de Git o un registro de cambios pueden bastar. | Al inicio de un proyecto o antes de que exista material retirado; no es una carpeta por defecto. |

Los aspectos documentales de estas piezas (entrada, agentes, estado, decisiones, operación) se rigen por [el sistema documental](../core/documentation-system.md) y las reglas vigentes; las plantillas copiables están en [`templates/`](../templates/README.md). Esta guía no añade requisitos ni nombres obligatorios.

---

## 3. L1: mínimo honesto

Para un proyecto L1 basta con que otra persona o el propio autor pueda:

- **Identificarlo:** nombre y propósito en una o dos frases.
- **Localizar la entrada:** un punto de referencia único que diga qué es y dónde está lo real.
- **Localizar el trabajo vivo:** dónde vive el contenido real.
- **Conocer el estado básico solo cuando aporte:** qué está hecho y cuál es el siguiente paso si hay pausa, relevo o duda. No hay obligación de mantener un registro general de estado en L1.
- **Conocer límites o riesgo relevante solo si existe disparador:** por ejemplo agentes, terceros, datos sensibles o acciones irreversibles.
- **Saber dónde queda el entregable si existe:** una ubicación o enlace suficiente.
- **Ser honesto:** no afirmar documentación, validación o funcionalidad no comprobadas; lo previsto se declara como pendiente.

Este mínimo no relaja las reglas vigentes ni las sustituye; se apoya en ellas.

---

## 4. Qué puede añadirse en L2/L3

No es una lista de carpetas ni un modelo de riesgo nuevo. Cada pieza aparece solo si su disparador concurre y según las reglas de nivel ya existentes:

- **Estado y seguimiento explícitos:** varios frentes, pausas frecuentes, agentes, exenciones o exigencia del nivel. En L2/L3 la fuente canónica de estado es `docs/state.md` o el registro equivalente que indique [el sistema documental](../core/documentation-system.md).
- **Decisiones registradas:** decisiones significativas de arquitectura, datos, seguridad, infraestructura o entrega.
- **Procedimientos y recuperación:** operaciones repetidas, rollback, datos no regenerables, incidentes o servicios operados.
- **Interfaces y dependencias:** API expuesta, integraciones, configuración compleja, dependencias externas o materiales críticos también en proyectos que no son software.
- **Materiales y entregables diferenciados:** terceros, varias versiones o recursos reutilizados.
- **Archivo histórico:** ciclos cerrados, material retirado o documentos sustituidos que estorban en lo activo.
- **Evidencias adicionales:** validación de reglas aplicables, compuertas y exenciones conforme al sistema de validación vigente.

Las obligaciones concretas y sus disparadores están en [CORE](../core/core-rules.md), [el modelo de madurez](../core/maturity-model.md) y los perfiles adoptados cuando correspondan.

---

## 5. Mapa del taller

Propuesta conceptual adaptable, **no taxonomía obligatoria ni validada empíricamente**. Sirve para localizar y clasificar proyectos; no impone su organización interna ni exige cambiar ubicaciones reales.

| Categoría | Para qué sirve | Señal de clasificación |
|---|---|---|
| **Proyectos activos** | Trabajo personal en curso. | Hay actividad o próximo paso vivo. |
| **Clientes o trabajos de terceros** | Proyectos con destinatario o entrega externa. | Hay cliente, contrato o entregable ajeno. |
| **Laboratorio y experimentación** | Pruebas, prototipos y aprendizaje. | Hipótesis o experimento sin compromiso de mantenimiento. |
| **Infraestructura y servicios propios** | Servicios, máquinas, dominios o cuentas propias. | Sostiene otros proyectos o se opera de forma continua. |
| **Archivo de proyectos inactivos o históricos** | Proyectos pausados, cerrados o retirados. | Sin actividad prevista; se conserva para consulta. |

Un proyecto puede cambiar de categoría; la categoría no altera su estructura interna ni crea documentación nueva.

---

## 6. Ejemplos breves

### A. Software

- **Mínimo:** entrada (`README.md` o equivalente), trabajo vivo en su forma natural, `.gitignore` solo si se usa Git, manifiesto solo si hay dependencias; `AGENTS.md` solo si hay agentes; estado en la entrada en L1.
- **Al crecer:** estado explícito, arquitectura y decisiones cuando existan, procedimientos de operación o recuperación, documentación de interfaces o dependencias, evidencias de validación.
- **No crear todavía:** `docs/` vacío, ADR sin decisiones, runbooks sin operación, CI, tests o perfiles como esqueleto universal.

### B. Documentación o curso

- **Trabajo principal:** el documento o curso real en su forma natural, con una entrada (`README.md` o ficha equivalente) que indique propósito y punto de partida.
- **Si hace falta:** materiales o fuentes para originales y recursos, entregables para versiones exportadas; decisiones solo si hay decisiones de contenido que conservar.
- **No crear todavía:** carpetas de módulos vacías, decisiones por cada tema, `docs/` genérico, archivo antes de retirar contenido.

### C. Hardware o Raspberry Pi

- **Trabajo real:** firmware, esquemas, configuración y notas de montaje en su forma natural.
- **Si hace falta:** entrada con qué es y cómo se pone en marcha; procedimientos para flasheo, recuperación y copias; materiales para inventario, fotos o datasheets; configuración aparte solo si hay archivos que mantener.
- **No crear todavía:** procedimientos sin operación real, inventario exhaustivo, carpetas de perfiles o runbooks anticipados.

### D. Web o proyecto para un cliente

- **Trabajo vivo:** carpeta o repositorio real del sitio, en su forma natural.
- **Si hace falta:** entregables o enlace acordado para versiones entregadas, materiales para contenido y assets del cliente, procedimientos para publicación o recuperación si existe entrega recurrente.
- **Si hay materiales sensibles o de terceros:** separarlos solo cuando ese disparador exista y según los acuerdos aplicables; no crear documentación legal ni de marca por defecto.
- **No crear todavía:** carpeta de cliente duplicada, archivo antes de cerrar el encargo, estructura impuesta por el mapa del taller.

---

## 7. Relación y límites

- No sustituye [el Núcleo Común](../core/nucleo-comun.md), [el sistema documental](../core/documentation-system.md), [el modelo de madurez](../core/maturity-model.md), [`templates/`](../templates/README.md) ni [la metodología](methodology.md); los enlaza.
- Los dominios experimentales y la distinción entre dominio, tecnología y contexto están en [dominios/README.md](../dominios/README.md); las tecnologías opt-in siguen en [`profiles/`](../profiles/). Esta guía no absorbe sus fichas ni crea perfiles.
- No crea obligaciones ni identificadores nuevos. Si una práctica debe ser obligatoria, debe existir como regla con ID, disparador y evidencia en la capa normativa.
- No crea dominios, perfiles tecnológicos, Skills, checklist, modelo de riesgo universal, contrato multiagente, adaptadores, automatizaciones ni migraciones físicas.
