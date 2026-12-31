# Perfil Python (`PY`)

**Estado:** perfil normativo **opt-in** vigente (0.2.0). Usar Python lo convierte en candidato; obliga solo si el propietario lo adopta y la adopción queda registrada con fecha en el registro de estado. No forma parte del CORE.
**Materializado en:** MVP-09 (2026-12-26).
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md); decisiones B-7, DR-07 y DR-06; CORE y modelo de madurez en [core/core-rules.md](../core/core-rules.md) y [core/maturity-model.md](../core/maturity-model.md).

---

## 1. Identidad y alcance

| Campo | Contenido |
|---|---|
| **ID / prefijo** | `PY` |
| **Objetivo** | Aplicar CORE y niveles a proyectos Python de forma reproducible, legible y verificable. |
| **Alcance** | Scripts, librerías, servicios web/API, bots y automatizaciones en Python (cualquier versión soportada del proyecto). |
| **Dependencias** | CORE, niveles L2/L3 aplicables, perfil Docker si se contenedoriza, perfil de base de datos si persiste. |
| **Madurez** | Reglas marcadas L1/L2/L3; aplica el nivel efectivo del componente. |
| **Adopción** | Usar Python convierte `PY` en candidato. Obliga solo cuando el propietario lo adopta y la adopción queda registrada con fecha en el registro de estado; sin adopción registrada, en auditoría se evalúa como «brechas si se adopta». |

Este perfil no relaja ni duplica `CORE-*` ni `L2-*`/`L3-*`: cita la regla relacionada y solo concreta el «cómo» propio de Python. Las herramientas se citan como ejemplos, no como obligación; otra herramienta equivalente que consiga el mismo resultado verificable es válida (CORE y `core/README.md` §3.2).

## 2. Reglas específicas

| ID | Regla | Nivel | Alcance | Validación | Exención | CORE/nivel relacionado |
|---|---|---|---|---|---|---|
| **PY-01** | Declarar dependencias en el manifiesto del ecosistema (`pyproject.toml` o `requirements.txt` según tipo de proyecto) y fijar versiones o usar lockfile cuando aplique; no usar un entorno virtual versionado. | L1+ | Proyecto Python con dependencias externas. | Revisión de manifiesto/lock; `pip check` o equivalente; en L2+ evidencia de la puerta de calidad `L2-01` (CI si existe). | Solo biblioteca estándar: declararlo en README. Ecosistema sin fijado: nota justificativa (CORE-04). | CORE-01, CORE-04 |
| **PY-02** | Usar un entorno virtual o de proyecto reproducible (documentado en README) y no depender de paquetes globales no declarados. | L1+ | Proyecto Python ejecutable. | Ejecución en entorno limpio según README; revisión de requisitos. | Entorno gestionado por contenedor/plataforma documentado (perfil Docker o equivalente). | CORE-02, CORE-04 |
| **PY-03** | Configurar formateador y linter mantenidos para Python (por ejemplo `ruff`, `black`/`flake8`) con comando documentado; el código nuevo/modificado debe cumplir. | L1+ | Código Python. | Comando de lint/formato con éxito; en L2+ evidencia de `L2-01` (CI si existe). | Script lineal: comprobación de sintaxis o `compileall` como mínimo (CORE-05). | CORE-05 |
| **PY-04** | Tests ejecutables con un comando documentado (`pytest`, `unittest` o runner del framework) y deterministas: sin dependencia de red/tiempo/estado global no aislado; usar stubs/fixtures. | L1+ | Lógica no trivial según CORE-06. | Ejecución del comando de tests; revisión de aislamiento; en L2+ evidencia de `L2-01` (CI si existe). | Exención de CORE-06 para script estrictamente lineal, justificada en README/estado. | CORE-06 |
| **PY-05** | Estructura comprensible: paquete/módulos con nombres del ecosistema, punto de entrada identificable, configuración por entorno fuera del código; evitar `sys.path` hacks y lógica de negocio en scripts de arranque. | L1+ | Proyecto Python. | Revisión de estructura y arranque. | Script pequeño de un solo archivo con propósito claro y documentado en README. | CORE-01, CORE-03 |
| **PY-06** | Seguridad básica de Python: no usar `eval`/`exec`/`pickle`/`shell=True` con datos no confiables; validar entradas; no incluir secretos en logs/excepciones; manejar excepciones sin ocultar errores. | L1+ | Código Python que recibe datos o interactúa con sistemas. | Revisión de puntos de riesgo; tests de casos límite; SAST en la puerta de calidad L2+ (CI si existe o herramienta local). | Prototipo desechable según CORE-07; nunca se exime validar entradas que cruzan un límite real. | CORE-03, CORE-07 |
| **PY-07** | Pruebas de integración con servicios desechables o stubs cuando haya persistencia/integraciones (por ejemplo base de datos temporal, respuestas simuladas). | L2+ | Componente con persistencia o integraciones. | Revisión y ejecución de suite de integración; evidencia de `L2-01`. | La de L2-02 (servicio externo no automatizable: stubs/contrato + prueba manual). | L2-02 |
| **PY-08** | Dependencias y herramientas de desarrollo separadas de las de producción cuando aplique; versiones fijadas; escaneo de dependencias en la puerta de calidad. | L2+ | Proyecto Python con dependencias. | Revisión de manifiestos y evidencia de `L2-01` (CI si existe o comando local). | Solo biblioteca estándar; ecosistema sin separación dev/prod documentado. | CORE-04, L2-06 |
| **PY-09** | Estrategia de pruebas por riesgo y cobertura como indicador (sin umbral global); E2E críticos con servicios reales o equivalentes cuando el riesgo lo justifique. | L3 | Componente L3. | Revisión de estrategia y resultados; pruebas críticas documentadas. | La de L3-03 (componentes sin flujos E2E: contrato/integración equivalentes). | L3-03 |
| **PY-10** | Para servicios en producción: logging estructurado sin datos sensibles, configuración de producción separada, manejo de errores y healthcheck si aplica. | L2+ (reforzado L3) | Servicio Python desplegado. | Revisión de configuración/logs; prueba de healthcheck. | La de L2-07/L3-05 (si no es servicio o el entorno gestionado aporta el equivalente). | L2-07, L3-05 |

