# Informe y priorización de normalización

Referencia de `standard-project-adopt`. Esta Skill propone; no ejecuta la normalización. No crea obligaciones ni identificadores.

## 1. Formato del informe

~~~markdown
# Auditoría de adopción: <proyecto>

- **Fecha:** …
- **Alcance:** …
- **Versión del estándar:** standard-project vX.Y.Z (commit o etiqueta de la copia localizada)
- **Línea base del proyecto:** commit/hash auditado, o descripción verificable del soporte sin Git
- **Nivel exigido por clasificación:** …
- **Nivel objetivo elegido por el propietario:** …
- **Estado de cumplimiento:** cumple / no cumple, deuda listada / cumple con exenciones registradas
- **Naturaleza y dominio orientativo:** …
- **Contexto `Cliente`:** … / no aplica
- **Resultado breve:** …
- **Modo:** solo lectura; no se modificó el proyecto

## Inventario

- Trabajo vivo y propósito: …
- Componentes y estructura: …
- Documentación, materiales y estado: …
- Dependencias, servicios o personas externas: …
- Dependencias técnicas y perfiles candidatos, solo si existen: …
- Control de versiones, solo si existe: …

## Hechos, supuestos y pendientes

- Hechos: …
- Supuestos: …
- Sospechas: …
- Pendientes de evidencia: …

## Clasificación por componente

| Componente | D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 | Nivel exigido | Justificación de medias/altas |
|---|---|---|---|---|---|---|---|---|---|---|
| … | bajo/medio/alto | … | … | … | … | … | … | … | L1/L2/L3 | … |

Registrar las ocho dimensiones por componente, incluidas las bajas. Separar el estado actual del futuro previsto: un despliegue planeado se anota como disparador futuro, no se mezcla en la clasificación de hoy.

## Evaluación

| Requisito | Estado | Evidencia o motivo | Brecha resultante |
|---|---|---|---|
| CORE-01 | … | … | … |

Una fila por requisito aplicable, sin agrupar reglas en tablas resumen. Los estados son los de `validation/checklist.md`; no se redefine su vocabulario. «Cumple» exige evidencia citada; sin evidencia, el estado es `Pendiente de evidencia`. Las reglas de perfiles candidatos sin adopción registrada se evalúan en tabla separada como «brechas si se adopta».

## Hallazgos clasificados

| Hallazgo | Clasificación | Evidencia | Riesgo o beneficio | Reversibilidad |
|---|---|---|---|---|
| … | Conservar/Actualizar/Añadir/Consolidar/Deprecar/Investigar/No tocar | … | … | … |

## Brechas priorizadas

### Prioridad 0. Seguridad y pérdida de datos
- …

### Prioridad 1. Retomabilidad y entrada veraz
- …

### Prioridad 2. Reglas aplicables al nivel efectivo
- …

### Prioridad 3. Mejora proporcional
- …

### Prioridad 4. Orden estructural opcional
- …

## Deuda y exenciones candidatas

- Deuda que no conviene tocar todavía: …
- Exenciones candidatas, pendientes de aprobación: …

## Propuesta de tandas

### Tanda 1. <objetivo>
- Riesgo que reduce: …
- Alcance: …
- Exclusiones: …
- Checkpoint previo: …
- Validación: …
- Criterio de éxito: …
- Vuelta atrás: …
- Deuda restante: …

## Decisiones para el propietario

Registrar cada decisión con la respuesta dada o «sin responder»: adopción de perfiles candidatos, nivel objetivo, exposición real de lo desplegado, datos personales, qué no se toca y horizonte de mantenimiento.

- …

## Limitaciones

- …

## Confirmación de solo lectura

Comprobaciones ejecutadas: …
No se modificaron archivos, estado, historial ni servicios externos.
~~~

## 2. Taxonomía de hallazgos

Clasificar cada hallazgo antes de ordenar tandas:

| Clasificación | Cuándo usarla |
|---|---|
| **Conservar** | Funciona, es útil y se mantiene tal cual. |
| **Actualizar** | Existe y aporta valor, pero está desfasado o incompleto. |
| **Añadir** | Falta algo cuya ausencia tiene un disparador real. |
| **Consolidar** | Hay duplicación o contradicción que conviene unificar. |
| **Deprecar** | Deja de tener valor o es sustituido; conservar trazabilidad si aplica. |
| **Investigar** | Falta evidencia para decidir; se propone una comprobación acotada. |
| **No tocar** | Fuera de alcance o deliberadamente intacto. |

