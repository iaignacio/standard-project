# Checklist de validación manual

**Estado:** checklist manual de apoyo vigente (0.2.0), adaptado al sistema global en la Fase 7 (R01 T02, 2026-12-31); **no crea obligaciones ni reglas nuevas ni IDs nuevos**. Comprueba reglas existentes de [core/core-rules.md](../core/core-rules.md), [core/maturity-model.md](../core/maturity-model.md), [core/documentation-system.md](../core/documentation-system.md), los perfiles adoptados en [profiles/](../profiles/) y, como orientación sin obligación, las fichas de [dominios/](../dominios/README.md).
**Materializado en:** MVP-11 (2026-12-26).
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md); decisiones B-1, B-3 y DR-08 (método manual; aprobación formal pendiente); alcance de la adaptación en [decisions/0013-checklist-plantillas-ejemplos-y-workflows.md](../decisions/0013-checklist-plantillas-ejemplos-y-workflows.md).
**Uso:** lo ejecuta una persona (o un agente en modo solo lectura que prepare evidencia) en `WF-VALIDATE`, o como instrumento de evidencia de las skills `standard-project-init` y `standard-project-adopt` en su parte aplicable. No hay scripts ni validadores automáticos; los comandos que se citan son los que el propio proyecto debe tener documentados (`CORE-02`, `CORE-05`, `CORE-06`), y solo si existen. Cada fila se evalúa cuando su disparador concurre; no se muestran comprobaciones de software en proyectos que no lo sean salvo dependencia real.

---

## 1. Reglas de uso y estados

Estados admitidos para cada requisito:

| Estado | Significado | Evidencia / efecto |
|---|---|---|
| **Cumple** | Existe evidencia suficiente de que la obligación se satisface. | Debe citar evidencia concreta: comando y fecha, CI, documento, configuración efectiva o revisión. |
| **No cumple** | Existe evidencia suficiente de que la obligación se incumple. | Debe registrar brecha y acción. La falta de evidencia no fundamenta este estado. El requisito no cambia de estado por existir un plan aprobado; el gate obligatorio del nivel queda **No superado**. Solo una exención registrada (estado **Exento**) permite superar el gate cuando la obligación admite exención. |
| **Exento** | Existe una exención formal, vigente, registrada y aplicable a la obligación concreta, cuando dicha obligación admite exención. | Debe citar ID y campos de [core/maturity-model.md](../core/maturity-model.md) §8 (motivo, alcance, fecha, revisión, aprobador; en L3 unipersonal, autocontrol reforzado). No se marca por una mera justificación técnica ni para una regla que no admite exención. |
| **No aplica** | El supuesto de aplicación de la regla no concurre realmente (sin agentes, sin dependencias externas, sin datos no regenerables, perfil no adoptado, etc.). | Se registra el motivo; no es exención y no exige aprobación de exención. No oculta falta de evidencia ni de acceso al runtime. |
| **Pendiente de evidencia** | No se dispone todavía de información o comprobaciones suficientes para determinar el cumplimiento. | Se declara como tal; **no cuenta como cumplimiento ni como incumplimiento** y deja el gate correspondiente **No superado**. La evidencia que falte o esté caducada vuelve a este estado. La falta de acceso al runtime o de evidencia necesaria se registra aquí; no se convierte automáticamente en **No aplica**. |

**Quién asigna y qué cambia el contexto:**

