# Modelo de madurez L1/L2/L3

**Estado:** documento normativo vigente (0.2.0); materializa el modelo de madurez por riesgo.
**Alcance:** todo proyecto que adopta el estándar; el nivel se asigna por componente desplegable, con refuerzos por área.
**Relación:** el vocabulario, las capas y la precedencia se rigen por [core/README.md](README.md); las obligaciones universales están en [core/core-rules.md](core-rules.md). Este documento define la clasificación, los requisitos adicionales por nivel y las exenciones; no duplica el CORE ni define reglas propias de perfiles tecnológicos.
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md). Las fuentes de diseño históricas no forman parte de la distribución.

---

## 1. Propósito, alcance y principios

El modelo permite clasificar el riesgo de un proyecto o componente y saber qué requisitos adicionales exige cada nivel. El nivel **no depende del tamaño ni de las líneas de código**: depende del riesgo real (criticidad, datos, exposición, integraciones, impacto de seguridad, operación, mantenimiento y superficie de IA). Un script de 100 líneas que mueve credenciales SSH puede necesitar nivel base L3; una utilidad personal de 2.000 líneas sin datos ni exposición puede ser L1.

Principios:

- **Proporcionalidad por riesgo:** el nivel se decide por las ocho dimensiones y los refuerzos por área, no por el tamaño.
- **Núcleo mínimo:** el CORE (`CORE-01`…`CORE-10`) aplica siempre en todos los niveles; los niveles añaden garantías, no sustituyen ni relajan el CORE.
- **Incrementalidad:** en proyectos existentes, los cambios nuevos siguen el estándar y la deuda anterior se registra sin normalización retroactiva masiva (decisión B-4; ver §10).
- **Decisiones y exenciones explícitas:** toda desviación se registra con motivo, alcance, fecha, revisión y aprobador; no existen exenciones implícitas.
- **Evidencia y verificabilidad:** cada requisito tiene forma de comprobación y evidencia esperada; sin evidencia no se declara cumplimiento.
- **Tecnológicamente agnóstico:** este modelo no impone tecnologías, herramientas ni patrones de arquitectura; los perfiles tecnológicos son opt-in y se rigen por sus propias reglas.
- **Fuente única:** el nivel, las exenciones, los perfiles adoptados y el estado se registran en un solo lugar canónico (ver §9).

---

## 2. Definición de los niveles L1, L2 y L3

| Nivel | Nombre | Requisitos aplicables |
|---|---|---|
| **L1** | **Básico** | `CORE-01`…`CORE-10` |
| **L2** | **Estándar** | CORE + `L2-01`…`L2-09` |
| **L3** | **Avanzado** | CORE + `L2-01`…`L2-09` + `L3-01`…`L3-07` |

- **L1 — Básico:** mínimo universal para cualquier proyecto; solo exige el CORE y los refuerzos que le correspondan.
- **L2 — Estándar:** añade garantías de puerta de calidad reproducible, pruebas de integración, documentación técnica, flujo de cambios, versionado, seguridad de aplicación, operación, agentes y continuidad documental. L2 aplica a aplicaciones, APIs, bots y servicios con persistencia, integraciones o uso habitual.
- **L3 — Avanzado:** añade arquitectura y decisiones reforzadas, flujo de cambios y revisión reforzados, testing por riesgo, seguridad avanzada, operación e infraestructura, privacidad y gobernanza de agentes. L3 aplica a sistemas complejos, datos sensibles, producción crítica, infraestructura propia o múltiples componentes.

**Herencia:** cada nivel incluye íntegramente los requisitos de los niveles anteriores. Un proyecto L3 no puede «elegir» no cumplir un requisito L2 salvo exención registrada; un L2 no puede saltarse el CORE. Los refuerzos pueden hacer aplicables requisitos L2/L3 a áreas concretas de un componente cuyo nivel base sea L1/L2; cuando cualquier dimensión es alta, el nivel base del componente es L3 y la herencia L3 se aplica a todo el componente con independencia de las áreas.

---

## 3. Las ocho dimensiones de evaluación

Cada dimensión se puntúa **bajo / medio / alto** para cada componente desplegable, con independencia del dominio. Los ejemplos son orientativos y no constituyen listas de comprobación obligatorias; las necesidades propias de cada dominio viven en sus fichas y no se copian aquí. La última columna indica el área a la que afectan los refuerzos si esa dimensión sale alta.

| # | Dimensión | Bajo | Medio | Alto | Área de refuerzo |
|---|---|---|---|---|---|
| 1 | **Criticidad / impacto del fallo** | Fallo molesto o recuperable sin impacto relevante | Afecta a destinatarios o al autor de forma no trivial | Afecta a dinero, salud, seguridad física, obligaciones con terceros cuyo incumplimiento cause daño real o trabajo ajeno irrecuperable | Toda la ingeniería (base L3) |
| 2 | **Datos y persistencia** | Todo reponible sin coste relevante | Información o materiales difíciles de reponer o sensibles | Irremplazable, sensible a escala o de terceros sin copia | Datos y operación (+ seguridad si son personales/sensibles) |
| 3 | **Exposición** | Solo el autor o círculo de confianza | Acceso restringido con autenticación o red privada, publicación unidireccional a terceros sin interacción ni datos de terceros, o formulario básico de contacto sin cuentas, pagos, datos sensibles ni contenido de usuarios | Público con interacción o aporte de datos personales que aumente materialmente la exposición (datos sensibles, cuentas de usuario, pagos, contenido aportado por usuarios, tratamiento a escala) o perjuicio real | Seguridad, pruebas, operación |
| 4 | **Integraciones** | Sin integraciones o una no crítica | Varias integraciones o servicios | Múltiples integraciones críticas con contratos | Pruebas, operación, documentación de API |
| 5 | **Impacto si se compromete la seguridad** | Acceso limitado o sin información relevante | Acceso limitado a información interna | Credenciales o capacidad de actuar por otros, datos personales o confidenciales, acceso a propiedad de terceros o daño físico | Seguridad |
| 6 | **Requisitos operativos** | Uso puntual sin fechas comprometidas | Uso habitual, operación propia o fechas comprometidas con terceros sin penalización grave | Operación continua 24/7, SLA u obligaciones con terceros cuyo incumplimiento cause daño real | Operación y documentación |
| 7 | **Mantenimiento previsto** | Desechable o corto plazo | Meses o años, 1–2 personas | Años, varios equipos o colaboradores | Documentación, ADR, gobernanza |
| 8 | **Superficie de IA** | Sin agentes | Agentes con escritura en el trabajo | Agentes con acciones externas, infraestructura, datos sensibles o materiales de terceros | IA y seguridad |

