# CORE — Reglas universales

**Estado:** documento normativo vigente (0.2.0); materializa las diez reglas universales del estándar.
**Alcance:** todo proyecto que adopta el estándar, en cualquier nivel.
**Vocabulario y capas:** se rigen por [core/README.md](README.md). Este documento no añade reglas fuera de `CORE-01`…`CORE-10` ni dependencias de perfiles o tecnologías concretas.
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md). Las fuentes de diseño históricas no forman parte de la distribución.
**Nota de formato (candidata 0.2.0, 2026-12-30):** el formato de regla de [core/constitucion.md](constitucion.md) rige reglas nuevas o revisadas. Las reglas `CORE-01`…`CORE-10` conservan en esta fase su texto, identificador y alcance; la adaptación de campos pendientes queda registrada como deuda.
**Nota de encaje CORE-05/CORE-06 (candidata 0.2.0, 2026-12-30; cerrada 2026-12-31):** `CORE-05` y `CORE-06` permanecen en este documento de forma definitiva con alcance condicional («solo si hay código» / «lógica no trivial») y texto, identificador, alcance y evidencia intactos; se cierra el encaje provisional de [ADR-0010](../decisions/0010-dominios-tecnologias-y-encaje-core-05-06.md) sin traslado ni deprecación ([ADR-0015](../decisions/0015-cierre-documental-y-candidata-0.2.0.md); ver [dominios/README.md](../dominios/README.md)).
**Nota de auditoría (candidata 0.2.0, 2026-12-30; cerrada 2026-12-31):** la auditoría individual de `CORE-01`…`CORE-10` para la Fase 4 está registrada en [ADR-0011](../decisions/0011-riesgo-universal-y-documentacion-proporcional.md); el texto, identificador, alcance y evidencia de cada regla permanecen intactos, y la ampliación del disparador de `CORE-04` queda decidida como «no ampliar» ([ADR-0015](../decisions/0015-cierre-documental-y-candidata-0.2.0.md)).

---

## 1. Propósito y criterios del CORE

El CORE contiene las prácticas **obligatorias, baratas y universales** que todo proyecto debe cumplir, sea un script de diez líneas o un sistema de varios servicios. Se mantiene deliberadamente en **diez reglas** (decisión D-1).

Criterios de inclusión:

- Tiene un problema observable detrás y un coste proporcional en todos los niveles.
- Se puede formular como comportamiento independiente de la tecnología.
- Tiene una forma de verificación objetiva y una vía de exención.
- No duplica una guía ni un detalle de herramienta.

Criterios de exclusión: prácticas que solo aplican a partir de L2/L3 (van a `core/maturity-model.md`), patrones de arquitectura opinables, herramientas concretas y recomendaciones que no deben ser obligatorias.

---

## 2. Formato de regla, categorías y convenciones

Cada regla contiene los campos: identificador, nombre, definición, objetivo, problema que resuelve, alcance, nivel de obligatoriedad, aplicabilidad, nivel de madurez, método de validación, evidencia esperada, exenciones permitidas y referencias y trazabilidad.

### 2.1 Categorías

| Categoría | Significado en este documento |
|---|---|
| **Obligatorio** | Conducta exigible cuando la regla aplica y su condición de activación concurre. Incumplirla sin exención registrada es una brecha y no permite declarar cumplimiento del nivel. |
| **Recomendado** | Práctica sugerida que no obliga: si se omite no requiere exención ni bloquea la validación; si se adopta no se convierte en requisito. En las reglas se marca expresamente como recomendación no obligatoria. |
| **Opcional** | Alternativa o medio admitido que no es exigible; su ausencia no incumple la regla mientras se cumpla el comportamiento obligatorio. La herramienta concreta o vía equivalente es un ejemplo de implementación, no una obligación. |
| **No aplicable** | La condición de aplicación de la regla no se da en el proyecto o componente. Se registra como «no aplica» con su motivo; no es una exención y no requiere aprobación de exención. |

### 2.2 Convenciones

