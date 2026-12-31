# Perfil SQL Server / T-SQL (`SQL`) — perfil secundario

**Estado:** perfil normativo **opt-in** vigente (0.2.0). Usar SQL Server/T-SQL lo convierte en candidato; obliga solo si el propietario lo adopta y la adopción queda registrada con fecha en el registro de estado. Es un perfil **secundario**, no preferente para proyectos personales nuevos. No duplica las obligaciones relacionales de `PG-01`…`PG-08`.
**Materializado en:** MVP-09 (2026-12-26).
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md); decisiones DR-07 y R-03; CORE y modelo de madurez en [core/core-rules.md](../core/core-rules.md) y [core/maturity-model.md](../core/maturity-model.md).

---

## 1. Identidad y alcance

| Campo | Contenido |
|---|---|
| **ID / prefijo** | `SQL` |
| **Objetivo** | Cubrir proyectos que ya usan SQL Server/T-SQL, normalmente en entorno profesional, con las mismas garantías relacionales del perfil PostgreSQL adaptadas al dialecto. |
| **Alcance** | Proyectos que usan SQL Server/T-SQL. Es un perfil **secundario**, no preferente para proyectos personales nuevos; solo se adopta si el proyecto usa esta tecnología. |
| **Dependencias** | CORE y niveles; obligaciones relacionales compartidas de `PG-01`…`PG-08` adaptadas; perfil del lenguaje si aplica. |
| **Madurez** | L1/L2/L3 según reglas. |
| **Adopción** | Usar SQL Server/T-SQL convierte `SQL` en candidato. Obliga solo cuando el propietario lo adopta y la adopción queda registrada con fecha en el registro de estado; sin adopción registrada, en auditoría se evalúa como «brechas si se adopta». |

## 2. Reglas específicas

Las obligaciones relacionales generales son las de `PG-01`…`PG-08` ([profiles/postgresql.md](postgresql.md)) —una sola definición—; las reglas `SQL-01`…`SQL-05` son concreciones dialectales/operativas para T-SQL de esas reglas (`SQL-01`→`PG-02`, `SQL-02`→`PG-03`, `SQL-03`→`PG-04`, `SQL-04`→`PG-06`, `SQL-05`→`PG-08`): **no constituyen obligaciones independientes ni exigen doble evidencia**. Se validan con la misma evidencia de la regla `PG-*` correspondiente adaptada a SQL Server, registrada una sola vez.

| ID | Regla | Nivel | Alcance | Validación | Exención | CORE/nivel relacionado |
|---|---|---|---|---|---|---|
| **SQL-01** | SQL dinámico con parámetros; si `EXEC`/`sp_executesql` es imprescindible, usar parámetros y validar identificadores con allowlist; no concatenar entradas no confiables. | L1+ | T-SQL con SQL dinámico. | Revisión estática de SQL/código; pruebas de entradas maliciosas (misma evidencia que `PG-02` adaptada, sin doble registro). | La de `PG-02`/CORE-07. | CORE-07, PG-02 |
| **SQL-02** | Errores y transacciones consistentes (`TRY/CATCH` o equivalente); no ocultar fallos con `@@ERROR` mal comprobado; errores al usuario sin detalles internos. | L1+ | Operaciones de escritura o multi-paso. | Revisión de procedimientos y pruebas de error/rollback (misma evidencia que `PG-03` adaptada). | La de `PG-03`. | CORE-07, PG-03 |
| **SQL-03** | Credenciales fuera de scripts; usuarios de aplicación con mínimo privilegio, sin `sa` ni permisos de administrador; permisos limitados a esquema/objetos necesarios; secretos fuera de logs. | L1+ | Configuración y roles de SQL Server. | Revisión de scripts de permisos/configuración; escaneo de secretos; prueba con usuario de aplicación (misma evidencia que `PG-04` adaptada). | La de `PG-04`/CORE-03/CORE-07. | CORE-03, CORE-07, PG-04 |
| **SQL-04** | **Concreción T-SQL de `PG-06`/L2-07 (no obligación independiente):** política de backup, copia fuera del host cuando aplique, prueba de restauración registrada y procedimiento documentado. | L2+ (refuerzo L3 si datos sensibles) | Datos no regenerables en SQL Server. | La misma evidencia de `PG-06` adaptada a SQL Server (revisión de política, registro de restauración y prueba periódica), registrada una sola vez. | La de `PG-06`/L2-07. | L2-07, L3-05, PG-06 |
| **SQL-05** | **Concreción T-SQL de `PG-08`/L3-05/L3-04 (no obligación independiente):** migraciones probadas en entorno de pruebas, plan de rollback/forward-fix, revisión de rendimiento/índices en consultas críticas y permisos auditados. | L3 | SQL Server en producción L3. | La misma evidencia de `PG-08` adaptada a SQL Server (revisión de migraciones, pruebas en preproducción, plan de rollback, auditoría de permisos), registrada una sola vez. | La de `PG-08`/L3-05/L3-04. | L3-05, L3-04, PG-08 |

Las obligaciones relacionales compartidas (`PG-01` migraciones versionadas, `PG-02` parametrización, `PG-03` errores/transacciones, `PG-04` permisos, `PG-05` objetos, `PG-06` backups, `PG-07` datos personales, `PG-08` despliegue L3) aplican a SQL Server por referencia a `profiles/postgresql.md`, adaptando las herramientas al motor. Las exenciones siguen [core/maturity-model.md](../core/maturity-model.md) §8; «no aplica» no es exención.

## 3. Herramientas recomendadas (ejemplos, no obligación)

`sqlcmd`/`Invoke-Sqlcmd`, Flyway/Liquibase/migraciones del framework o scripts numerados, SSMS/Azure Data Studio/VS Code, `sqlfluff` con dialecto T-SQL si se adapta, herramientas de backup/restore del motor y escáner de vulnerabilidades si aplica.

## 4. Validaciones y documentación necesaria

- Documentar motor/versión, esquema, migraciones, usuario de aplicación y configuración en README/docs.
- Revisión de scripts SQL y ejecución de migraciones en entorno limpio.
- Prueba de restauración de backup cuando aplique (L2+; misma evidencia que `PG-06`, sin duplicar registro).
- Documentar permisos y datos sensibles en L2/L3.

## 5. Trazabilidad

| Objeto | Fuente / relación |
|---|---|
| Perfil y reglas `SQL-01`…`SQL-05` | Ver `decisions/traceability.md`; MVP-09; DR-07; R-03 |
| Obligaciones relacionales compartidas | `PG-01`…`PG-08` en `profiles/postgresql.md`; `SQL-01`…`SQL-05` son concreciones dialectales de `PG-02`/`PG-03`/`PG-04`/`PG-06`/`PG-08`, sin obligación ni evidencia independiente |
| CORE y niveles | `core/core-rules.md`; `core/maturity-model.md` §6 |
| Necesidades y evidencia existentes | `decisions/traceability.md`: N-01, N-07, N-12, N-16; N-16 sin evidencia directa en proyectos reales (declarado) |
| Validación | `validation/checklist.md` (MVP-11) |
| Perfiles relacionados | `profiles/postgresql.md` (obligaciones compartidas), `profiles/python.md` |

**Límites:** perfil secundario para proyectos que ya usan SQL Server/T-SQL; no es preferente para proyectos personales nuevos. Sin evidencia directa en proyectos reales (N-16); se validará en pilotos. No duplica reglas `PG-*` ni crea perfil relacional alternativo.