- El evaluador (persona responsable, o agente en solo lectura que prepare evidencia) asigna `Cumple`, `No cumple`, `No aplica` y `Pendiente de evidencia`. **Solo la aprobación humana registrada** puede otorgar `Exento`, con la exención completa de `core/maturity-model.md` §8.
- Si cambian nivel, dominios, tecnologías o agentes, se reevalúan las filas cuyo disparador cambió; el cambio queda en el registro único. La evidencia caducada vuelve a `Pendiente de evidencia`. La revisión periódica de exenciones sigue `WF-MAINTAIN`.
- **Anti-abuso de `Exento` y `No aplica`:** una exención sin ID, campos completos o aprobador no es válida (es incumplimiento de `C-3`); `No aplica` nunca se usa por falta de acceso o de evidencia; el informe de validación lista **todas** las `Exento` y `No aplica` con su motivo; en auditoría se revisan todas las `Exento` y una muestra de `No aplica`. `No aplica` no es exención (`core/maturity-model.md` §8.1).
- **Correspondencia con el vocabulario de evidencia de agentes** (`guides/contrato-de-agentes.md` §7): solo `validado` (con evidencia) puede fundamentar `Cumple`; `no verificable` → `Pendiente de evidencia`; `propuesto` y `simulado` nunca fundamentan `Cumple`.
- **Requisitos compuestos:** cuando solo parte de un requisito concurra (p. ej. `CORE-08` con parte Git y parte licencia, `CORE-04` con manifiesto y revisión, `L2-01` con varios controles), registra en «Evidencia / nota» qué parte aplica y su motivo; no se cambia el vocabulario de estados ni se duplica el ID.

Reglas de reporte:

- Una evidencia indica **qué** se comprobó, **cómo** (comando/CI/revisión), **cuándo** y **resultado**, con enlace o ruta si existe; nunca reproduce secretos ni datos sensibles. Cuando la regla lo exija, distingue configuración declarada, renderizada, efectiva de runtime, estado real de los procesos y comportamiento observable; la disponibilidad de una configuración no demuestra que se aplique.
- Solo se marca **Cumple** con evidencia verificable y comprobación suficiente; sin evidencia se marca **Pendiente de evidencia**. La ausencia de comprobación no se convierte en **Cumple** ni en **No aplica**.
- **No cumple** exige evidencia suficiente de incumplimiento; la falta de evidencia no se usa como fundamento para **No cumple** (se registra **Pendiente de evidencia**).
- **Exento** solo procede si la regla concreta admite exención y existe exención formal, vigente y registrada conforme a `core/maturity-model.md` §8; una mera justificación técnica no convierte un incumplimiento en **Exento**.
- **No aplica** exige que el supuesto de aplicación no concurra realmente; no se usa para ocultar falta de evidencia o de acceso al runtime.
- Una exención de un control no subsana el incumplimiento de otro ni anula obligaciones de CORE.
- No se declara cumplimiento del nivel (`Cumple el nivel efectivo`) si algún requisito obligatorio aplicable está en **No cumple** o **Pendiente de evidencia**. Un plan de corrección aprobado o la deuda registrada no cambian el estado del requisito ni convierten un gate **No superado** en superado; solo pueden sustentar un cierre global con deuda registrada cuando el propietario acepta expresamente esa deuda y el plan (ver §7), sin declarar cumplimiento pleno.
- Las evidencias caducan al cambiar riesgo, configuración, dependencias críticas o nivel; se repite la validación.
- En L3/equipo, la revisión de resultados críticos la realiza otra persona cuando sea posible; en unipersonal, se aplica la alternativa documentada de `L3-02` sin presentarla como revisión independiente.
- El informe final sigue el formato de §6 y no es certificación externa (B-1/B-3).

## 2. Datos de la validación

| Campo | Valor |
|---|---|
| Proyecto / componente(s) | |
| Fecha de validación | |
| Versión del estándar aplicada | `standard-project v0.2.1` (o versión declarada) |
| Nivel base y refuerzos | |
| Dominios orientativos | <software, web, documentación y formación, hardware y dispositivos, infraestructura y automatización; o «ninguno»> |
| Contexto Cliente | <sí/no; no añade comprobaciones propias, solo modula dimensiones y evidencia orientativa> |
| Agentes implicados | <sí/no> |
| Tecnologías activadas (perfiles) | <perfiles declarados en el registro único, p. ej. `PY` / `PG` / `DCK` / `SQL`; o «ninguno»> |
| Registro único de estado | Sección «Nivel y estado» del README (L1), `docs/state.md` (L2/L3) o registro equivalente único y localizable cuando no hay repositorio |
| Responsable de la autodeclaración | |

## 3. Checklist CORE (`CORE-01`…`CORE-10`)