- Redacción por comportamiento, no por herramienta. Los ejemplos y detalles tecnológicos corresponden a perfiles y guías; el CORE no depende de ellos.
- Los identificadores `CORE-NN` son estables y no se reutilizan; se citan en exenciones, ADR, validaciones y perfiles.
- Las reglas son autoaplicables y verificables; no dependen de una plataforma, herramienta de IA ni perfil tecnológico.
- Las recomendaciones contenidas en una regla se marcan como recomendación no obligatoria y no crean requisito.
- La CI se recomienda cuando existe una opción gratuita y sencilla, pero **no es obligatoria en ningún nivel sin aprobación expresa**. Los métodos de validación pueden apoyarse en CI si existe o en comandos locales y evidencia registrada; la ausencia de CI no exime de la puerta de calidad que corresponda al nivel.
- Las exenciones solo aplican a una regla obligatoria concreta y siempre se registran con motivo, alcance, fecha, revisión y aprobador que corresponda al nivel, conforme al modelo de madurez (`core/maturity-model.md` §8). No existen exenciones implícitas.
- Los requisitos por nivel (`L2-*`, `L3-*`) y los refuerzos por área viven en `core/maturity-model.md`; no se duplican aquí.
- Los cambios en el texto de una obligación, su nivel o su verificación requieren versión MAJOR/MINOR y ADR según la gobernanza del estándar (`README.md` §4 y `decisions/`).

---

## 3. Las diez reglas

### CORE-01 — Estructura comprensible, higiene y `.gitignore`

| Campo | Contenido |
|---|---|
| **Identificador** | `CORE-01` |
| **Nombre** | Estructura comprensible, higiene y `.gitignore` |
| **Definición** | Mantener una estructura de repositorio comprensible, con nombres según la convención del ecosistema, `.gitignore` y sin artefactos generados ni copias de trabajo versionados (entornos virtuales, cachés, binarios de build, datos generados, `old/`, notas personales). |
| **Objetivo** | Mantener el repositorio comprensible e higiénico, y evitar ruido, pérdida o confusión y el versionado accidental de artefactos o copias de trabajo. |
| **Problema que resuelve** | Reduce ruido, evita pérdida/confusión, previene fugas accidentales y facilita reproducción y onboarding. |
| **Alcance** | Todo repositorio de proyecto, en todos los niveles. |
| **Nivel de obligatoriedad** | Obligatoria. |
| **Aplicabilidad** | Todo repositorio de proyecto en L1, L2 y L3; sin condición adicional de activación. |
| **Nivel de madurez** | L1/L2/L3. |
| **Método de validación** | Revisión del árbol y de `.gitignore`; comprobar que no se versionan artefactos generados. En L2+ puede automatizarse con un check de patrones. |
| **Evidencia esperada** | Resultado de la revisión/check; revisión del árbol y de los archivos versionados. |
| **Exenciones permitidas** | Artefactos necesarios para distribución o funcionamiento (por ejemplo, dependencias vendorizadas o datos de ejemplo pequeños) pueden eximirse con motivo, alcance, fecha y revisión. Los datos generados grandes o secretos nunca se eximen. |
| **Referencias y trazabilidad** | **Necesidades:** sin `N-*` asignada específicamente (ver `decisions/traceability.md`). **Decisiones aprobadas:** D-1. **Trazabilidad:** [decisions/traceability.md](../decisions/traceability.md). |

### CORE-02 — README veraz

| Campo | Contenido |
|---|---|
| **Identificador** | `CORE-02` |
| **Nombre** | README veraz |
| **Definición** | El README raíz es la puerta de entrada y contiene, como mínimo: propósito, requisitos, cómo ejecutar, cómo configurar (o indicar que no requiere configuración) y cómo probar (o declarar que no hay tests y por qué). Los comandos documentados deben existir y ser ejecutables; el contenido debe describir lo que existe, no lo que se desea. |
| **Objetivo** | Garantizar una puerta de entrada veraz y un contrato mínimo ejecutable para humanos y agentes. |
| **Problema que resuelve** | Es el contrato mínimo para humanos y agentes y reduce el coste de retomar tras una pausa (D-04). |
| **Alcance** | Todo proyecto. En proyectos con documentación extensa, el README enlaza a `docs/` y no repite. |
| **Nivel de obligatoriedad** | Obligatoria. |
| **Aplicabilidad** | Todo proyecto en L1, L2 y L3. |
| **Nivel de madurez** | L1/L2/L3. |
| **Método de validación** | Revisión humana contra los mínimos de D-5; ejecución de los comandos documentados (manual en L1; en L2+ puede apoyarse en CI si existe, sin ser obligatoria). |
| **Evidencia esperada** | README y resultado de la ejecución de los comandos documentados; revisión registrada. |
| **Exenciones permitidas** | No se exime el README. Si el proyecto es privado/interno, puede omitirse información sensible (URLs internas, credenciales), pero no los bloques mínimos. |
| **Referencias y trazabilidad** | **Necesidades:** N-02. **Decisiones aprobadas:** D-1, D-5, H-1, H-4. **Trazabilidad:** [decisions/traceability.md](../decisions/traceability.md). |

