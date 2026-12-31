# Adaptador OpenCode

**Estado:** adaptador específico de agente, Experimental, vigente desde la 0.2.0; **no crea obligaciones nuevas ni reglas propias**. OpenCode es un consumidor sustituible, no un requisito del estándar. Las obligaciones aplicables son las de [core/core-rules.md](../core/core-rules.md), [core/maturity-model.md](../core/maturity-model.md) y los perfiles adoptados; el contrato común portable está en [guides/contrato-de-agentes.md](contrato-de-agentes.md).
**Madurez:** **Experimental.** Revisión documental (2026-12-26) y prueba parcial de rutas (2026-12-29, OpenCode v2.5.1 en `HOME` temporal; ver [opencode-standard-project-skills.md](opencode-standard-project-skills.md) §7), con descubrimiento de skills en vivo **sin confirmar** y sin prueba registrada de intervención completa validada en el entorno real. Limitaciones verificadas: ejecuta con permisos del usuario del host, la inspección de comandos es orientativa, no tiene barrera técnica propia frente a lo que el entorno permite y la portabilidad a otra herramienta no está demostrada.
**Alcance:** proyectos que usan agentes con OpenCode; referencia práctica de permisos por nivel. No modifica configuraciones globales de OpenCode ni otros proyectos.
**Relación:** contrato común [guides/contrato-de-agentes.md](contrato-de-agentes.md); contrato portable del proyecto [templates/AGENTS.md](../templates/AGENTS.md); arquitectura portable de Skills y guía [guides/skills.md](skills.md); plantilla [templates/SKILL.md](../templates/SKILL.md); Skill de ejemplo [skills/project-documentation-audit/SKILL.md](../skills/project-documentation-audit/SKILL.md); skills del estándar [standard-project-init](../skills/standard-project-init/SKILL.md) y [standard-project-adopt](../skills/standard-project-adopt/SKILL.md), con guía específica en [opencode-standard-project-skills.md](opencode-standard-project-skills.md).
**Documentación oficial de referencia:** `https://opencode.ai/docs/rules`, `https://opencode.ai/docs/skills`, `https://opencode.ai/docs/permissions` y `https://opencode.ai/docs/config`. Consulta la versión instalada: la interfaz y los nombres de configuración de OpenCode pueden cambiar entre versiones.

> **Portabilidad pendiente (I-2/R-5):** esta guía documenta cómo aplicar el contrato portable en OpenCode; no demuestra portabilidad real a otra herramienta. La prueba comparativa con una segunda herramienta queda pendiente de fases posteriores.
>
> **Alcance de esta guía:** resume prácticas propias de adaptación. No reproduce la documentación de OpenCode ni sus ejemplos de configuración; para el detalle de opciones, acciones y formato vigentes, consulta siempre la documentación oficial de la versión instalada.

---

## 1. Separación entre contenido portable y particularidades de OpenCode

| Capa | Contenido | Dónde vive | ¿Portable? |
|---|---|---|---|
| **Contrato del proyecto** | Propósito, comandos, convenciones, límites, seguridad, enlaces. | `AGENTS.md` raíz (subdirectorios solo si hay instrucciones locales). | Sí. |
| **Procedimientos** | Skills en `skills/<skill-id>/SKILL.md` con archivos de apoyo relativos. | `skills/` del proyecto o del estándar. | Sí (`SKILL.md` + frontmatter `name`/`description`). |
| **Conocimiento del proyecto** | README, `docs/`, ADR, estado. | `README.md`, `docs/`. | Sí. |
| **Descubrimiento y permisos** | Configuración local de OpenCode: fuentes de Skills, permisos y ajustes de la herramienta. | Configuración local del proyecto o global personal. | No; es adaptador. No copiar estas particularidades al contenido portable. |

**Regla de oro:** lo portable no menciona OpenCode; lo específico de OpenCode vive en esta guía o en la configuración de la herramienta, no dentro de `AGENTS.md` ni de `SKILL.md` portables.

---

## 2. `AGENTS.md` en OpenCode

- **Descubrimiento:** OpenCode combina el `AGENTS.md` global y los `AGENTS.md` del proyecto y sus subdirectorios sin resolver conflictos; mantén consistencia y evita instrucciones contradictorias. Consulta la documentación oficial de reglas para el comportamiento de tu versión.
- **Fuente portable:** el `AGENTS.md` del proyecto raíz se versiona en Git; la configuración global es personal y no se versiona en el proyecto.
- **Subdirectorios:** usar `AGENTS.md` en subdirectorios solo cuando haya instrucciones realmente locales (L3/monorepo); evitar duplicar información.
- **No es barrera de seguridad:** `AGENTS.md` es declarativo; los permisos efectivos se configuran en la herramienta y el entorno.

---

## 3. Descubrimiento y utilización de Skills en OpenCode

### 3.1 Contenido portable frente a descubrimiento

La Skill portable adoptada por el estándar vive en:

```text
skills/<skill-id>/SKILL.md
```

