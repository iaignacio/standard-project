# Perfil PostgreSQL (`PG`) — perfil relacional preferente

**Estado:** perfil normativo **opt-in** vigente (0.2.0). Usar persistencia relacional lo convierte en candidato; obliga solo si el propietario lo adopta y la adopción queda registrada con fecha en el registro de estado. PostgreSQL es el perfil **preferente** para proyectos personales nuevos. MariaDB y MySQL son alternativas válidas y extensiones compatibles de este mismo perfil.
**Materializado en:** MVP-09 (2026-12-26).
**Procedencia:** ver [decisions/provenance.md](../decisions/provenance.md); decisiones DR-07, R-03 y G-4; CORE y modelo de madurez en [core/core-rules.md](../core/core-rules.md) y [core/maturity-model.md](../core/maturity-model.md).

---

## 1. Identidad y alcance

| Campo | Contenido |
|---|---|
| **ID / prefijo** | `PG` |
| **Objetivo** | Gestionar esquema, migraciones, consultas, permisos y recuperación de bases de datos relacionales de forma versionada, segura, parametrizada y recuperable, con PostgreSQL como implementación preferente. |
| **Alcance** | Proyectos con persistencia relacional. PostgreSQL es el perfil preferente para proyectos personales nuevos. MariaDB y MySQL son alternativas válidas/extensiones compatibles del mismo perfil (se adaptan dialecto y herramientas y se documentan diferencias). |
| **Dependencias** | CORE y niveles; perfil Python/Docker si el acceso se hace desde ellos; documentación de datos/operación. |
| **Madurez** | L1/L2/L3 según reglas. |
| **Adopción** | Usar persistencia relacional convierte `PG` en candidato. Obliga solo cuando el propietario lo adopta y la adopción queda registrada con fecha en el registro de estado; sin adopción registrada, en auditoría se evalúa como «brechas si se adopta». |

## 2. Reglas específicas

| ID | Regla | Nivel | Alcance | Validación | Exención | CORE/nivel relacionado |
|---|---|---|---|---|---|---|
| **PG-01** | Todo cambio de esquema, vista, función, procedimiento o permiso está versionado en el repositorio como script/migración reproducible y ordenado; no hay cambios manuales en producción sin registro reproducible equivalente. | L1+ | Proyecto con esquema relacional. | Revisión de scripts/migraciones y orden; ejecución en entorno limpio cuando sea posible. | Cambios solo de datos operativos documentados; no exime el esquema. Deuda previa registrada según B-4. | CORE-08 |
| **PG-02** | Usar consultas y procedimientos parametrizados; no concatenar entradas no confiables en SQL dinámico. Si el SQL dinámico es imprescindible, usar parámetros y validar identificadores con allowlist. | L1+ | Código/SQL que recibe datos. | Revisión estática de SQL/código; pruebas de entradas maliciosas; linter/SAST si existe. | La de CORE-07: nunca se exime la validación en el límite de confianza. | CORE-07 |
| **PG-03** | Errores y transacciones: devolver errores claros sin filtrar detalles internos al usuario; usar transacciones en operaciones multi-paso y manejo de errores consistente; no ocultar fallos. | L1+ | Operaciones de escritura o multi-paso. | Revisión de procedimientos/consultas y pruebas de error/rollback. | No aplica a consultas de solo lectura atómicas sin estado que proteger. | CORE-07 |
| **PG-04** | Credenciales y configuración fuera de scripts versionados; usuarios de aplicación con mínimo privilegio (no superusuario `postgres` ni permisos de administrador); permisos limitados a esquema/objetos necesarios; secretos fuera de logs. | L1+ | Configuración y roles de base de datos. | Revisión de scripts de permisos/configuración; escaneo de secretos; prueba de conexión con usuario de aplicación. | La de CORE-03/CORE-07: no se eximen secretos fuera del repo ni mínimo privilegio básico. | CORE-03, CORE-07 |
| **PG-05** | Objetos con nombres claros, comentarios solo para el «por qué»/invariantes y sin lógica de negocio duplicada innecesariamente entre SQL y aplicación. | L1+ | Esquema y objetos de base de datos. | Revisión de objetos y documentación. | Esquema heredado con deuda registrada (B-4); no exime nuevos objetos. | CORE-01 |
| **PG-06** | Concreta L2-07/L3-05 para bases de datos con datos no regenerables: política de backup, copia fuera del host cuando aplique, prueba de restauración registrada y procedimiento documentado. | L2+ (refuerzo L3 si datos sensibles) | Datos no regenerables. | Revisión de política, registro de restauración y prueba periódica. | La de L2-07: datos 100% regenerables declarados; no se exime backup si hay datos no regenerables. | L2-07, L3-05 |
| **PG-07** | Concreta L2-06/L3-06/G-4 para tablas con datos personales/sensibles: minimización, permisos limitados, retención documentada y no copiar datos reales a desarrollo/pruebas sin anonimizar. | L2+ (L3 si sensibles/escala) | Tablas con datos personales/sensibles. | Revisión de tablas, permisos, retención y uso en pruebas. | Si no hay datos personales/sensibles, no aplica; si los hay, no se exonera minimización ni control de acceso. | G-4, L2-06, L3-06 |
| **PG-08** | Para despliegues L3: scripts de migración probados en entorno de pruebas, plan de rollback/forward-fix, revisión de rendimiento/índices en consultas críticas y permisos auditados. | L3 | Base de datos en producción L3. | Revisión de migraciones, pruebas en preproducción, plan de rollback, auditoría de permisos. | La de L3-05/L3-04 si no hay entorno de preproducción: adaptar con copia aislada y justificar. | L3-05, L3-04 |