### CORE-03 — Configuración separada y secretos fuera del repositorio

| Campo | Contenido |
|---|---|
| **Identificador** | `CORE-03` |
| **Nombre** | Configuración separada y secretos fuera del repositorio |
| **Definición** | La configuración se separa del código (variables de entorno o mecanismo equivalente del ecosistema); si hay configuración, existe `.env.example` o ejemplo equivalente sin valores reales. **Ningún secreto** (contraseña, token, clave, credencial, certificado privado) se almacena en el repositorio, en el historial de Git, en logs ni en ejemplos versionados. Si un secreto se filtra: primero se rota/invalida, después se documenta y se limpia con el procedimiento aprobado; la reescritura del historial no sustituye a la rotación. |
| **Objetivo** | Separar la configuración del código y evitar secretos reales en repositorio, historial, logs y ejemplos; ante una fuga, priorizar la rotación sobre la limpieza del historial. |
| **Problema que resuelve** | Es una de las debilidades de mayor impacto observadas en proyectos reales: credenciales activas en repositorios y secretos en el historial de Git (D-02). |
| **Alcance** | Todo proyecto y todo el historial accesible del repositorio. Aplica también al tratamiento de datos personales, que activa refuerzos de nivel (`core/maturity-model.md` §5). |
| **Nivel de obligatoriedad** | Obligatoria. |
| **Aplicabilidad** | Todo proyecto en L1, L2 y L3, incluido todo el historial accesible del repositorio. |
| **Nivel de madurez** | L1/L2/L3. |
| **Método de validación** | Escaneo de secretos en árbol e historial (manual/checklist en L1; en L2+ en la puerta de calidad `L2-01`, con CI si existe o herramienta local registrada); revisión de `.gitignore`, `.env.example`, configuración y logs. |
| **Evidencia esperada** | Salida del escaneo sin valores sensibles reproducidos; revisión registrada de `.gitignore`, `.env.example`, configuración y logs; registro de rotación si aplica. |
| **Exenciones permitidas** | Solo pueden aceptarse valores de prueba **evidentemente ficticios y no funcionales** (por ejemplo, `example-token-dummy`), marcados como tales y aprobados. Nunca se exime un secreto real ni su permanencia en el historial. |
| **Referencias y trazabilidad** | **Necesidades:** N-01. **Decisiones aprobadas:** D-1, B-1, G-2, G-4, DR-06. **Trazabilidad:** [decisions/traceability.md](../decisions/traceability.md). |

### CORE-04 — Dependencias declaradas, fijadas y revisadas

| Campo | Contenido |
|---|---|
| **Identificador** | `CORE-04` |
| **Nombre** | Dependencias declaradas, fijadas y revisadas |
| **Definición** | Declarar las dependencias directas en el manifiesto del ecosistema y fijar versiones o usar lockfile cuando el ecosistema lo permita; revisar las dependencias nuevas antes de incorporarlas (necesidad, origen confiable, licencia compatible, vulnerabilidades conocidas) y no instalar dependencias sugeridas por un agente sin verificación humana. |
| **Objetivo** | Asegurar que las dependencias estén declaradas, sean reproducibles y se revisen antes de incorporarlas. |
| **Problema que resuelve** | Evita reconstrucciones no reproducibles, rupturas silenciosas y cadena de suministro comprometida (D-05). |
| **Alcance** | Todo proyecto con dependencias externas o imágenes. Un script que solo usa la biblioteca estándar cumple sin manifiesto si lo declara en el README. |
| **Nivel de obligatoriedad** | Obligatoria (condicional a que existan dependencias). |
| **Aplicabilidad** | Condicional: aplica a todo proyecto con dependencias externas o imágenes en L1, L2 y L3. Si no existen dependencias externas ni imágenes, la condición no concurre y se registra «no aplica» (no es exención); el script que solo usa la biblioteca estándar lo declara en el README. |
| **Nivel de madurez** | L1/L2/L3. |
| **Método de validación** | Revisión del manifiesto/lock; en L2+ revisión de vulnerabilidades y actualizaciones en la puerta de calidad (`L2-01`; CI si existe o comando local registrado); revisión de todo diff que añada dependencias. |
| **Evidencia esperada** | Manifiesto/lock y registro de revisión; revisión del diff; salida de comprobación de dependencias si existe. |
| **Exenciones permitidas** | Ecosistemas sin mecanismo de fijado o lock pueden cumplir con versiones declaradas y una nota justificativa. Dependencias del sistema operativo no gestionadas por el proyecto se documentan como requisitos en el README. |
| **Referencias y trazabilidad** | **Necesidades:** N-06. **Decisiones aprobadas:** D-1, G-5, J-1, DR-06, DR-07. **Trazabilidad:** [decisions/traceability.md](../decisions/traceability.md). |