OpenCode descubre Skills desde fuentes del proyecto o globales y desde fuentes declaradas en la configuración. Para usar la carpeta portable `skills/` sin duplicar contenido, declárala como fuente en la configuración **del proyecto** (no global); el nombre y el formato exactos de esa declaración corresponden a la documentación oficial de configuración y skills de tu versión. Alternativamente, copiar el directorio de la Skill a la ubicación de Skills del proyecto que use la herramienta; si se copia, mantener una sola fuente y no editar ambas versiones.

Las rutas de descubrimiento y los campos específicos de proveedor son adaptadores: no deben trasladarse a `AGENTS.md` ni a `SKILL.md` portables.

### 3.2 Reglas de descubrimiento e invocación

- **ID de la Skill:** es el nombre del directorio (o del archivo), exacto y sensible a mayúsculas. Usar kebab-case en minúsculas: `project-documentation-audit`.
- **Frontmatter:** usar en `name` el mismo identificador kebab-case de la carpeta y dejar el nombre legible en el H1. `description` es lo que permite que el modelo descubra y cargue la Skill; sin `description` no se anuncia. Comprueba en la documentación oficial el comportamiento de tu versión.
- **Archivos de apoyo:** las rutas dentro de la Skill son relativas al directorio que contiene `SKILL.md`; los archivos de apoyo no se cargan solos.
- **Precedencia:** si dos fuentes definen el mismo ID, prevalece la fuente de mayor prioridad. Evitar IDs duplicados salvo sobrescritura intencionada.
- **Skills de terceros o MCP:** son contenido no confiable hasta revisión; revisar y fijar versión antes de cargar. Una Skill cargada no amplía los permisos de herramientas.

### 3.3 Ejemplo con la Skill de referencia

1. En un proyecto con `skills/project-documentation-audit/SKILL.md`, declarar la carpeta `skills/` como fuente en la configuración del proyecto (consulta la documentación oficial de skills y configuración de tu versión) o copiar la Skill a la ubicación local que use la herramienta.
2. OpenCode la anuncia por su descripción; el agente la carga usando el ID `project-documentation-audit`, o la persona puede invocarla explícitamente según la interfaz de su versión.
3. Para garantizar solo lectura, no basta la declaración de la Skill: aplicar permisos restrictivos en la configuración (ver §4); por ejemplo, un agente de auditoría sin edición, shell ni red.

---

## 4. Permisos y controles por nivel en OpenCode

La configuración de permisos de OpenCode es específica de cada versión y depende de acciones, recursos y efectos propios de la herramienta. Por eso esta guía **no copia ejemplos de configuración**: consulta la documentación oficial de permisos y configuración de tu versión y aplica la política del nivel.

### 4.1 Criterios de configuración

- La configuración de permisos es el control efectivo; `AGENTS.md` y las Skills son declarativos.
- Mantén los secretos fuera del alcance del agente: denegar la lectura de `.env` y archivos equivalentes, permitir solo ejemplos sin valores reales como `.env.example`.
- Limita el acceso fuera del directorio de trabajo del proyecto y las acciones de red según el nivel.
- Revisa que la herramienta aplique realmente los permisos configurados (no asumas que un patrón de texto cubre todas las formas de un comando).
- Consulta la documentación oficial para la sintaxis, el orden de precedencia de reglas y las acciones disponibles en tu versión.

### 4.2 L1 — Básico

Política: leer y proponer libre; escribir o ejecutar requiere confirmación; red e instalación requieren confirmación; acciones destructivas siempre preguntan; `AGENTS.md` recomendado, no obligatorio. Configura la herramienta para reforzar la confirmación en escritura, ejecución y red, y para no exponer secretos.

Para una auditoría de solo lectura en L1, restringe la configuración a lectura y deniega edición, ejecución de shell, acceso a red y escritura.

### 4.3 L2 — Estándar

Política: editar y ejecutar en local dentro del alcance autorizado; preguntar antes de red, instalar dependencias, borrar archivos, hacer push y merge; `AGENTS.md` obligatorio con agentes. Los patrones de instalación y red son ejemplos: amplíalos según las herramientas reales del proyecto y limita el acceso fuera del workspace.

> **Límite de los patrones de ejecución:** OpenCode ejecuta los comandos con los permisos del usuario del host y la inspección de comandos es orientativa; una lista de patrones de confirmación no cubre todas las formas de acceder a red, instalar o borrar. Para acercarse a las restricciones de L2, ajusta la configuración a las herramientas reales y, si no se pueden acotar con fiabilidad, aplica la opción más restrictiva o usa un entorno sin red/sandbox. La configuración no sustituye la revisión humana ni la política del proyecto.

### 4.4 L3 — Avanzado

Política: **sandbox/entorno aislado** (la configuración de permisos no crea el sandbox por sí sola; dispón de un entorno contenedor, máquina aislada o equivalente), sin credenciales de producción, red y servicios externos según la política del entorno con aprobación para acciones externas, instalación/cambios de entorno con confirmación, acciones destructivas con confirmación humana y auditoría, auditoría de acciones relevantes y aprobación humana para merge y despliegue.