Notas de las dimensiones:

- **D2 (Datos y persistencia):** cubre información y materiales del trabajo, no solo persistencia de software: datos, documentos, originales, piezas, fotos y materiales de terceros.
- **D1 (Criticidad / impacto del fallo):** la mera existencia de una obligación con terceros no eleva a alto; el umbral alto exige que su incumplimiento cause daño real. Cambio de semántica de clasificación aprobado en [ADR-0015](../decisions/0015-cierre-documental-y-candidata-0.2.0.md), pendiente de validación empírica (O-08).
- **D3 (Exposición):** la publicación unidireccional (web estática, curso publicado, vídeo) sin interacción ni datos de terceros es como máximo nivel medio, no alto (ADR-0011). Un formulario básico de contacto sin cuentas, pagos, datos sensibles ni contenido de usuarios es D3 **medio**; alto exige que la interacción o el aporte de datos personales aumente materialmente la exposición (datos sensibles, cuentas, pagos, contenido de usuarios, tratamiento a escala) o perjuicio real. G-4 fija el suelo de al menos L2 para cualquier dato personal. Cambio de semántica de clasificación de [ADR-0015](../decisions/0015-cierre-documental-y-candidata-0.2.0.md), pendiente de validación empírica (O-08).
- **D4 (Integraciones):** incluye dependencias externas e integraciones: todo lo que el proyecto no controla y de lo que depende (servicios, plataformas, proveedores, piezas, librerías).
- **D6 (Requisitos operativos):** la mera existencia de un acuerdo escrito no eleva a alto; el umbral alto exige operación continua, SLA u obligación cuyo incumplimiento cause daño real. Este umbral es un cambio de semántica de clasificación aprobado en [ADR-0011](../decisions/0011-riesgo-universal-y-documentacion-proporcional.md), pendiente de validación en pilotos (O-08).
- Las etiquetas de las dimensiones se mantienen con estas definiciones neutrales; su reconsideración queda cerrada sin renombrado ([ADR-0011](../decisions/0011-riesgo-universal-y-documentacion-proporcional.md), [ADR-0015](../decisions/0015-cierre-documental-y-candidata-0.2.0.md)).

Reglas adicionales aprobadas:

- **G-4 (datos personales):** cualquier tratamiento de datos personales implica **al menos L2** en los controles de seguridad y datos; se eleva a **L3** si existen datos sensibles, exposición pública o tratamiento a escala. Esta clasificación es interna y **no sustituye una evaluación jurídica de cumplimiento normativo**.
- **Datos no regenerables:** si un componente guarda datos no regenerables, la dimensión 2 es al menos media → L2 (y L3 si son sensibles/irremplazables según impacto), lo que activa backups y recuperación probada (`L2-07`). Esto cubre la necesidad de protección de datos no regenerables sin ampliar el CORE.
- **Secretos/credenciales de alto impacto:** aunque el componente sea pequeño, la dimensión 5 o 1 será alta → nivel base L3 del componente completo, con especial atención en seguridad y operación.

### 3.1 Contexto Cliente

Cliente es un contexto transversal, no un dominio ni una dimensión nueva ([ADR-0010](../decisions/0010-dominios-tecnologias-y-encaje-core-05-06.md)). No añade dimensiones: **modula las existentes**, especialmente D1 (terceros afectados por el error), D2 (materiales y datos de propiedad ajena), D3 (entrega a terceros) y D6 (fechas y aceptación). El riesgo inherente, el de tecnología y el de cliente se distinguen en el razonamiento de clasificación: una misma web puede tener riesgo inherente (contenido), de tecnología (CMS/hosting) y de cliente (materiales, plazos, confidencialidad), y cada fuente alimenta dimensiones distintas. Ejemplos orientativos: un formulario que recoge datos de clientes eleva D3 (y D2 si son sensibles); un encargo con fecha comprometida sin penalización grave es D6 medio; una nota que publica material embargado de un cliente afecta D2 y D3.

---

## 4. Determinación del nivel base y tratamiento del riesgo

Regla de decisión aprobada (C-1):

1. **Cualquier dimensión en nivel alto → L3 global del componente.** L3 hereda íntegramente todos los requisitos L2 y añade los requisitos L3.
2. **Sin dimensiones altas y al menos dos dimensiones en nivel medio, o datos/exposición en nivel medio → L2.**
3. **Resto → L1.**
4. **En caso de duda, se sube de nivel.** Bajar de nivel requiere justificación registrada.
5. El nivel se asigna **por componente desplegable**; se permiten **refuerzos de nivel por área** (C-2).

| Riesgo evaluado | Efecto en el nivel base |
|---|---|
| **Alto** en cualquier dimensión | L3 |
| **Medio** sin dimensiones altas: al menos dos dimensiones medias, o datos/exposición en nivel medio | L2 |
| **Medio** aislado sin cumplir la condición anterior, o **bajo** | Resto → L1 (salvo refuerzos o reglas adicionales aplicables) |