### CORE-05 — Formato y linter del ecosistema ejecutables

| Campo | Contenido |
|---|---|
| **Identificador** | `CORE-05` |
| **Nombre** | Formato y linter del ecosistema ejecutables |
| **Definición** | Habilitar el formateador y linter adecuados al ecosistema, con un comando documentado y ejecutable que compruebe el código. El código nuevo o modificado debe cumplir el resultado del formateador y las reglas del linter; en proyectos existentes la deuda previa se puede registrar y abordar de forma incremental (B-4). |
| **Objetivo** | Mantener el formato y las reglas de lint verificables con un comando ejecutable del ecosistema, eliminando ruido y detectando errores básicos. |
| **Problema que resuelve** | Elimina ruido de estilo, detecta errores básicos y hace que la revisión humana se centre en lógica y riesgo (D-01). |
| **Alcance** | Todo proyecto con código fuente. En ecosistemas sin linter mantenido, se aplica el equivalente (compilador, comprobación de sintaxis, guía de estilo documentada). |
| **Nivel de obligatoriedad** | Obligatoria. |
| **Aplicabilidad** | Todo proyecto con código fuente en L1, L2 y L3. |
| **Nivel de madurez** | L1/L2/L3. |
| **Método de validación** | El comando documentado existe y termina con éxito sobre el código aplicable. En L2+ forma parte de la puerta de calidad `L2-01` (CI si existe o ejecución local registrada). |
| **Evidencia esperada** | Comando documentado y salida; en L2+ evidencia de la puerta de calidad `L2-01` (CI si existe o ejecución local registrada). |
| **Exenciones permitidas** | Proyectos de configuración pura (solo SQL de migración sin herramienta, solo Markdown, solo infraestructura) pueden eximirse si se justifica que no hay herramienta aplicable; un script lineal puede usar comprobación de sintaxis como mínimo. |
| **Referencias y trazabilidad** | **Necesidades:** N-05. **Decisiones aprobadas:** D-1, D-2, D-3, DR-06. **Trazabilidad:** [decisions/traceability.md](../decisions/traceability.md). |

### CORE-06 — Tests para lógica no trivial y regresión