Aplica en L1, L2 y L3; cada fila se evalúa solo cuando su disparador concurre, y `No aplica` se registra con motivo verificable (por ejemplo, sin agentes en `CORE-10`, sin dependencias en `CORE-04` o sin código en `CORE-05`/`CORE-06`).

| ID | Comprobación (qué mirar) | Disparador | Evidencia esperada | Estado | Evidencia / nota |
|---|---|---|---|---|---|
| `CORE-01` | Estructura comprensible, `.gitignore`, sin artefactos generados ni copias de trabajo versionadas. | Siempre que exista un proyecto o soporte con trabajo; adaptar la comprobación al soporte (con o sin Git). | Revisión del árbol y archivos versionados o del soporte. | | |
| `CORE-02` | README veraz con propósito, requisitos, ejecución, configuración (o indicación) y tests (o justificación); comandos ejecutables. | Siempre que el proyecto deba ser comprensible y localizable; los comandos solo si existen. | README o entrada equivalente y ejecución de comandos documentados. | | |
| `CORE-03` | Configuración separada, `.env.example` si aplica, secretos fuera de repo/historial/logs; rotación si hubo fuga. | Si hay configuración, credenciales o secretos. | Revisión de configuración; escaneo de secretos redactado; registro de rotación si aplica. | | |
| `CORE-04` | Dependencias declaradas y fijadas/lock; revisión de dependencias nuevas; sin instalaciones no verificadas. | Si hay dependencias externas o instalaciones no verificadas. | Manifiesto/lock; revisión del diff; comprobación de dependencias. | | |
| `CORE-05` | Formateador y linter aplicables con comando documentado; código nuevo/modificado cumple. | **Solo si hay código** (definitivo, ADR-0015); sin código → `No aplica` motivado. | Comando y salida; en L2+ evidencia de `L2-01`. | | |
| `CORE-06` | Tests de lógica no trivial y regresión, deterministas, con comando documentado; sin umbral global de cobertura. | **Solo si hay código** (definitivo, ADR-0015); sin código → `No aplica` motivado. | Comando y salida de tests; revisión de casos; justificación si script lineal. | | |
| `CORE-07` | Validación en límites de confianza, fallo cerrado, errores sin detalles internos, mínimo privilegio, logs sin datos sensibles. | Si hay límites de confianza, entradas no confiables, permisos o datos sensibles. | Revisión de puntos de entrada/errores/permisos; tests de casos límite. | | |
| `CORE-08` | Commits legibles, estrategia de ramas documentada, trabajo relevante en Git, licencia/decisión, tags trazables si aplica. | Si hay control de versiones/Git; la licencia o decisión, cuando exista obra o entregable. | Historial; documento de estrategia; licencia o decisión; estado del control de versiones. | | |
| `CORE-09` | Aprobación humana registrada para acciones irreversibles; permisos coherentes. | Si existen acciones irreversibles o intervención de agentes o automatismos. | Configuración de permisos; registro de aprobaciones; muestreo de cambios. | | |
| `CORE-10` | Si hay agentes: `AGENTS.md` (L2+ obligatorio, L1 recomendado), permisos efectivos, secretos fuera del contexto, contenido no confiable, revisión del diff real, gates aplicados. | Si hay agentes; ver también §8 y `guides/contrato-de-agentes.md`. | `AGENTS.md`; configuración de permisos; diff revisado; evidencia de puerta de calidad/validación. | | |

## 4. Checklist de madurez y documentación

### 4.1 Requisitos L2 (`L2-01`…`L2-09`)

Solo si el componente tiene nivel efectivo L2 o L3.