**Lectura de C-1:** L1 es el estado por defecto; no hay que «merecerlo», y el tamaño, la estética o el número de piezas no son disparadores. Los disparadores de subida son observables: material o información difícil de reponer o sensible (D2), entrega o publicación a terceros sin interacción (D3 media), varias dependencias externas o una crítica (D4), uso habitual, operación propia o fechas comprometidas (D6), horizonte de meses con 1–2 personas (D7) y agentes con escritura en el trabajo (D8) llevan a L2; daño a dinero, salud, seguridad física, obligaciones con terceros cuyo incumplimiento cause daño real o trabajo ajeno irrecuperable (D1), irremplazable o sensible a escala o de terceros sin copia (D2), público con interacción o datos de terceros que aumente materialmente la exposición (datos sensibles, cuentas, pagos, contenido de usuarios, escala) o perjuicio real (D3), dependencias críticas múltiples sin alternativa (D4), credenciales o capacidad de actuar por otros, confidencialidad o daño físico (D5), operación continua o compromiso cuyo incumplimiento daña de verdad (D6), años y varias personas o equipos (D7) y agentes con acciones externas, infraestructura o datos sensibles (D8) llevan a L3. **C-1.4 (en caso de duda):** la duda relevante es sobre si concurre un disparador observable que no se ha podido verificar; entonces la clasificación queda «Pendiente de evidencia» y, si hay que actuar antes de verificar, se aplica el nivel conservador. La duda sin disparador observable (complejidad aparente, tamaño, «por si acaso») no eleva el nivel.

- El nivel base se calcula para el componente desplegable con sus ocho dimensiones; no se confunde con el tamaño del repositorio.
- Cualquier dimensión alta fija el nivel base L3 del componente completo; no se limita a un área. Un componente L3 no puede mantener áreas con obligaciones L1 o L2 por el hecho de que la dimensión alta no afecte directamente a esas áreas.
- En cada dimensión **media o alta** se anota una frase breve de justificación (el «por qué») en el registro de clasificación.
- Los riesgos específicos de datos personales (G-4), datos no regenerables y secretos/credenciales de alto impacto se aplican además de la regla general, sin reducirla.
- La subida y bajada de nivel se rigen por §7.

---

## 5. Nivel efectivo, componente desplegable y refuerzos

### 5.1 Componente desplegable

- **Componente desplegable:** unidad que se despliega, entrega, opera o mantiene por separado (servicio, sitio, curso, dispositivo, automatización, script). El término se conserva ([ADR-0011](../decisions/0011-riesgo-universal-y-documentacion-proporcional.md), confirmado en [ADR-0015](../decisions/0015-cierre-documental-y-candidata-0.2.0.md)); la definición no presupone software. En un monolito puede ser un único componente; en un sistema con bot, API, base de datos, proxy e infraestructura, cada uno que se despliega u opera por separado puede clasificarse aparte.
- Si no se puede separar razonablemente, **se clasifica el conjunto**.
- El nivel se asigna por componente desplegable; los refuerzos se aplican por área o regla dentro del componente.

### 5.2 Nivel efectivo

El nivel efectivo de una regla o área es el **máximo** entre:

- el nivel base del componente, y
- los refuerzos que cubran el área de esa regla.

`nivel efectivo = max(nivel base del componente, refuerzos aplicables al área)`

Los refuerzos **nunca reducen** el nivel base ni relajan una regla aplicable; si dos reglas aplicables difieren, se cumple la más exigente conforme a [core/README.md](README.md) §3.2. Ninguna área puede tener un nivel efectivo inferior al nivel base del componente: si el nivel base es L3, todas las áreas tienen nivel efectivo L3. Los refuerzos únicamente pueden añadir controles o atención a un área; no sustituyen, reducen ni limitan las obligaciones derivadas del nivel base.

### 5.3 Refuerzos por área

Los refuerzos por área permiten identificar dónde deben aplicarse controles adicionales o prestar especial atención dentro del componente. **No limitan, reducen ni sustituyen las obligaciones derivadas del nivel base.** Si el nivel base es L3 por cualquier dimensión alta, todo el componente mantiene L3 y ninguna área puede quedar bajo obligaciones L1/L2 por el hecho de no estar directamente afectada por esa dimensión. La siguiente tabla es la referencia orientativa de mínimos que activa una dimensión alta:

| Dimensión alta | Refuerzos mínimos que activa |
|---|---|
| Criticidad / impacto | L3 completo en el componente (nivel base L3; atención en toda la ingeniería). |
| Datos y persistencia | `L2-07` / `L3-05` (backups, restauración, operación) y, si son personales/sensibles, `L2-06` / `L3-04` / `L3-06` en seguridad y datos. |
| Exposición | `L2-06` / `L3-04` (seguridad), `L2-02` / `L3-03` (pruebas), `L2-07` / `L3-05` (operación). |
| Integraciones | `L2-02` / `L3-03` (pruebas de integración/contrato), `L3-05` (operación), documentación de API/contratos. |
| Impacto de seguridad | `L2-06` / `L3-04` y `L3-05` (secretos, mínimo privilegio, auditoría). |
| Requisitos operativos | `L2-07` / `L3-05` (observabilidad, runbooks, SLO/alertas, maintenance). |
| Mantenimiento previsto | `L2-03` / `L3-01` (documentación, ADR, índice, deprecación). |
| Superficie de IA | `L2-08` / `L3-07` (sandbox, sin producción, auditoría, aprobaciones). |

Un refuerzo no rebaja el nivel efectivo ni exime de los requisitos del nivel base. Cuando el nivel base es L3, el componente cumple todos los requisitos L2 y L3 del nivel efectivo en todas sus áreas; si un requisito concreto resulta desproporcionado para un componente pequeño, debe usarse el mecanismo formal de exención registrada conforme a §8 (por ejemplo, la exención típica de `L3-01`, que no es automática).

---

## 6. Requisitos por nivel