Controles complementarios obligatorios en L3 (no se logran solo con configuración de permisos): sandbox/entorno aislado, ausencia de credenciales de producción en el entorno del agente, auditoría/registro de acciones relevantes sin datos sensibles y aprobación humana registrada para merge y despliegue (`CORE-09`, `L3-07`). Las aprobaciones de la herramienta no sustituyen el registro de aprobación exigido por el proyecto. Si el despliegue se ejecuta mediante un comando concreto, añade una regla de confirmación o denegación para ese comando y no expongas credenciales de producción en el entorno.

### 4.5 Remisión a la matriz canónica

La matriz canónica de autonomía por nivel —capacidades ordinarias L1/L2/L3 y capacidades sensibles constantes con aprobación humana— vive en [guides/contrato-de-agentes.md](contrato-de-agentes.md) §4. Esta guía no la duplica. Para OpenCode aplican estas particularidades de adaptador:

- La configuración de permisos es el control efectivo y depende de la versión; `AGENTS.md` y las Skills son declarativos.
- La política por nivel se aplica en §4.2–§4.4; si una restricción no se puede acotar con fiabilidad, se usa la opción más restrictiva o un sandbox.
- `AGENTS.md` es recomendado en L1 y obligatorio en L2/L3 cuando se usan agentes.
- Las aprobaciones de la herramienta no sustituyen el registro de aprobación exigido por el proyecto (`CORE-09`).
- Ante duda prevalece la regla aplicable más exigente ([core/README.md](../core/README.md) §3.2).

---

## 5. Uso de la Skill de ejemplo en OpenCode

- **Sin duplicación:** declarar la carpeta `skills/` como fuente en la configuración del proyecto y mantener la Skill en `skills/project-documentation-audit/SKILL.md`; consulta la documentación oficial de skills y configuración de tu versión.
- **Solo lectura reforzada:** además de la declaración de permisos de la Skill, configura la herramienta; por ejemplo, un agente dedicado de auditoría con lectura permitida y edición, shell, red y acceso fuera del workspace denegados. Adapta los nombres de acciones a tu versión según la documentación oficial.
- **Salida:** la Skill devuelve el informe en la respuesta; no escribe archivos. Si se necesita guardar el informe, debe hacerlo una persona o una acción autorizada fuera de la Skill.
- **Operaciones fuera de alcance:** ejecutar comandos, acceder a red, operar Git o modificar archivos debe denegarse o quedar fuera de la Skill y solicitar intervención humana.

---

## 6. Verificación práctica de la adaptación

Comprobar en una copia o proyecto de prueba, sin modificar configuración global:

1. `AGENTS.md` del proyecto se carga al iniciar sesión en ese proyecto; no hay contradicciones con el global.
2. La Skill aparece anunciada por su ID y descripción; su ID coincide con el directorio de la Skill.
3. Cargar la Skill con el ID exacto funciona y no carga archivos de apoyo no solicitados.
4. Los permisos permitidos, con confirmación y denegados producen el efecto esperado (por ejemplo, `.env` denegado, edición con confirmación en L1, acceso fuera del workspace con confirmación).
5. La configuración de L1/L2/L3 es coherente con la matriz de §4.5 y no amplía ni rebaja restricciones.
6. No se ha modificado configuración global (`~/.config/opencode`) ni otros proyectos.

**Resultado de la comprobación de esta v0.1 (2026-12-26):** se revisaron la sintaxis de los ejemplos de configuración entonces incluidos, la coherencia interna de permisos L1/L2/L3 y el contraste con la documentación pública de OpenCode. No se ejecutó una prueba en vivo de descubrimiento/carga de la Skill en OpenCode CLI/TUI con configuración de proyecto ni una prueba de portabilidad con una segunda herramienta; queda pendiente un smoke test en proyecto de prueba o piloto (O-17). Con la revisión editorial posterior, esta guía dejó de incluir ejemplos de configuración copiados; la comprobación de compatibilidad sigue pendiente y no se declara validada dinámicamente.

---

## 7. Trazabilidad

| Bloque | CORE / nivel | Decisiones | Necesidades |
|---|---|---|---|
| Separación portable/adaptador y `AGENTS.md` (§1–§2) | `core/documentation-system.md` §15; CORE-10; L2-08; L3-07 | I-1, I-2, I-6, I-7 | N-14, N-09 |
| Descubrimiento de Skills (§3) | `core/documentation-system.md` §15; formato abierto `SKILL.md`; `guides/skills.md` | I-4, I-2 | N-14 |
| Permisos por nivel y seguridad (§4) | CORE-03, CORE-09, CORE-10; L2-08, L3-07; `templates/AGENTS.md`; matriz canónica en `guides/contrato-de-agentes.md` §4 | I-1, I-2, I-7; R-5; ADR-0012 | N-09, N-10, N-14 |
| Skill de ejemplo y verificación (§5–§6) | `skills/project-documentation-audit/SKILL.md` | I-4 | N-14 |

**Nota de trazabilidad:** OpenCode no es dependencia del estándar (I-2); la portabilidad real queda pendiente de prueba comparativa (I-2/R-5). No se inventan necesidades ni decisiones; la incorporación de Skills funcionales en MVP-08 responde al encargo del propietario y se registra como observación en el registro de construcción del estándar.