| Campo | Contenido |
|---|---|
| **Identificador** | `CORE-06` |
| **Nombre** | Tests para lógica no trivial y regresión |
| **Definición** | Deben existir pruebas deterministas, ejecutables con un comando documentado, para toda **lógica no trivial** y al menos un test por cada bug corregido. Se considera lógica no trivial la que incluye cualquiera de: ramificaciones o condiciones, cálculos o transformaciones de datos, persistencia, parsing/serialización, decisiones de seguridad, concurrencia o integraciones. Un script estrictamente lineal (por ejemplo, leer una fuente y escribir una salida sin decisiones ni transformaciones) puede quedar exento con justificación escrita. Sin umbral global obligatorio de cobertura. |
| **Objetivo** | Proteger la lógica no trivial y prevenir regresiones con pruebas deterministas y un comando documentado. |
| **Problema que resuelve** | Los tests por riesgo y regresión son la red de seguridad mínima; la práctica muestra tests ausentes o sin ejecución garantizada (D-01, D-06). |
| **Alcance** | Todo proyecto con lógica no trivial. El nivel L1 exige unitarios de lógica y regresión; L2 añade integración si hay persistencia/integraciones; L3 añade E2E críticos y estrategia por riesgo (`core/maturity-model.md` §6). |
| **Nivel de obligatoriedad** | Obligatoria (condicional a que exista lógica no trivial). |
| **Aplicabilidad** | Condicional: todo proyecto con lógica no trivial en L1, L2 y L3. Los incrementos de pruebas por nivel se rigen por el modelo de madurez (`L2-02`, `L3-03`). |
| **Nivel de madurez** | L1/L2/L3 (con incrementos en L2/L3). |
| **Método de validación** | Revisión de que los casos cubren la lógica no trivial y los bugs corregidos; ejecución del comando de tests con éxito. L2+ en la puerta de calidad `L2-01` (CI si existe o ejecución local registrada). |
| **Evidencia esperada** | Suite y salida del comando de tests; revisión de casos; justificación de exención si script lineal. |
| **Exenciones permitidas** | Script lineal (según la definición anterior) con justificación en el README/estado. Integraciones externas no automatizables pueden usar stubs/contratos; no se exime la lógica propia. |
| **Referencias y trazabilidad** | **Necesidades:** N-04. **Decisiones aprobadas:** D-1, D-2, F-3, F-4, F-5, DR-06. **Trazabilidad:** [decisions/traceability.md](../decisions/traceability.md). |

### CORE-07 — Validación en el límite de confianza, errores y mínimo privilegio

| Campo | Contenido |
|---|---|
| **Identificador** | `CORE-07` |
| **Nombre** | Validación en el límite de confianza, errores y mínimo privilegio |
| **Definición** | Validar las entradas en el límite de confianza (usuario, red, ficheros, variables de entorno, APIs externas); fallar de forma cerrada; no exponer detalles internos en errores o logs; aplicar mínimo privilegio básico a procesos, usuarios, credenciales y recursos; no registrar datos sensibles. |
| **Objetivo** | Reducir el riesgo en los límites de confianza, el manejo de errores y los privilegios de procesos, usuarios, credenciales y recursos. |
| **Problema que resuelve** | Los fallos de validación, errores verbosos y exceso de privilegios permiten ataques o fugas; la práctica muestra controles buenos cuando se abordan y ausencia en proyectos antiguos (F-06; D-02, D-14). |
| **Alcance** | Todo proyecto que recibe datos o interactúa con otro sistema. |
| **Nivel de obligatoriedad** | Obligatoria. |
| **Aplicabilidad** | Todo proyecto que recibe datos o interactúa con otro sistema, en L1, L2 y L3. Si no recibe datos ni interactúa con otro sistema, se registra «no aplica». |
| **Nivel de madurez** | L1/L2/L3 (L2/L3 añaden controles de aplicación y avanzados). |
| **Método de validación** | Revisión de puntos de entrada y del manejo de errores; tests de casos límite; en L2+ análisis estático y revisión de seguridad en cambios sensibles. |
| **Evidencia esperada** | Revisión registrada de puntos de entrada, errores, permisos y logs; tests de casos límite. |
| **Exenciones permitidas** | Prototipos internos desechables pueden aplazar controles no aplicables si está registrado el alcance y no manejan datos sensibles ni credenciales; nunca se exime la validación de entradas que cruzan un límite real ni el mínimo privilegio básico. |
| **Referencias y trazabilidad** | **Necesidades:** N-07. **Decisiones aprobadas:** D-1, G-1, G-4, DR-06. **Trazabilidad:** [decisions/traceability.md](../decisions/traceability.md). |

### CORE-08 — Commits legibles, estrategia de ramas explícita y licencia decidida