Los requisitos `L2-*` y `L3-*` son obligatorios en el nivel efectivo correspondiente. Cada uno tiene validación y una vía típica de exención; la exención debe registrarse conforme a §8 y **no es automática**.

### 6.1 L1 — Básico

Aplica `CORE-01`…`CORE-10`. No añade requisitos propios fuera del CORE y de los refuerzos por área que correspondan.

### 6.2 Añadidos de L2 — Estándar

L2 aplica a aplicaciones, APIs, bots y servicios con persistencia, integraciones o uso habitual.

| ID | Requisito | Validación | Exención típica |
|---|---|---|---|
| **L2-01** | **Puerta de calidad reproducible:** antes de integrar en la rama principal, ejecutar y registrar el resultado de formato/lint, tests, escaneo de secretos y revisión de dependencias. CI recomendada cuando exista una opción gratuita y sencilla (no obligatoria). Si hay CI, no se integra con CI roja; si no, se guarda evidencia local de la misma puerta (comando, fecha y resultado). Si hay equipo, protección de rama. | Revisión de comandos/configuración y de la evidencia de las últimas integraciones (CI si existe o registro local); muestra de un cambio que pasó por la puerta de calidad. | Plataforma sin CI gratuita/viable: no exime de la puerta de calidad; se cumple con comandos locales y evidencia registrada. Proyecto sin código (solo configuración) puede adaptar los checks a su naturaleza. |
| **L2-02** | **Pruebas de integración** (amplía `CORE-06`) cuando hay persistencia o integraciones; pruebas deterministas con servicios desechables o stubs contractuales; estrategia de pruebas por riesgo registrada brevemente. | Revisión de la suite y ejecución; comprobar que los flujos críticos de integración tienen cobertura. | Servicio externo no automatizable: stubs/contratos + prueba manual documentada; no exime la lógica propia. |
| **L2-03** | **Estructura modular y documentación técnica:** separación clara código/config/docs/tests; documentación breve de arquitectura (contexto/contenedores o equivalente) con integraciones y datos relevantes; ADR/MADR para decisiones significativas; deuda técnica registrada. | Revisión de estructura y documentos; ADR con contexto/opciones/decisión/consecuencias; deuda con responsable/próximo paso. | Proyecto pequeño de un solo módulo: el diagrama puede ser un esquema breve en README/docs; no necesita C4 completo. |
| **L2-04** | **Flujo de cambios y revisión** (concreta `CORE-08`): ramas cortas y estrategia documentada; antes de integrar en la principal, PR o auto-revisión guiada del diff registrada (checklist/PR) en proyectos unipersonales; con equipo, PR y revisión por pares. Si hay CI, no se integra con CI roja; sin CI, evidencia de `L2-01`. Sin control de versiones, el disparador es el flujo de cambios existente y la auto-revisión guiada registrada; no se exige Git (parte Git: `No aplica` motivado). | Revisión de PR/checklist, historial de ramas y evidencia de la puerta de calidad (CI si existe); muestreo de cambios recientes. | L2 unipersonal puede usar auto-revisión guiada registrada; no se exige revisor distinto ni se presenta como revisión independiente. |
| **L2-05** | **Versiones y changelog** (concreta `CORE-08`): SemVer para librerías, APIs y artefactos con consumidores; CHANGELOG (formato Keep a Changelog o equivalente) cuando hay releases versionadas o consumidores externos —recomendado en todo L2—; tags trazables que apuntan a commits integrados. Conventional Commits recomendado; obligatorio solo si se automatiza changelog/versionado. | Comprobar versión/tag/CHANGELOG coherentes y que el tag es ancestro de la rama principal. | Servicio desplegado continuamente sin consumidores versionados: mantener changelog y trazabilidad del despliegue cuando corresponda, sin SemVer obligatorio. |
| **L2-06** | **Seguridad de aplicación y cadena de suministro** (concreta `CORE-03`/`CORE-07` y amplía con G-4): controles básicos de secretos, autenticación/autorización si aplica, validación de entradas, manejo de errores y dependencias; SAST y escaneo de dependencias en la puerta de calidad (CI si existe o herramienta local registrada); actualización de dependencias recomendada; rotación documentada de secretos. Si hay datos personales, aplicar controles de seguridad y datos de L2 como mínimo (G-4). | Revisión de evidencia de la puerta de calidad (SAST/dependencias; CI si existe), configuración de auth y manejo de entradas/errores; evidencia de rotación documentada; revisión de datos personales. | Si no hay superficie web/API, adaptar los controles al tipo de entrada real; no se exime la gestión de secretos ni la cadena de suministro. |
| **L2-07** | **Datos, backups y operación:** logs sin datos sensibles; healthchecks si se despliega como servicio; backups automáticos y **restauración comprobada** si hay datos no regenerables; rollback documentado. | Revisión de logs/configuración, prueba o fecha de restauración registrada, documento de rollback. | Datos 100% regenerables: no hay obligación de backup, basta declararlo. |
| **L2-08** | **Uso de agentes** (concreta `CORE-10`): `AGENTS.md` obligatorio si se usan agentes; planificación previa en cambios no triviales; límites de autonomía explícitos y aplicados por la herramienta; defensa básica frente a prompt injection (contenido no confiable); no cargar instrucciones de terceros sin revisión. | Revisión de `AGENTS.md`, permisos de la herramienta y plan/diff de un cambio no trivial. | Si no se usan agentes, no aplica (registrado). |
| **L2-09** | **Documentación mínima y continuidad:** README completo; guía de configuración/API si aplica; registro visible de estado/decisiones pendientes/próximo paso; cuando se usan agentes, `AGENTS.md` conforme a `L2-08` (sin duplicar su obligación, validación ni exención); materiales de operación de `L2-07`. | Revisión contra [core/documentation-system.md](documentation-system.md) §3 y prueba de reentrada según [workflows/MAINTAIN.md](../workflows/MAINTAIN.md). | Proyectos sin interfaz/API no necesitan doc de API. El estado canónico en L2/L3 es `docs/state.md`; el README enlaza y no duplica. |