| ID | Comprobación | Disparador | Evidencia esperada | Estado | Evidencia / nota |
|---|---|---|---|---|---|
| `L2-01` | Puerta de calidad reproducible: formato/lint, tests, secretos y dependencias ejecutados y registrados antes de integrar; CI recomendada, no obligatoria; si hay CI, no se integra en rojo. | **Solo si hay código** (definitivo, ADR-0015); sin código → `No aplica` motivado. | Evidencia de la puerta (CI o comandos locales con fecha/resultado); muestra de cambio. | | |
| `L2-02` | Pruebas de integración deterministas con servicios desechables o stubs cuando hay persistencia/integraciones; estrategia breve por riesgo. | Si hay persistencia o integraciones. | Suite de integración y ejecución; revisión de flujos críticos. | | |
| `L2-03` | Estructura modular y documentación técnica: arquitectura breve (contexto/contenedores o equivalente + integraciones/datos), ADR/MADR para decisiones significativas, deuda registrada. | Si existe arquitectura o decisiones significativas que documentar; siempre en L2/L3 en la parte aplicable al soporte. | Documentos de arquitectura y ADR; deuda con responsable/próximo paso. | | |
| `L2-04` | Flujo de cambios y revisión acorde al nivel: ramas cortas/estrategia, PR o auto-revisión guiada registrada en unipersonal, PR con revisión por pares con equipo; evidencia de puerta de calidad. | Si hay cambios que integrar y un flujo de control de cambios acorde al nivel. | PR/checklist, historial de cambios y evidencia de `L2-01` si existe. | | |
| `L2-05` | Versiones y changelog: SemVer cuando hay consumidores/artefactos versionados; CHANGELOG cuando hay releases o consumidores (recomendado en L2); tags trazables. | Si hay versiones, releases, artefactos versionados o consumidores. | Versión/tag/CHANGELOG coherentes y tag ancestro de la rama principal cuando aplique. | | |
| `L2-06` | Seguridad de aplicación y cadena de suministro: secretos, auth/authz si aplica, entradas, errores, dependencias; SAST/escaneo en la puerta de calidad; rotación documentada; controles L2 si hay datos personales. | Si hay superficie de ataque, secretos, dependencias o datos personales. | Evidencia de puerta de calidad, configuración y revisión de datos personales. | | |
| `L2-07` | Datos, backups y operación: logs sin datos sensibles; healthchecks si es servicio; backups y restauración comprobada si hay datos no regenerables; rollback documentado. | Si hay datos no regenerables, operación o servicio. | Revisión de logs/config; prueba o fecha de restauración; documento de rollback. | | |
| `L2-08` | Uso de agentes (titular de `AGENTS.md`): `AGENTS.md` si se usan agentes, planificación previa en cambios no triviales, autonomía y límites efectivos, defensa frente a prompt injection. | Si se usan agentes. | `AGENTS.md`, permisos de la herramienta, plan/diff de cambio no trivial. | | |
| `L2-09` | Documentación mínima y continuidad: README completo, guía de configuración/API si aplica, registro de estado/decisiones/próximo paso; remite a `L2-08` para `AGENTS.md`. | Siempre en L2/L3, en la parte aplicable al soporte; registro único o equivalente localizable. | Revisión contra `core/documentation-system.md` §3.2 y prueba de reentrada. | | |

### 4.2 Requisitos L3 (`L3-01`…`L3-07`)

Solo si el componente tiene nivel efectivo L3.

