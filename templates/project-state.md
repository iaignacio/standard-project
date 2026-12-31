<!--
Plantilla de registro de nivel/estado/exenciones — MVP-05 (v0.1)
Plantilla de apoyo: no crea obligaciones nuevas. Las obligaciones proceden de CORE y del nivel aplicable; fuentes: core/maturity-model.md §8–§9; C-3; C-5/DR-05; L2-03; L2-09; L3-01.

Cómo usarla:
1. Elige UN solo bloque según el nivel del componente; no mantengas dos registros con datos contradictorios.
   - L1: copia el bloque L1 en la sección «Nivel y estado» del README.md. No crees docs/state.md.
   - L2/L3: copia el bloque L2/L3 como docs/state.md o como registro equivalente único y localizable cuando no haya repositorio. El README o la entrada enlaza este registro y no copia la tabla.
2. Sustituye los marcadores <...> por información real. Marca «ninguna» o «no aplica» cuando corresponda; no dejes valores ficticios.
3. Respeta las marcas:
   - [Obligatorio] exigido por una regla aplicable del nivel.
   - [Recomendado] práctica sugerida que no obliga.
   - [Opcional] elimínalo si no aplica.
4. En L1 la clasificación de las ocho dimensiones es recomendada y el registro de exenciones es obligatorio cuando existen exenciones. No añadas obligaciones documentales adicionales para L1.
5. En L2/L3 el registro de clasificación contiene los campos de core/maturity-model.md §9; las exenciones, los campos de §8. Si no hay exenciones, indica «ninguna».
6. No repitas aquí el historial de versiones del CHANGELOG ni contenido cuya fuente sea el README, la arquitectura o un ADR; enlázalos.
7. Elimina este comentario y las notas de uso al copiar la plantilla.
-->

# <Nombre del proyecto / componente> — Registro de nivel y estado

## Bloque L1 — sección «Nivel y estado» del README

<!-- Usar solo en L1. La clasificación de las ocho dimensiones es recomendada; el registro de exenciones es obligatorio cuando existen exenciones. -->

- **Fecha:** <YYYY-MM-DD> [Recomendado]
- **Versión del estándar aplicada:** <standard-project vX.Y.Z> [Recomendado]
- **Clasificación de las ocho dimensiones y nivel:** [Recomendado]
  - Criticidad / impacto del fallo: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Datos y persistencia: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Exposición: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Integraciones: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Impacto si se compromete la seguridad: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Requisitos operativos: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Mantenimiento previsto: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Superficie de IA: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Nivel base y refuerzos: <L1|L2|L3; refuerzos por área si existen>
- **Dominios orientativos y contexto Cliente (si existe):** <opcional; no añade obligaciones>
- **Tecnologías activadas (perfiles adoptados):** <lista de perfiles opt-in o «ninguno»> [Recomendado]
- **Exenciones:** <«ninguna» o registro de exenciones de la sección siguiente> [Obligatorio cuando existen exenciones — C-3]
- **Próximo paso:** <siguiente acción o decisión> [Recomendado]

## Bloque L2/L3 — docs/state.md

<!-- En L2/L3 este bloque es la fuente única: docs/state.md o registro equivalente único y localizable. Enlaza desde la entrada o README y no dupliques la tabla. -->

### Identificación y clasificación [Obligatorio en L2/L3 — core/maturity-model.md §9]

- **Proyecto / componente:** <identificador y ruta o servicio>
- **Fecha y versión del estándar:** <YYYY-MM-DD; standard-project vX.Y.Z>
- **Dimensiones y justificación:** [Recomendado añadir frase breve por dimensión media/alta]
  - Criticidad / impacto del fallo: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Datos y persistencia: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Exposición: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Integraciones: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Impacto si se compromete la seguridad: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Requisitos operativos: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Mantenimiento previsto: <bajo|medio|alto> — <justificación breve si es medio/alto>
  - Superficie de IA: <bajo|medio|alto> — <justificación breve si es medio/alto>
- **Nivel base y refuerzos:** <L1|L2|L3; refuerzos por área si existen>
- **Nivel exigido por clasificación:** <L1|L2|L3 según las ocho dimensiones> [Recomendado]
- **Nivel objetivo elegido:** <nivel que el propietario se propone cumplir, si difiere del exigido> [Recomendado]
- **Estado de cumplimiento:** <cumple | no cumple, deuda listada | cumple con exenciones registradas; declarar un nivel exige evidencia por requisito> [Recomendado]
- **Dominios orientativos y contexto Cliente (si existe):** <opcional; no añade obligaciones>
- **Tecnologías activadas (perfiles adoptados):** <perfil y fecha de adopción registrada, o «ninguno»; usar una tecnología solo lo convierte en candidato>

### Estado actual [Obligatorio en L2/L3 — L2-09]

- **Estado actual:** <estable | en pausa | en ronda/cambio | otro: describir>
- **En curso:** <qué se está haciendo ahora>
- **Pendientes / decisiones pendientes:** <lista breve; quién o qué aspecto decide si está pendiente de decisión>
- **Deuda técnica (si existe):** <lista breve con impacto, responsable y siguiente paso; su registro no equivale a cumplimiento ni sustituye una exención — L2-03; core/maturity-model.md §10>
- **Último cierre:** <fecha y resultado breve>
- **Próximo paso:** <siguiente acción>
- **Última revisión:** <YYYY-MM-DD>
- **Última validación:** <YYYY-MM-DD; resultado global y enlace al informe/checklist si existe>

### Exenciones activas [Obligatorio registrar cuando existen exenciones — C-3; core/maturity-model.md §8]

<!-- Si no existen exenciones, escribe «Ninguna». Conserva solo las columnas aplicables al contexto del proyecto. -->

| ID | Regla | Motivo | Alcance | Alternativa / mitigación | Fecha y revisión | Aprobador | Revisión técnica (proyectos con equipo) | Campos L3 unipersonal (riesgo, evidencias, declaración de autocontrol reforzado) |
|---|---|---|---|---|---|---|---|---|
| <EX-NNN> | <CORE-NN / L2-NN / L3-NN / PERFIL-NN> | <justificación concreta> | <componente, archivo, entorno o periodo> | <qué se hace en su lugar> | <fecha de concesión YYYY-MM-DD; próxima revisión YYYY-MM-DD> | <autor en L1/L2 personal; owner en proyectos con equipo y en L3 unipersonal> | <persona designada, resultado y fecha; no sustituye la aprobación del owner> | <riesgo asociado, evidencias de comprobaciones y declaración expresa de aprobación unipersonal con autocontrol reforzado, no revisión independiente> |

<!-- Recuerda: una exención solo aplica a una regla obligatoria concreta; «no aplica» no es una exención. En L3 unipersonal se registran todos los campos adicionales de core/maturity-model.md §8. -->