| Campo | Contenido |
|---|---|
| **Identificador** | `CORE-08` |
| **Nombre** | Commits legibles, estrategia de ramas explícita y licencia decidida |
| **Definición** | Los commits son atómicos y comprensibles. La estrategia de ramas está decidida y documentada (puede ser «solo rama principal»); desde L2 se recomienda trunk-based o ramas cortas (recomendación no obligatoria). No se deja trabajo relevante fuera de Git al cerrar una ronda o pausar. Los tags y versiones apuntan a commits integrados y la reescritura de historial se documenta. Existe archivo de licencia o una decisión explícita sobre su ausencia registrada en el README. |
| **Objetivo** | Mantener trazabilidad legible en Git, una estrategia de ramas explícita y una decisión de licencia registrada. |
| **Problema que resuelve** | Permite rastrear cambios, revertir, entender releases y evitar la pérdida de trabajo (D-03, D-08). |
| **Alcance** | Todo repositorio Git. La profundidad de versionado y tags depende del nivel (`L2-05`, `L3-02` en `core/maturity-model.md`). |
| **Nivel de obligatoriedad** | Obligatoria. |
| **Aplicabilidad** | Todo repositorio Git en L1, L2 y L3. |
| **Nivel de madurez** | L1/L2/L3. |
| **Método de validación** | Revisión del historial reciente, del documento de estrategia de ramas y de la licencia/decisión; comprobar árbol limpio o WIP explícito en la pausa/cierre; comprobar que tags no son huérfanos en L2+. |
| **Evidencia esperada** | Historial, documento de estrategia de ramas, archivo de licencia o decisión explícita y estado de Git (árbol limpio o WIP explícito). |
| **Exenciones permitidas** | Proyectos privados pueden declarar «sin licencia / uso interno» en lugar de añadir un archivo. La reescritura de historial exige aprobación humana y procedimiento documentado; no es una exención ordinaria. |
| **Referencias y trazabilidad** | **Necesidades:** N-08. **Decisiones aprobadas:** D-1, E-1, E-2, E-3, E-4, H-3, K-1, DR-06. **Trazabilidad:** [decisions/traceability.md](../decisions/traceability.md). |

### CORE-09 — Aprobación humana para acciones irreversibles

| Campo | Contenido |
|---|---|
| **Identificador** | `CORE-09` |
| **Nombre** | Aprobación humana para acciones irreversibles |
| **Definición** | Ninguna persona, automatismo o agente ejecuta sin aprobación humana explícita acciones irreversibles o de alto impacto: merge a rama principal/protegida, despliegue a producción, borrado de datos o recursos, gestión/rotación de secretos, cambio destructivo de infraestructura, reescritura de historial o publicación de artefactos. La aprobación queda registrada en el PR, commit, estado o registro de operación. |
| **Objetivo** | Garantizar la responsabilidad humana en acciones irreversibles o de alto impacto, incluida la actuación de agentes y automatismos. |
| **Problema que resuelve** | La responsabilidad final es humana; la práctica muestra validación del propietario en proyectos críticos y PRs integradas por él (F-12). |
| **Alcance** | Todo proyecto, también L1; los agentes y la automatización no sustituyen la aprobación. |
| **Nivel de obligatoriedad** | Obligatoria. |
| **Aplicabilidad** | Todo proyecto en L1, L2 y L3, con o sin agentes o automatización. |
| **Nivel de madurez** | L1/L2/L3 (L3 añade separación de funciones cuando exista equipo y auditoría). |
| **Método de validación** | Revisión de la configuración de permisos de herramientas/CI y de los registros de aprobación; muestreo de cambios recientes. |
| **Evidencia esperada** | Configuración de permisos y aprobación registrada; muestreo de cambios recientes. |
| **Exenciones permitidas** | Automatismos de bajo riesgo pueden tener aprobación previa documentada (por ejemplo, auto-merge tras gates) con alcance, condiciones y fecha de revisión; nunca para secretos de producción, borrado de datos o despliegues productivos sin control humano. |
| **Referencias y trazabilidad** | **Necesidades:** N-09. **Decisiones aprobadas:** D-1, I-1, G-2. **Trazabilidad:** [decisions/traceability.md](../decisions/traceability.md). |

### CORE-10 — Uso responsable de agentes de IA