| ID | Comprobación | Disparador | Evidencia esperada | Estado | Evidencia / nota |
|---|---|---|---|---|---|
| `L3-01` | Arquitectura y decisiones: documentación de arquitectura con riesgos, ADR para decisiones significativas, índice documental con estados/fecha, política de mantenimiento/deprecación. | Siempre en L3, en la parte aplicable al soporte. | Documentos, ADR, fechas e índice; comprobación de que refleja el estado real. | | |
| `L3-02` | Flujo de cambios y revisión reforzada: trunk-based/ramas cortas o estrategia justificada; PR con revisión por pares con equipo; en L3 unipersonal, alternativa documentada que preserve el control (sin presentarla como revisión independiente); DoD, triaje y trazabilidad de release/despliegue. | Siempre en L3, en la parte aplicable al soporte. | Muestreo de PR/checklists y alternativa unipersonal, historial de despliegues, DoD. | | |
| `L3-03` | Testing por riesgo: estrategia por riesgo, E2E críticos, gestión de flaky, pruebas de seguridad/carga si aplica; sin umbral global de cobertura. | Si hay código o lógica que probar. | Estrategia, resultados y E2E críticos. | | |
| `L3-04` | Seguridad avanzada y respuesta: threat modeling en cambios significativos; ASVS 1–2 como referencia si hay exposición; SAST/DAST según superficie; plazos de vulnerabilidades en L3 expuesto; auditoría, respuesta a incidentes/postmortem; SBOM si aplica. | Si hay exposición, límites de confianza o superficie de ataque. | Threat model, configuración SAST/DAST, registro de vulnerabilidades/plazos, runbook de incidentes. | | |
| `L3-05` | Operación, infraestructura y observabilidad: IaC cuando hay infraestructura propia (PaaS con configuración reproducible y justificación si no hay IaC); entornos separados; CD con aprobaciones; métricas/logs/alertas/runbook; SLOs si aplica; backups con RTO/RPO y restauración ensayada; mantenimiento/caducidades; gestor de secretos. | Si hay operación, infraestructura propia o servicio desplegado. | Repositorio IaC/config, pipeline, dashboards/alertas, runbook, prueba de restauración, gestor de secretos. | | |
| `L3-06` | Privacidad y datos sensibles: evaluación humana de obligaciones legales aplicables, minimización, retención, control de acceso y cifrado cuando corresponda; inventario de tratamientos; no confundir con certificación jurídica. | Si se tratan datos sensibles u obligaciones legales aplicables. | Inventario de datos, retención, accesos, medidas y evaluación humana. | | |
| `L3-07` | Gobernanza de agentes: sandbox/entorno aislado, sin credenciales de producción, auditoría sin datos sensibles, aprobación humana para merge/despliegue, revisión reforzada; MCP/skills opt-in justificados y con versión fijada; SDD selectivo opcional. | Si hay agentes. | Configuración de sandbox/permisos, auditoría, aprobaciones, evidencia de revisión. | | |

### 4.3 Documentación mínima y seguridad (apoyo transversal)

| Comprobación | Regla / referencia | Estado | Evidencia / nota |
|---|---|---|---|
| README como puerta de entrada y comandos verificados | `CORE-02`; `core/documentation-system.md` §4 | | |
| Decisión de licencia documentada (`LICENSE` válido o decisión en README) | `CORE-08`; `core/documentation-system.md` §4 | | |
| Estado canónico único: README en L1, o `docs/state.md` / registro equivalente único y localizable en L2/L3, sin duplicar | `C-5`/`DR-05`; `L2-09`; `core/documentation-system.md` §16; `core/maturity-model.md` §9 | | |
| AGENTS.md mínimo y veraz si se usan agentes | `CORE-10`; `L2-08`; `core/documentation-system.md` §15 | | |
| Sin secretos en repo, historial, logs ni contexto de agentes | `CORE-03`; `L2-06`; `L3-04` | | |
| Backups/restauración comprobada si hay datos no regenerables | `L2-07`; `L3-05` | | |
| Deuda y exenciones honestas, sin declarar cumplimiento donde no lo hay | `core/maturity-model.md` §8 y §10; `L2-03`; `L2-09` | | |
| Documentación sin contradicciones ni referencias rotas relevantes | `core/documentation-system.md` §17–§18 | | |

## 5. Perfiles adoptados (por remisión)

Aplica **solo** si el proyecto declara el perfil y usa la tecnología (perfiles opt-in). Las reglas viven en [`profiles/`](../profiles/) y este checklist **no las copia**: se evalúan en su fuente con los mismos estados y evidencia. Si no se usa la tecnología, cada regla se registra como **No aplica** con motivo; no se exige exención.

