# Constitución del sistema

**Estado:** documento meta-normativo vigente desde la 0.2.0; no modifica por sí solo las obligaciones de las reglas con identificador.
**Alcance:** rige el diseño de reglas, zonas y decisiones de `standard-project`. No es una regla de proyecto ni crea obligaciones de checklist para proyectos consumidores.
**Relación:** la arquitectura de zonas y la correspondencia con las capas heredadas están en [core/README.md](README.md); el mapa de lectura está en [core/nucleo-comun.md](nucleo-comun.md).

---

## Principio

**Hazlo simple, pero no fácil.**

## Regla madre

**Poco obligatorio, todo comprobable, nada sin disparador.**

---

## Los siete invariantes

Los invariantes se numeran en el texto y no tienen identificador de regla propio.

1. **Puerta de entrada veraz.** Lo que la documentación de entrada afirma debe describir el estado real y poder comprobarse.
2. **Estado único y siguiente paso.** El estado y el siguiente paso tienen una fuente canónica clara y no se duplican con valores contradictorios.
3. **Exigencia proporcional al riesgo, no al tamaño ni a la moda.** La profundidad exigida depende del riesgo real y de lo que está en juego.
4. **Lo irreversible, caro, público, peligroso o ajeno requiere aprobación humana.** Ninguna persona, automatismo o agente lo ejecuta sin aprobación explícita registrada.
5. **Sin evidencia no se declara cumplimiento.** Un estado favorable exige evidencia verificable; la falta de evidencia no equivale a cumplimiento.
6. **Ningún agente recibe más capacidad de la necesaria.** Permisos, herramientas y contexto se limitan a lo necesario para la tarea autorizada.
7. **Ninguna regla nueva sin problema real, coste conocido y forma de retirarla.** Si no hay problema observable, coste declarado y condición de retirada o sustitución, no se convierte en obligación.

**Límite de los invariantes:** orientan y constriñen el diseño de reglas, zonas y decisiones. Por sí solos no crean obligaciones de checklist para proyectos; toda obligación operativa debe existir como regla con identificador, disparador y evidencia.

---

## Formato obligatorio de regla

Toda regla nueva o revisada se escribe con los siguientes campos mínimos:

| Campo | Contenido |
|---|---|
| **Identificador** | ID estable y no reutilizado para una obligación sustancialmente distinta. |
| **Nombre** | Título breve y descriptivo. |
| **Problema o daño que evita** | Problema real observable y consecuencia que se quiere reducir. |
| **Disparador de aplicación** | Condición observable que activa la regla. |
| **Obligación concreta** | Comportamiento o resultado exigido, verificable. |
| **Evidencia exigida** | Registro verificable de qué se comprobó, cómo, cuándo y con qué resultado. |
| **Ejemplo de incumplimiento** | Caso concreto que no satisface la obligación. |
| **Exenciones justificadas** | Vías admitidas para no aplicar la regla, con motivo, alcance, fecha y aprobación; si no existen, se indica. |
| **Coste de mantenimiento** | Esfuerzo aproximado de aplicar y comprobar la regla. |
| **Condición de retirada o sustitución** | Criterio y momento en que la regla se revisa, depreca o sustituye. |

**Condición de admisión:** una regla sin disparador de aplicación o sin comprobación observable en forma de evidencia no puede convertirse en obligación.

**Alcance de obligación:** el formato obliga a quien crea o revisa una regla, no a los proyectos consumidores por sí mismo. Las reglas vigentes `CORE-01`…`CORE-10` conservan su texto, identificador y alcance en esta fase; la adaptación de sus campos pendientes se registra como deuda.

### Obligación, recomendación y guía

| Categoría | ¿Crea obligación? | Si no se aplica o se omite | ¿Exige exención registrada? |
|---|---|---|---|
| **Obligación** | Sí, cuando la regla aplica y su disparador concurre | Es una brecha y no permite declarar cumplimiento | Sí, solo mediante exención registrada |
| **Recomendación** | No | No bloquea ni exige exención | No |
| **Guía** | No | No es objeto de validación como requisito | No |

Solo las reglas con identificador, disparador y evidencia forman parte de la capa de obligaciones. Recomendaciones y guías orientan sin crear requisitos.
