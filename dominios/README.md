# Dominios — taxonomía experimental

**Estado:** documento orientativo vigente desde la 0.2.0; dominios experimentales. **No crea obligaciones ni identificadores nuevos.**
**Alcance:** clasificación de proyectos personales por naturaleza del trabajo.
**Relación:** el mapa de lectura universal está en [el Núcleo Común](../core/nucleo-comun.md); las obligaciones vigentes en [CORE](../core/core-rules.md), [el modelo de madurez](../core/maturity-model.md) y, solo si se adoptan, los [perfiles tecnológicos](../profiles/). Este documento no los sustituye ni los copia.

---

## 1. Dominio, tecnología y contexto

| Concepto | Qué describe | Dónde vive |
|---|---|---|
| **Dominio** | Naturaleza del trabajo y necesidades propias de validación, materiales, sensibilidad, operación, recuperación y entrega. No lo define el lenguaje, framework o herramienta. | Fichas de este directorio. |
| **Tecnología** | Herramienta o stack que puede usarse en uno o varios dominios. Es opt-in y solo obliga si el proyecto la adopta y usa. | [`profiles/`](../profiles/) (`PY`, `DCK`, `PG`, `SQL`). |
| **Contexto transversal** | Condición que afecta a varios dominios sin ser una naturaleza de trabajo propia. | Este documento: **Cliente**. |

Un dominio no activa ninguna tecnología ni crea perfiles combinados dominio+tecnología. Una misma tecnología sirve a varios dominios y un mismo dominio puede usar tecnologías distintas o ninguna.

## 2. Estados de madurez de un dominio

No confundir con los niveles de exigencia del proyecto **L1/L2/L3** de [el modelo de madurez](../core/maturity-model.md).

| Estado | Significado | Evidencia mínima |
|---|---|---|
| **Experimental** | Ficha breve de propuesta; sin proyecto real ni piloto que valide sus necesidades. No hay perfil completo ni reglas normativas propias. | Ficha admitida y revisada documentalmente; sin evidencia empírica del dominio. |
| **Probado** | Un proyecto real o piloto controlado aplicó la ficha y dejó evidencia registrada. Permite justificar como máximo un perfil mínimo. | Proyecto/piloto, validación registrada, incidencias y resultados. |
| **Estable** | Evidencia repetida en más de un proyecto o piloto real, en contextos distintos, con validación revisada. | Historial de evidencias y revisión; sin cambios sustanciales pendientes. |
| **Deprecado** | Dominio retirado o sustituido. Conserva motivo, fecha/versión, correspondencia y trazabilidad; su ID no se reutiliza. | Registro de deprecación y alternativa. |

Una propuesta o un documento no equivalen a proyecto real, piloto ni madurez Estable. Sin proyecto real o piloto no puede existir perfil completo de dominio.

## 3. Dominios admitidos (todos experimentales)

| Dominio | Ficha | Estado | Frontera breve |
|---|---|---|---|
| **Software** | [software.md](software.md) | Experimental | Código propio o mantenido; incluye Datos/IA como especialización cuando haya código, pipeline o modelo. |
| **Web** | [web.md](web.md) | Experimental | Sitio o presencia web, incluidos CMS y constructores; con código propio comparte frente Software. |
| **Documentación y formación** | [documentacion-y-formacion.md](documentacion-y-formacion.md) | Experimental | Documentación técnica, referencia o curso; no es producción editorial genérica. |
| **Hardware y dispositivos físicos** | [hardware-y-dispositivos.md](hardware-y-dispositivos.md) | Experimental | Dispositivos, montaje, cableado y firmware; incluye lo físico irreversible. |
| **Infraestructura y automatización** | [infraestructura-y-automatizacion.md](infraestructura-y-automatizacion.md) | Experimental | Servicios, redes, cuentas, configuración y automatización lógica. |

Un proyecto puede tener varios frentes de dominio a la vez; eso no crea un perfil combinado.

## 4. Candidatos no admitidos como dominio

| Candidato | Decisión | Motivo |
|---|---|---|
| **Cliente** | Contexto transversal | No es una naturaleza técnica: modifica propiedad de datos, accesos, aceptación, entregables y restricciones contractuales en cualquier dominio. |
| **Datos o IA** | Especialización dentro de Software | Se expresa como especialización cuando existe código, pipeline o modelo; un análisis sin software propio encaja en Documentación y formación. Sin evidencia para dominio propio. |
| **Contenido** | Descartado como dominio genérico | Suele ser formato o entregable de otros dominios. La producción editorial o multimedia podría ser candidata futura solo con proyecto real o piloto. |

## 5. Relación con tecnologías y CORE-05/CORE-06

- Los perfiles `PY`, `DCK`, `PG` y `SQL` siguen en [`profiles/`](../profiles/), intactos y **opt-in**. Se activan solo si el proyecto declara que usa la tecnología en su registro canónico de estado (sección «Nivel y estado» del README en L1 o `docs/state.md` en L2/L3). Si no la usa, no aplica.
- Las fichas no imponen herramientas ni stacks por defecto y no se crean perfiles dominio+tecnología.
- `CORE-05` y `CORE-06` permanecen en [CORE](../core/core-rules.md) con alcance condicional definitivo («solo si hay código» / «lógica no trivial») y texto, ID, alcance y evidencia intactos ([ADR-0015](../decisions/0015-cierre-documental-y-candidata-0.2.0.md), que cierra el encaje provisional de [ADR-0010](../decisions/0010-dominios-tecnologias-y-encaje-core-05-06.md)). La ficha [Software](software.md) solo los enlaza.

## 6. Frontera con la Fase 4 (riesgo universal)

El modelo universal de riesgo vive en [core/maturity-model.md](../core/maturity-model.md), con las ocho dimensiones, el contexto transversal Cliente y las correcciones de umbral D3/D6 aprobadas en [ADR-0011](../decisions/0011-riesgo-universal-y-documentacion-proporcional.md). Este documento y las fichas no copian dimensiones, escalas ni ejemplos universales: las fichas solo enumeran necesidades propias del dominio que alimentan esa evaluación.

## 7. Sin plantilla de dominio

No se crea plantilla de ficha ni perfil de dominio: con cinco fichas experimentales y sin proyecto real que estabilice la estructura, sería prematura y podría interpretarse como perfil estable. Se reconsiderará cuando exista evidencia real y repetida.