| Perfil | Fuente única de reglas | Cómo evaluar |
|---|---|---|
| Python (`PY`) | [`profiles/python.md`](../profiles/python.md) (`PY-01`…`PY-10`) | Evaluar en el perfil cada regla cuyo disparador concurra. |
| Docker (`DCK`) | [`profiles/docker.md`](../profiles/docker.md) (`DCK-01`…`DCK-03`, `DCK-05`…`DCK-12`; `DCK-04` retirada) | Evaluar en el perfil; la proporcionalidad de evidencia y las exenciones son las del perfil. |
| PostgreSQL / MariaDB / MySQL (`PG`) | [`profiles/postgresql.md`](../profiles/postgresql.md) (`PG-01`…`PG-08`) | Evaluar en el perfil; MariaDB/MySQL usan las mismas reglas adaptando dialecto. |
| SQL Server / T-SQL (`SQL`) | [`profiles/sql-server.md`](../profiles/sql-server.md) (`SQL-01`…`SQL-05`) | Concreciones de `PG-02`, `PG-03`, `PG-04`, `PG-06` y `PG-08`; misma evidencia adaptada, sin doble evidencia. |

Tabla de apoyo (una fila por regla del perfil aplicable; los IDs y el texto se consultan en su fuente):

| Perfil | Regla | Fuente | Estado | Evidencia / nota |
|---|---|---|---|---|
| | | | | |

### 5.1 Python (`PY-01`…`PY-10`) — por remisión

Las reglas y sus comprobaciones están en [`profiles/python.md`](../profiles/python.md). No se copian aquí.

### 5.2 Docker (`DCK-01`…`DCK-12`) — por remisión

Las reglas, la proporcionalidad de evidencia y las exenciones están en [`profiles/docker.md`](../profiles/docker.md). No se copian aquí.

### 5.3 PostgreSQL / MariaDB / MySQL (`PG-01`…`PG-08`) — por remisión

Las reglas están en [`profiles/postgresql.md`](../profiles/postgresql.md). No se copian aquí.

### 5.4 SQL Server / T-SQL (`SQL-01`…`SQL-05`) — por remisión

Las concreciones dialectales y su remisión a `PG-*` están en [`profiles/sql-server.md`](../profiles/sql-server.md). No se copian aquí.

## 5 bis. Bloques orientativos (sin IDs nuevos)

Estos bloques **no crean obligaciones ni identificadores**: orientan la lectura de las fichas de dominio, del contexto `Cliente` y de los agentes. Las obligaciones siguen siendo las reglas `CORE-*`, `L2-*`, `L3-*` y las del perfil adoptado.

### 5.5 Dominios aplicables (orientativo, sin IDs)

Por cada dominio aplicable según [`dominios/README.md`](../dominios/README.md) y su ficha, usar su fila «Validación» como comprobación orientativa con la evidencia indicada:

| Dominio | Ficha | Validación orientativa | Evidencia orientativa | Estado | Nota |
|---|---|---|---|---|---|
| Software | [`dominios/software.md`](../dominios/software.md) | Pruebas deterministas de lógica no trivial, formato/lint, build reproducible, dependencias declaradas | Comandos y salidas verificables | | |
| Web | [`dominios/web.md`](../dominios/web.md) | Sitio accesible y navegable, enlaces, accesibilidad y rendimiento cuando importan, publicación/dominio/TLS, restauración | Comprobaciones de enlaces, publicación y copia | | |
| Documentación y formación | [`dominios/documentacion-y-formacion.md`](../dominios/documentacion-y-formacion.md) | Exactitud y vigencia de fuentes, claridad, coherencia pedagógica, ejercicios y soluciones | Revisión, fuentes citadas y ejercicios comprobados | | |
| Hardware y dispositivos | [`dominios/hardware-y-dispositivos.md`](../dominios/hardware-y-dispositivos.md) | Funcionamiento real, alimentación y seguridad física, conexiones, firmware reproducible, montaje, inspección y recuperación | Prueba funcional, registro de montaje y copia de imagen/configuración | | |
| Infraestructura y automatización | [`dominios/infraestructura-y-automatizacion.md`](../dominios/infraestructura-y-automatizacion.md) | Servicio o automatización funcional, red y configuración, accesos mínimos, secretos protegidos, copia y restauración | Comprobación del servicio, permisos, copia/restauración y registro de ejecución | | |

### 5.6 Contexto Cliente (orientativo, sin filas propias)