**Titularidad de `AGENTS.md`:** `L2-08` es la regla titular que establece cuándo debe existir `AGENTS.md` cuando se usan agentes; `L2-09` remite a `L2-08` y no duplica su obligación, validación ni exención.

### 6.3 Añadidos de L3 — Avanzado

L3 aplica a sistemas complejos, datos sensibles, producción crítica, infraestructura propia o múltiples componentes.

| ID | Requisito | Validación | Exención típica |
|---|---|---|---|
| **L3-01** | **Arquitectura y decisiones** (amplía `L2-03`): documentación de arquitectura (contexto/contenedores o equivalente, integraciones, datos, riesgos), ADR obligatorios para decisiones significativas, índice documental con estados y fecha de revisión, política de mantenimiento/deprecación. | Revisión de documentos, ADR y fechas; comprobar que el índice refleja el estado real. | Sistemas pequeños con L3 solo por una dimensión (p. ej. seguridad): la profundidad documental se limita al área reforzada; no exige arc42/C4 completo. Esta exención típica no es automática: requiere exención registrada conforme a §8. |
| **L3-02** | **Flujo de cambios y revisión reforzada** (amplía `L2-04`): trunk-based con ramas muy cortas y flags cuando la CI lo permita (u otra estrategia justificada); PR con revisión por pares cuando exista equipo; en L3 unipersonal sin revisor independiente, aplicar una alternativa documentada que preserve el objetivo de control (auto-revisión reforzada con checklist, aprobación registrada, protección de rama/merge controlado y evidencia), sin presentarla como revisión independiente; DoD; triaje de incidencias; trazabilidad release/despliegue. | Muestreo de PR/checklists y de la alternativa unipersonal documentada, historial de despliegues y documentos de cierre; revisión de DoD. | Equipo unipersonal: no se finge revisión por pares; se documenta y aplica la alternativa de control y se revisa en el piloto L3. |
| **L3-03** | **Testing por riesgo** (amplía `L2-02`/`CORE-06`): estrategia de pruebas basada en riesgo; E2E críticos; gestión de tests flaky; pruebas de seguridad y carga cuando aplique. Sin umbral global obligatorio de cobertura. | Revisión de estrategia y resultados; comprobar E2E de flujos críticos y gestión de flaky. | Componentes sin interfaz/flujos E2E (p. ej. librería): pruebas de contrato/integración críticas equivalentes. |
| **L3-04** | **Seguridad avanzada y respuesta** (amplía `L2-06`): threat modeling en cambios significativos; para aplicaciones expuestas, OWASP ASVS niveles 1–2 como referencia según exposición/riesgo; SAST y DAST según superficie; gestión de vulnerabilidades con plazos (crítico 7 días, alto 30, medio 90 para L3 expuesto) y excepciones documentadas; auditoría de acciones sensibles; respuesta a incidentes y postmortem; inventario/SBOM cuando exista requisito contractual o distribución externa (recomendado en L3 expuesto). | Revisión de threat model, configuración SAST/DAST, registro de vulnerabilidades y plazos, auditoría, runbook de incidentes; evidencia de ASVS aplicado. | DAST/threat modeling pueden adaptarse si no hay superficie web, pero deben cubrir el riesgo real del componente. Los plazos aplican a L3 expuesto; excepciones justificadas y con fecha de revisión. |
| **L3-05** | **Operación, infraestructura y observabilidad** (amplía `L2-07`): IaC obligatoria cuando hay infraestructura propia; en PaaS, configuración reproducible y justificación si no se puede usar IaC; entornos separados; CD con aprobaciones; métricas, logs, alertas y runbook; SLOs cuando exista SLA o criticidad alta; trazas cuando haya varios servicios y aporten valor; backups con RTO/RPO y restauración ensayada; mantenimiento y caducidades planificados; gestor de secretos. | Revisión de repositorio IaC/config, entornos, pipeline CD, dashboards/alertas, runbook, prueba de restauración, gestor de secretos. | Compose en producción admitido solo en proyecto personal de baja criticidad en un host con backups y rollback (J-3); no en L3 crítico. |
| **L3-06** | **Privacidad y datos sensibles** (amplía `L2-06`/G-4): evaluación humana de obligaciones legales aplicables; minimización, retención, control de acceso y cifrado cuando corresponda; registro de tratamientos y datos accesibles; no confundir esta evaluación interna con una certificación jurídica. | Revisión de inventario de datos, retención, accesos y medidas; evidencia de la evaluación humana. | Si no hay datos personales/sensibles, no aplica; si los hay, no se exime la minimización y el control de acceso. |
| **L3-07** | **Gobernanza de agentes** (amplía `L2-08` y concreta `CORE-09`/`CORE-10`): sandbox o entorno aislado para el agente; sin credenciales de producción; auditoría/registro de acciones sin datos sensibles; aprobación humana para merge y despliegue; revisión humana reforzada en cambios sensibles; gobernanza de MCP/skills si se usan (opt-in justificado, versión fijada, mínimo privilegio); SDD selectivo opcional para cambios medios/grandes. | Revisión de configuración de sandbox y permisos, registros de auditoría, aprobaciones de merge/deploy y evidencia de revisión; si hay MCP/skills, checklist y aprobación. | Si no se usan agentes o MCP/skills, se registra «no aplica»; sandbox no es exigible si no hay agentes. |

### 6.4 Controles que no se omiten por estar en L1

Estos controles aplican en **todos** los niveles aunque el resto sea mínimo:

1. **Secretos:** `CORE-03`; ningún secreto real en repositorio, historial o logs; rotación ante fuga.
2. **Datos personales:** cualquier tratamiento activa al menos L2 en seguridad/datos; L3 si son sensibles, públicos o a escala (G-4).
3. **Acciones irreversibles:** `CORE-09`; aprobación humana explícita.
4. **Agentes:** `CORE-10`; secretos fuera del contexto, contenido no confiable, revisión humana; si hay acciones externas o acceso a infraestructura, el nivel base es L3 global del componente, con especial atención en IA y seguridad.
5. **Trazabilidad:** `CORE-08`; commits legibles, estrategia de ramas, licencia/decisión, trabajo relevante en Git.
6. **Datos no regenerables:** activan `L2-07` (backup y recuperación probada) aunque el componente sea pequeño.
7. **Dependencias nuevas:** `CORE-04`; revisión antes de instalar.

### 6.5 Recomendaciones no obligatorias

Lo siguiente es recomendación o guía, nunca obligación; si se omite no requiere exención ni bloquea la validación:

- **CI:** recomendada en L1 y L2 cuando exista una opción gratuita y sencilla; **no es obligatoria en ningún nivel sin aprobación expresa del propietario** (D-3 y corrección R-02). La puerta de calidad `L2-01` se cumple con CI si existe o con comandos locales y evidencia registrada.
- Monolito modular como opción por defecto en L2/L3 cuando resulte adecuado (F-2).
- Conventional Commits en todos los niveles; obligatorio solo con automatización (E-3).
- CD recomendado en L2; TDD recomendado, nunca obligatorio (F-4).
- Actualización automatizada de dependencias recomendada desde L2 (G-5).
- Guías de Clean/Hexagonal/DDD opcionales con criterios (F-1).
- `Co-authored-by` de IA y firmas de commit opcionales (E-5, I-8).
- SLOs solo si SLA/criticidad alta; trazas si varios servicios y aportan valor (J-4).
- Cualquier tecnología o perfil es opt-in: ningún proyecto está obligado a adoptar una tecnología que no usa; los perfiles son adaptadores que solo aplican si se adoptan y usan.

---

## 7. Subida y bajada de nivel

### 7.1 Cuándo subir de nivel

- Cambia una dimensión de bajo/medio a medio/alto (nuevos datos personales, exposición pública, más integraciones, requisitos legales, más personal, agentes con acciones externas).
- Un incidente de seguridad o pérdida de datos revela un riesgo no clasificado.
- El propietario lo decide aunque no se cumpla la regla (en caso de duda se sube, con la lectura de C-1.4 en §4).
- Al retomar un proyecto tras una pausa, se revisa si algún disparador observable ha cambiado antes de reutilizar la clasificación anterior.

### 7.2 Cuándo bajar de nivel

Solo si la situación de riesgo ha cambiado de forma verificable (por ejemplo, se retira la exposición pública o se eliminan los datos sensibles) y queda registrado el motivo, la fecha y la revisión. No se baja de nivel para ahorrar trabajo sin cambio de riesgo.

---

## 8. Exenciones

Toda exención requiere los siguientes campos:

| Campo | Contenido |
|---|---|
| **ID** | Identificador estable (p. ej. `EX-001`). |
| **Regla** | `CORE-NN`, `L2-NN`, `L3-NN` o `PERFIL-NN`. |
| **Motivo** | Justificación concreta de por qué no se puede o no aporta cumplirla en este caso. |
| **Alcance** | Componente, archivo, entorno o periodo afectado. |
| **Alternativa / mitigación** | Qué se hace en su lugar (si aplica). |
| **Fecha y revisión** | Fecha de concesión/aprobación y fecha de próxima revisión. |
| **Aprobador** | Autor en L1/L2 personal; owner en proyectos con equipo y en L3 unipersonal (con autocontrol reforzado). |
| **Revisión técnica (proyectos con equipo)** | Persona designada que realiza la revisión técnica, con resultado y fecha; no sustituye la aprobación del owner. En L3 unipersonal no hay revisión independiente: se registra el autocontrol reforzado de §8. |

Reglas:

- **Nunca implícitas.** Si no está registrada, la regla hay que cumplirla. Una exención solo aplica a una regla obligatoria concreta; no hay exenciones generales ni implícitas.
- **Proyectos personales L1/L2:** el autor puede aprobar sus propias exenciones. Debe registrar la justificación concreta y todos los datos exigidos por el procedimiento general de este §8.
- **Proyectos con equipo:** la exención requiere revisión por una persona designada y aprobación del owner. La revisión técnica y la aprobación deben quedar diferenciadas y registradas; el revisor designado no sustituye automáticamente al owner en la aprobación.
- **Proyectos L3 unipersonales:** el propio desarrollador, cuando también sea el owner, puede aprobar una exención. No se exige fingir una revisión independiente; se aplica un mecanismo reforzado de autocontrol documentado que incluye, como mínimo:
  - Justificación concreta de la exención (campo Motivo).
  - Riesgo asociado (campo adicional).
  - Alternativa o mitigación adoptada (campo Alternativa / mitigación).
  - Evidencias de las comprobaciones realizadas (campo adicional).
  - Identificación del owner que acepta la decisión (campo Aprobador).
  - Fecha de aprobación y fecha de revisión (campo Fecha y revisión).
  - Declaración expresa en el registro de que se trata de una **aprobación unipersonal con autocontrol reforzado**, no de una revisión independiente.
- Las exenciones recurrentes se revisan en la revisión anual o antes si cambia el riesgo; si muchas se concentran en la misma regla, se propone simplificarla/retirarla (revisión anual del estándar, `README.md` §4.4).
- El registro de exenciones vive en el registro canónico de nivel/estado del proyecto: sección «Nivel y estado» del README en L1; `docs/state.md` en L2/L3 (C-5 / DR-05). El README enlaza en L2/L3 y no duplica.

### 8.1 «No aplica» no es una exención