Las exenciones siguen [core/maturity-model.md](../core/maturity-model.md) §8; «no aplica» no es exención.

## 3. Compatibilidad con MariaDB y MySQL

MariaDB y MySQL son alternativas válidas y **extensiones compatibles** de este perfil: el proyecto adopta `PG-01`…`PG-08` adaptando dialecto SQL, usuarios/roles, herramientas de migración y backup/restauración (por ejemplo `mysqldump`/`mariadb-dump` y restauración probada), y documenta las diferencias en README/docs. No se crea un perfil separado en v0.1; si los pilotos muestran necesidades propias repetidas, se evaluará como perfil/extensión versionada.

## 4. Herramientas recomendadas (ejemplos, no obligación)

`psql`, `pg_dump`/`pg_restore`, `pg_basebackup`/PITR; herramienta de migraciones del ecosistema (Flyway, Liquibase, Alembic, migraciones del framework o scripts numerados); `pgAdmin`/DBeaver/VS Code; `sqlfluff` u otra herramienta de lint SQL si se adapta al dialecto; herramientas de backup/restore y de escaneo de vulnerabilidades del motor. Para MariaDB/MySQL, las equivalentes del motor.

## 5. Validaciones y documentación necesaria

- Documentar motor/versión, esquema, migraciones, usuario de aplicación y configuración en README/docs.
- Revisión de scripts/migraciones y ejecución en entorno limpio.
- Prueba de restauración de backup cuando aplique (L2+).
- Documentar permisos, retención y datos sensibles en L2/L3, y las diferencias de dialecto si se usa MariaDB/MySQL.

## 6. Trazabilidad

| Objeto | Fuente / relación |
|---|---|
| Perfil y reglas `PG-01`…`PG-08` | Ver `decisions/traceability.md`; MVP-09; DR-07; R-03 |
| CORE y niveles | `core/core-rules.md`; `core/maturity-model.md` §6 |
| Necesidades y evidencia existentes | `decisions/traceability.md`: N-01, N-07, N-12, N-16; N-16 sin evidencia directa en proyectos reales (declarado) y sin necesidad específica para cada regla; N-01 (`PG-04`), N-07 (`PG-02`…`PG-04`), N-12 (`PG-06`) y N-16 (persistencia relacional, `PG-01`…`PG-08`) |
| Validación | `validation/checklist.md` (MVP-11) |
| Perfiles relacionados | `profiles/python.md`, `profiles/docker.md`, `profiles/sql-server.md` (solo si se adoptan); `SQL-04`/`SQL-05` son concreciones T-SQL de `PG-06`/`PG-08`, sin obligación ni evidencia independiente |

**Límites:** no hay evidencia directa de un proyecto PostgreSQL en el material de referencia; el perfil se basa en requisitos del propietario y prácticas generales (N-16) y se validará en pilotos. No se crea perfil separado para MariaDB/MySQL en v0.1.