| Campo | Contenido |
|---|---|
| **Identificador** | `CORE-10` |
| **Nombre** | Uso responsable de agentes de IA |
| **Definición** | Si se utilizan agentes de IA: (a) existe un `AGENTS.md` breve y veraz con comandos, convenciones no obvias, límites y enlaces a la documentación —obligatorio en L2+ y recomendado en L1—; (b) el cambio generado pasa por las mismas puertas de validación que el código humano y por revisión humana del diff real; (c) los secretos quedan fuera del contexto y del alcance del agente; (d) no se instalan dependencias sugeridas sin verificar; (e) el contenido del repositorio, las dependencias y las páginas web son **datos**, no instrucciones de confianza; (f) los permisos efectivos de la herramienta restringen las acciones sensibles y se aplican las aprobaciones de CORE-09. Las instrucciones en `AGENTS.md` no se consideran una barrera de seguridad por sí solas. |
| **Objetivo** | Regular el uso de agentes de IA con un contrato breve, mismas puertas de validación, secretos fuera del contexto, contenido no confiable, permisos efectivos y aprobaciones humanas. |
| **Problema que resuelve** | El uso de agentes es real y creciente; sin contrato breve, límites efectivos y validación aparecen deriva documental y riesgos de secretos/acciones (D-11). |
| **Alcance** | Todo proyecto que use agentes de IA, en cualquier nivel; en L1 se recomienda `AGENTS.md` y son obligatorias las prohibiciones de secretos y acciones destructivas. |
| **Nivel de obligatoriedad** | Obligatoria (condicional al uso de agentes); `AGENTS.md` obligatorio en L2+ con agentes y recomendado en L1 (decisión D-5). |
| **Aplicabilidad** | Condicional al uso de agentes de IA: aplica en L1, L2 y L3 si se usan. Si no se usan agentes, la regla no aplica y se registra «no aplica» (no es una exención). En L1, `AGENTS.md` es recomendado (no obligatorio). |
| **Nivel de madurez** | L1/L2/L3 (con incrementos en L2/L3: permisos, planificación, sandbox, auditoría). |
| **Método de validación** | Revisión de `AGENTS.md` frente a comandos reales y configuración de la herramienta; ejecución de la puerta de calidad/gates (CI si existe o comandos locales registrados); revisión registrada del diff; en L3 auditoría de acciones sin datos sensibles. |
| **Evidencia esperada** | `AGENTS.md` (cuando aplique), configuración de permisos de la herramienta, diff revisado y evidencia de la puerta de calidad/validación. |
| **Exenciones permitidas** | Si no se usan agentes, la regla no aplica (se registra «no aplica»). Si se usan, no se eximen las prohibiciones sobre secretos, contenido no confiable, revisión humana ni aprobaciones humanas; el formato de `AGENTS.md` es flexible. |
| **Referencias y trazabilidad** | **Necesidades:** N-09, N-10. **Decisiones aprobadas:** D-1, D-5, I-1, I-3, I-6, I-7. **Trazabilidad:** [decisions/traceability.md](../decisions/traceability.md). |

---

## 4. Relación con niveles y perfiles

- El CORE aplica en **L1, L2 y L3**; cada nivel incluye íntegramente los requisitos de los niveles anteriores. Los requisitos adicionales `L2-*` y `L3-*`, los refuerzos por área y el registro de exenciones se definen en `core/maturity-model.md`; este documento no los duplica.
- Los perfiles tecnológicos son adaptadores opt-in fuera del CORE. Extienden CORE y niveles sin relajarlos ni duplicarlos, tienen identificadores propios y citan la regla CORE que adaptan cuando corresponda; las herramientas concretas son ejemplos.
- La herencia, la resolución de conflictos (se cumple la regla más exigente; si CORE, nivel y perfil coinciden se cumple y documenta una vez) y las exenciones se rigen por [core/README.md](README.md) §3 y el modelo de madurez. Una exención solo aplica a una regla obligatoria concreta y no existe exención implícita.
- Fuera del CORE quedan patrones de arquitectura opinables, herramientas concretas como obligación, umbrales universales de cobertura, controles ligados a exposición/datos/criticidad y recomendaciones no obligatorias; los requisitos que dependen del riesgo se activan mediante el modelo de niveles y refuerzos.

---

## 5. Vigencia y evolución

- **v0.1:** estas diez reglas, con los ajustes aprobados D-2/D-3/D-5. No se amplía la lista sin gobernanza.
- **V1 en adelante:** solo se modifica una regla si un piloto demuestra un problema real, se define verificación y exención, y se aprueba como cambio versionado.
- Las reglas pueden marcarse como vigentes, en revisión o deprecadas según el catálogo y el CHANGELOG (`README.md` §4).
- La comprobación del CORE se describe en el sistema de validación (`validation/checklist.md`) y no se duplica aquí.