- **No aplica:** la regla no es aplicable al proyecto o componente porque su condición de aplicación no se da (por ejemplo, no se usan agentes, no hay dependencias externas o no hay datos no regenerables). Se registra el motivo; no requiere aprobación de exención.
- **Exención:** la regla es aplicable y obligatoria, pero se autoriza explícitamente no cumplirla por las causas registradas en este §8. Requiere motivo, alcance, fecha, revisión, aprobador y el resto de campos y requisitos de este §8 (incluido el autocontrol reforzado cuando sea L3 unipersonal).

No se usa «no aplica» para eludir una regla cuyas condiciones sí concurren.

---

## 9. Evidencias y registro de la clasificación

El registro de clasificación contiene, como mínimo:

| Campo | Contenido |
|---|---|
| **Proyecto / componente** | Identificador y ruta o servicio. |
| **Fecha y versión del estándar** | `YYYY-MM-DD`, `standard-project vX.Y.Z`. |
| **Dimensiones** | Bajo/medio/alto por cada una de las 8, con justificación breve. |
| **Nivel base y refuerzos** | L1/L2/L3 y áreas reforzadas. |
| **Perfiles adoptados** | Solo los perfiles opt-in que el proyecto declara usar; no se exige ninguno por este modelo. |
| **Exenciones activas** | ID, regla, motivo, alcance, fecha, revisión, aprobador y, en L3 unipersonal, riesgo asociado y evidencias de las comprobaciones (o «ninguna»). |
| **Deuda técnica (si aplica)** | Deuda registrada con responsable y próximo paso; no equivale a cumplimiento (§10). |
| **Última validación** | Fecha, resultado global y enlace al informe/checklist cuando exista. |

**Ubicación canónica (C-5 / DR-05):**

- **L1:** sección «Nivel y estado» del README.
- **L2/L3:** `docs/state.md` o registro equivalente único y localizable cuando el soporte natural del proyecto no es un repositorio; el README o la entrada enlaza y no duplica.
- Un solo registro canónico por proyecto; no se mantienen dos registros con datos contradictorios.

La evidencia de la clasificación incluye las dimensiones puntuadas con su justificación (frase por dimensión media/alta), la fecha, la versión del estándar, los refuerzos aplicados, los perfiles adoptados y las exenciones vigentes. La profundidad de la evidencia es proporcional al nivel y al riesgo de la regla: en L1 basta evidencia breve y verificable; en L2 y L3 se amplía solo hasta donde el riesgo y la regla lo exijan, sin expedientes universales. Los estados y la evidencia de validación se rigen por [validation/checklist.md](../validation/checklist.md); sin evidencia verificable no se declara cumplimiento.

---

## 10. Aplicación incremental a proyectos existentes y deuda

Conforme a la decisión aprobada B-4:

- Los **cambios y prácticas nuevos** siguen el estándar; la deuda anterior se **registra** y se aborda por prioridad.
- No se exige normalización retroactiva masiva; las auditorías globales corresponden a L3 o a decisión del owner.
- La deuda técnica se registra con impacto, acción, responsable y próximo paso; el registro de deuda **no equivale a “cumple”** ni sustituye una exención cuando un requisito aplicable no se cumple.
- La clasificación de un proyecto existente usa el mismo procedimiento de §11; la deuda previa se documenta sin convertirla en requisito retroactivo no acordado.

---

## 11. Procedimiento reproducible para evaluar y revisar el nivel

1. **Inventariar componentes desplegables.** En un monolito puede ser un único componente; cada unidad que se despliega o mantiene por separado puede clasificarse aparte. Si no se puede separar razonablemente, se clasifica el conjunto.
2. **Puntuar las ocho dimensiones** por componente. Anotar una frase de justificación por dimensión alta o media.
3. **Aplicar la regla de decisión C-1** y obtener el nivel base de cada componente (§4).
4. **Anotar refuerzos por área** para identificar controles adicionales o especial atención cuando una dimensión afecte a un área (por ejemplo, seguridad/datos), sin rebajar el nivel base; calcular el nivel efectivo por regla o área como máximo entre nivel base y refuerzos aplicables (§5). Si el nivel base es L3, todas las áreas tienen nivel efectivo L3.
5. **Registrar** el resultado en el registro canónico (§9): componente, dimensiones, nivel base, refuerzos, fecha, versión del estándar, perfiles adoptados y exenciones activas (o «ninguna»).
6. **Revisar** cuando cambien datos, exposición, integraciones, equipo, infraestructura o superficie de IA, y tras un incidente de seguridad o pérdida de datos que revele un riesgo no clasificado. Aplicar §7 para subir o bajar de nivel.
7. **Validar** con la evidencia de §9 y los requisitos del nivel efectivo; la falta de evidencia no se declara cumplimiento.

El procedimiento es manual; no exige scripts, validadores automáticos ni plataformas. La clasificación y su justificación deben poder reproducirse a partir del registro canónico y de las fuentes de evidencia.

---

## 12. Trazabilidad y limitaciones

### 12.1 Fuentes y decisiones

- **Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md).
- **Decisiones aprobadas aplicadas:** C-1 (regla de clasificación), C-2 (nivel por componente y refuerzos), C-3 (exenciones y aprobadores), C-4 (nombres L1/L2/L3), G-4 (datos personales), B-4 (aplicación incremental); D-1…D-5, E-1…E-4, F-3…F-5, G-1…G-5, H-1…H-4, I-1…I-8, J-1…J-4 y K-1 en los requisitos y controles correspondientes; DR-05 (C-5 resuelta: registro canónico) y DR-06 (catálogo CORE/niveles, CI no obligatoria y alternativa L3 unipersonal). Los perfiles tecnológicos son opt-in y no se detallan en este documento.
- **Correcciones de la revisión de diseño aplicadas:** R-01/C-5 (registro único), R-02 (CI no obligatoria; puerta de calidad con evidencia local o CI), R-04 (alternativa L3 unipersonal que preserva el control sin presentarla como revisión independiente) y R-05 (perfiles opt-in; ninguna tecnología obligatoria).
- **Aclaraciones aprobadas por el propietario tras la auditoría de MVP-03 (2026-12-25):** H-01 alternativa A (L3 global cuando cualquier dimensión es alta, herencia íntegra de L2/L3 y refuerzos por área que no reducen ni limitan el nivel efectivo); H-04 (revisión y aprobación diferenciadas; owner aprueba en proyectos con equipo; L3 unipersonal con autocontrol reforzado); H-05.2 (`L2-08` titular de la obligación de `AGENTS.md`; `L2-09` remite a `L2-08`).