Las exenciones siguen el procedimiento de [core/maturity-model.md](../core/maturity-model.md) §8: explícitas, motivadas, con alcance, fecha, revisión y aprobador según nivel; «no aplica» no es exención. Una regla de perfil tiene la misma obligatoriedad que cualquiera de CORE o niveles cuando el perfil se adopta.

## 3. Herramientas recomendadas (ejemplos, no obligación)

`pip`/`uv`/`poetry`/`pip-tools` para entorno y dependencias; `ruff`/`black`/`flake8` para lint/formato; `pytest`/`unittest`/runner del framework para tests; `mypy`/`pyright` opcional; `pip-audit`/`safety`/herramienta equivalente para vulnerabilidades; `gitleaks`/`detect-secrets` para secretos; `bandit`/Semgrep/CodeQL para SAST; `pytest-cov` como indicador (no umbral obligatorio).

## 4. Validaciones y documentación necesaria

- Comandos documentados en README/`AGENTS.md` (instalar, ejecutar, test, lint).
- `python -m compileall` o equivalente para scripts lineales sin linter aplicable (excepción CORE-05).
- Documentar versión de Python y dependencias del sistema en README.
- En L2+: estrategia breve de pruebas, y logs/configuración/healthchecks si es servicio; puerta de calidad `L2-01` (CI si existe o evidencia local).

## 5. Trazabilidad

| Objeto | Fuente / relación |
|---|---|
| Perfil y reglas `PY-01`…`PY-10` | Ver `decisions/traceability.md`; MVP-09; DR-07 (aprobada en Incremento 1, O-03) |
| CORE y niveles | `core/core-rules.md`; `core/maturity-model.md` §6 |
| Necesidades y evidencia existentes | `decisions/traceability.md`: N-04 (`PY-04`, `PY-07`, `PY-09`), N-05 (`PY-03`), N-06 (`PY-01`, `PY-08`), N-07 (`PY-06`); sin necesidades nuevas. `PY-02`, `PY-05` y `PY-10` no tienen `N-*` específica asignada y no se les atribuyen relaciones no respaldadas |
| Validación | `validation/checklist.md` (MVP-11) |
| Perfiles relacionados | `profiles/docker.md`, `profiles/postgresql.md`, `profiles/sql-server.md` (solo si se adoptan) |

**Límites:** no hay evidencia directa en proyectos reales de todos los stacks Python; las reglas son adaptación de CORE/niveles y prácticas generales, sujetas a pilotos. El perfil no obliga a usar Docker, PostgreSQL ni ninguna herramienta concreta.