El contexto `Cliente` no añade comprobaciones propias: modula las dimensiones existentes en la clasificación (`core/maturity-model.md` §3.1). Como evidencia orientativa, cuando exista contexto `Cliente`, cabe registrar la aceptación de terceros, la entrega de materiales y los plazos y la confidencialidad reflejados en el registro único.

### 5.7 Agentes (por remisión, sin matriz nueva)

Si hay intervención de agentes, evaluar las reglas aplicables (`CORE-09`, `CORE-10`, `L2-08`, `L3-07`) y remitir la autonomía y los límites a la matriz canónica de [`guides/contrato-de-agentes.md`](../guides/contrato-de-agentes.md) §4 y al vocabulario de evidencia de su §7. Este checklist no copia la matriz ni crea reglas nuevas. La evidencia de cumplimiento usa `realizado`, `propuesto`, `simulado`, `validado` o `no verificable`; solo `validado` con evidencia puede fundamentar `Cumple`.

## 6. Trazabilidad, exenciones y DoD

| Comprobación | Referencia | Estado | Evidencia / nota |
|---|---|---|---|
| Cada regla aplicable (`CORE`/`L2`/`L3`/perfiles adoptados) tiene estado y evidencia en este checklist o en el informe | `core/documentation-system.md` §12; `core/README.md` §3 | | |
| Cada exención vigente cita ID de regla y todos los campos exigidos | `core/maturity-model.md` §8 | | |
| Las exenciones están registradas en el registro único del nivel y tienen fecha de revisión | `core/maturity-model.md` §8–§9; `C-3` | | |
| Los «no aplica» tienen motivo y no se usan para eludir reglas aplicables | `core/maturity-model.md` §8.1 | | |
| La deuda técnica está registrada con impacto, responsable y próximo paso y no equivale a cumplimiento | `core/maturity-model.md` §10; `L2-03`/`L2-09` | | |
| DoD aplicable al nivel revisada al cierre del cambio/ronda | `templates/definition-of-done.md`; `L3-02` si aplica | | |
| Referencias a decisiones, versiones del estándar y perfiles coherentes con el registro de estado | `core/documentation-system.md` §16–§18 | | |

## 7. Gates y resultado global

| Gate | Composición | L1 | L2 | L3 | Resultado del gate | ¿Permite cerrar? |
|---|---|---|---|---|---|---|
| Gate CORE | `CORE-01`…`CORE-10` aplicables en `Cumple`/`Exento`/`No aplica` | Obligatorio | Obligatorio | Obligatorio | | |
| Gate L2 | `L2-01`…`L2-09` aplicables en `Cumple`/`Exento`/`No aplica` | No aplica | Obligatorio | Obligatorio | | |
| Gate L3 | `L3-01`…`L3-07` aplicables en `Cumple`/`Exento`/`No aplica` | No aplica | No aplica | Obligatorio | | |
| Gate tecnologías (perfiles activados) | Reglas del perfil adoptado en `Cumple`/`Exento`/`No aplica` (evaluadas en `profiles/`) | Si aplica | Si aplica | Si aplica | | |

Reglas de gate (no crean obligaciones nuevas):

- Un gate se supera si **todos** sus requisitos aplicables están en **Cumple**, **Exento** o **No aplica** justificado. Si algún requisito aplicable está en **No cumple** o **Pendiente de evidencia**, el gate queda **No superado**.
- Si un requisito obligatorio aplicable está en **No cumple** o **Pendiente de evidencia**, **no se declara «Cumple el nivel efectivo»** del nivel. El informe lo marca como brecha o pendiente y el propietario decide si corrige, exime o asume la deuda.
- **Existencia de deuda aprobada:** hay un plan de corrección aprobado para deuda de un proyecto existente (B-4) con acción, responsable y siguiente paso. Su existencia o aprobación no convierte el requisito en **Cumple**, no sustituye una exención y no transforma un gate **No superado** en superado.
- **Aceptación de la deuda por el propietario:** consta decisión expresa del propietario aceptando la deuda y el plan; es un hecho distinto de la mera existencia del plan y no se presume. El resultado global **Cumple con observaciones o deuda registrada** puede reflejar observaciones no bloqueantes o un cierre global con deuda registrada cuando el propietario acepta expresamente la deuda; no equivale a **Cumple el nivel efectivo**, no supera gates pendientes y no convierte requisitos en cumplidos.
- La ausencia de CI no exime de la puerta de calidad `L2-01` cuando hay código; si existe CI roja, no se integra en L2/L3.
- `CORE-05`, `CORE-06` y `L2-01` están anotadas «solo si hay código» de forma definitiva ([ADR-0015](../decisions/0015-cierre-documental-y-candidata-0.2.0.md)); su redacción y su ID no cambian.