### 12.2 Trazabilidad por bloque y requisito

| Bloque / requisito | Decisiones aprobadas | CORE afectado | Necesidades | Trazabilidad |
|---|---|---|---|---|
| Clasificación por riesgo, ocho dimensiones y nivel base (§1–§4) | C-1, C-2, C-4 | CORE universal y agnóstico (todos) | N-11 | Ver §1–§4; `decisions/traceability.md` |
| Nivel efectivo, componentes y refuerzos (§5) | C-1, C-2, G-4 | CORE no se relaja | N-11, N-12 | Ver §5; `decisions/traceability.md` |
| `L2-01` | D-3, D-4, DR-06 | CORE-05 (puerta de calidad que verifica CORE-03/CORE-04/CORE-05/CORE-06) | N-05 | Ver §6.2; `decisions/traceability.md` |
| `L2-02` | D-2, F-5 | CORE-06 | N-04 | Ver §6.2; `decisions/traceability.md` |
| `L2-03` | H-2 | — | Sin `N-*` específica identificada; trazabilidad parcial aceptada por el propietario (O-09) | Ver §6.2; `decisions/traceability.md` |
| `L2-04` | D-4, E-1, E-2 | CORE-08 | N-08 | Ver §6.2; `decisions/traceability.md` |
| `L2-05` | E-3, E-4, H-3 | CORE-08 | N-08 | Ver §6.2; `decisions/traceability.md` |
| `L2-06` | G-1, G-2, G-4, G-5 | CORE-03, CORE-07 | N-01, N-06, N-07 | Ver §6.2; `decisions/traceability.md` |
| `L2-07` | G-4, DR-06 | — | N-12 | Ver §6.2; `decisions/traceability.md` |
| `L2-08` | D-5, I-1, I-3, I-6, I-7 | CORE-10 | N-09 | Ver §6.2; `decisions/traceability.md` |
| `L2-09` | H-1, H-2, H-4, DR-05 | CORE-02 | N-03 | Ver §6.2; `decisions/traceability.md` |
| `L3-01` | H-2, K-1, DR-06 | — | Sin `N-*` específica identificada; trazabilidad parcial aceptada por el propietario (O-09) | Ver §6.3; `decisions/traceability.md` |
| `L3-02` | D-4, E-1, E-2, DR-06 | CORE-08 | N-08 | Ver §6.3; `decisions/traceability.md` |
| `L3-03` | F-3, F-4, F-5 | CORE-06 | N-04 | Ver §6.3; `decisions/traceability.md` |
| `L3-04` | G-1, G-3 | CORE-07 | N-07 | Ver §6.3; `decisions/traceability.md` |
| `L3-05` | J-1, J-2, J-3, J-4 | CORE-03 | N-01, N-12, N-17 | Ver §6.3; `decisions/traceability.md` |
| `L3-06` | G-4 | — | Sin `N-*` específica identificada; trazabilidad parcial aceptada por el propietario (O-09) | Ver §6.3; `decisions/traceability.md` |
| `L3-07` | D-5, I-1, I-3, I-4, I-5, I-7 | CORE-09, CORE-10 | N-09 | Ver §6.3; `decisions/traceability.md` |
| Subida/bajada de nivel y refuerzos (§5, §7) | C-1, C-2, C-3 | CORE no se relaja | N-11 | Ver §5 y §7; `decisions/traceability.md` |
| Exenciones y registro canónico (§8, §9) | C-3, C-5/DR-05 | CORE-09 (aprobación humana) | N-03 | Ver §8–§9; `decisions/traceability.md` |
| Aplicación incremental y deuda (§10) | B-4 | CORE aplicable a cambios nuevos | N-13 (contexto) | Ver §10; `decisions/traceability.md` |

Las relaciones de trazabilidad vigentes se mantienen en [decisions/traceability.md](../decisions/traceability.md) y no se crean evidencias nuevas.

### 12.3 Limitaciones

- **Trazabilidad parcial aceptada por el propietario (O-09, 2026-12-25):** `L2-03`, `L3-01` y `L3-06` cuentan con justificación normativa suficiente, pero no disponen de una necesidad `N-*` específica identificada. El propietario acepta esta limitación para la versión actual del estándar. No se crearán necesidades artificiales ni se asignarán relaciones de trazabilidad sin correspondencia demostrable. La limitación podrá revisarse en futuras evoluciones del estándar si aparecen necesidades justificadas. Esta aceptación no reduce la obligatoriedad ni la validación de estos requisitos.
- No se inventan necesidades, decisiones ni evidencias. Donde no existe una `N-*` específica para `L2-03`, `L3-01` o `L3-06`, se documenta la laguna en la tabla anterior.
- La validación de los umbrales C-1/C-2, los refuerzos y las clasificaciones de los pilotos queda pendiente de pilotos reales (K-2; `decisions/traceability.md`). No bloquea la implementación del modelo.
- Este documento no define perfiles tecnológicos ni reglas de perfil; esas obligaciones pertenecen a `profiles/` cuando el proyecto adopte un perfil. Tampoco sustituye la evaluación jurídica de privacidad (G-4/L3-06) ni la verificación de seguridad profesional.