Por cada intervención que se proponga, registrar: problema que resuelve, disparador, beneficio esperado, riesgo de intervención, dependencias, reversibilidad y evidencia disponible. Distinguir lo útil de lo innecesario y de lo desconocido. No proponer cambios estéticos ni reorganizaciones sin disparador. No declarar obsoleto un elemento útil solo porque no sigue la estructura del estándar.

## 3. Priorización

### Prioridad 0. Seguridad y pérdida de datos

- Secretos expuestos: recomendar rotar o invalidar primero; limpieza o reescritura de historial después y con autorización separada.
- Trabajo relevante sin respaldo o solo en una copia vulnerable.
- Datos o materiales no regenerables sin respaldo o recuperación probada.
- Permisos peligrosos de personas o agentes, o acceso indebido a producción.
- Material de terceros sin permiso o con riesgo de confidencialidad.

No ejecutar estas correcciones durante la auditoría.

### Prioridad 1. Retomabilidad y entrada veraz

- Entrada del proyecto veraz: qué es, dónde está el trabajo vivo, cómo se usa o comprueba.
- Estado único con nivel, deuda y próximo paso en el soporte y nivel que corresponda.
- Organización mínima que permita encontrar y retomar lo esencial, sin imponer estructura.
- Decisión de uso, licencia o propiedad cuando aplique.
- `AGENTS.md` o instrucciones equivalentes si se usan agentes.
- Enlaces o referencias rotas que impidan retomar.

Objetivo: que el propietario pueda volver meses después y saber qué es, cómo se usa, cómo se comprueba y qué sigue. No sustituir contenido válido por una plantilla.

### Prioridad 2. Reglas aplicables al nivel efectivo

- Reglas CORE cuyo disparador concurra y no estén satisfechas o evidenciadas.
- Requisitos del nivel efectivo aplicables al componente y su parte correspondiente.
- Reglas de perfiles adoptados, solo si la tecnología se usa.
- Controles de seguridad, respaldo, validación o continuidad que exija el modelo.

Si una regla no aplica, registrarlo como `No aplica` con motivo; no inventar una brecha.

### Prioridad 3. Mejora proporcional

- Documentación o guías que reduzcan fricción real de uso o retomada.
- Comprobaciones o puertas de calidad proporcionadas al nivel.
- Arquitectura, decisiones o ADR solo cuando aporten y el nivel lo justifique.
- Operación, avisos, continuidad o registro de problemas según riesgo.
- Material de formación, guiones o ejercicios alineados con su uso real.

### Prioridad 4. Orden estructural opcional

- Mover, renombrar o reorganizar solo si reduce fricción real.
- Comprobar referencias, rutas, enlaces, automatizaciones y documentación afectadas.
- No mezclar reorganización grande con cambios de contenido o funcionales.
- Si el beneficio es solo estético, registrarlo como deuda opcional o descartarlo.

## 4. Diseño de tandas

Cada tanda debe poder aprobarse, rechazarse o posponerse por separado.

Incluir siempre:

- objetivo y riesgo que reduce;
- elementos o patrones acotados;
- cambios excluidos;
- checkpoint previo según soporte;
- comprobaciones de validación y si escriben;
- criterio de éxito observable;
- vuelta atrás;
- deuda que quedará;
- decisión necesaria del propietario.

Evitar tandas como «normalizar todo», «actualizar todo y reorganizar» o «dejarlo bonito».

## 5. Deuda y exenciones

- La deuda se registra con impacto, responsable y próximo paso. No equivale a cumplimiento.
- Una exención candidata no es una exención vigente hasta que el propietario la aprueba y se registra con los campos del modelo de madurez.
- `No aplica` no es exención y exige que la condición realmente no concurra.
- Si una exención se repite en varios proyectos, puede ser señal para revisar el estándar, no para multiplicar excepciones silenciosas.

## 6. Cuándo recomendar no migrar

Recomendar archivar, congelar o solo registrar estado cuando:

- el proyecto está muerto y no se prevé uso;
- el coste de normalizar supera el valor de retomarlo;
- depende de tecnología, personas o datos que ya no existen;
- la parte valiosa puede extraerse a un proyecto nuevo con menos riesgo;
- el propietario solo necesita saber qué era y por qué se abandonó.

La recomendación debe decir qué se conservaría, qué riesgo queda y qué decisión necesita el propietario.