**Resultado global:** `Cumple el nivel efectivo` (todos los requisitos aplicables en Cumple/Exento/No aplica y todos los gates superados) / `Cumple con observaciones o deuda registrada` (observaciones no bloqueantes o deuda con plan aprobado y aceptación expresa del propietario; distinto del cumplimiento pleno) / `No cumple` / `Pendiente de evidencia` (seleccionar y justificar; el estándar no certifica).

## 8. Informe de validación / autodeclaración (formato mínimo)

1. **Identificación:** proyecto, componente(s), fecha, versión del estándar, dominios orientativos, contexto `Cliente` si existe, agentes implicados y tecnologías activadas (perfiles).
2. **Nivel efectivo:** dimensiones, nivel base, refuerzos y justificación (enlace al registro único).
3. **Resultado por bloques:** CORE, L2, L3, perfiles (por remisión), dominios orientativos, contexto `Cliente` y agentes; tabla de estados con evidencia y exenciones.
4. **Gates:** resultado por gate y si permite integrar/cerrar.
5. **Brechas y deuda:** prioridad, impacto, acción y siguiente paso.
6. **Exenciones vigentes:** ID, regla, motivo, alcance, fecha, revisión y aprobador.
7. **Evidencia:** comandos, evidencia de la puerta de calidad (CI si existe), fechas y enlaces (sin secretos).
8. **Límites de la validación:** qué no se verificó y por qué; declaración expresa de que no es certificación ni auditoría profesional.
9. **Aceptación:** responsable y fecha de la autodeclaración.

El informe se guarda versionado en el proyecto consumidor (enlace desde el registro de estado; en L2/L3 puede ser documento o sección del estado) y se actualiza tras cada validación relevante; no se duplica en varios sitios (`core/documentation-system.md` §16).

## 9. Trazabilidad

| Bloque | Regla / documento público | Decisiones / necesidades existentes |
|---|---|---|
| Estados, evidencia y reporte (§1, §8) | `core/README.md` §1; `core/documentation-system.md` §12 | B-1, B-3; DR-08; N-18 |
| CORE (§3) | `core/core-rules.md`; `CORE-01`…`CORE-10` | D-1…D-5, G-1…G-4; N-01…N-10 |
| Madurez y documentación (§4) | `core/maturity-model.md`; `L2-01`…`L2-09`, `L3-01`…`L3-07`; `core/documentation-system.md` | C-1…C-5, H-1…H-4; N-03, N-04, N-08, N-11, N-12, N-17 |
| Perfiles (§5) | `profiles/*.md` | DR-07; decisiones del propietario 1A–5A (DCK-08…DCK-12) y precisiones de alcance/evidencia (2026-12-27); N-15, N-16, N-04, N-06, N-07 |
| Bloques orientativos: dominios, contexto Cliente y agentes (§5 bis) | `dominios/*.md`; `core/maturity-model.md` §3.1; `guides/contrato-de-agentes.md` | ADR-0010, ADR-0011, ADR-0012, ADR-0013; sin IDs nuevos |
| Exenciones, deuda y gates (§6–§7) | `core/maturity-model.md` §8–§10 | C-3, B-4, K-2; N-11, N-13 |

**Límites:** checklist manual; no ejecuta comandos ni corrige el proyecto; no certifica cumplimiento; no verifica enlaces externos ni servicios; no inventa reglas ni exenciones. El método se aplicó en la prueba de escritorio de los casos L1/L2/L3 durante la construcción del estándar.
