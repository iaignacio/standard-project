# Auditoría en solo lectura

Referencia de `standard-project-adopt`. Las fuentes son `standard-project`: `skills/standard-project-adopt/SKILL.md` (procedimiento de auditoría), `core/`, `core/maturity-model.md`, `core/documentation-system.md`, `dominios/README.md`, `profiles/` y `validation/checklist.md` en su parte aplicable. Esta referencia no crea obligaciones ni identificadores.

## 1. Preparación

Antes de mirar archivos o materiales, registrar:

- soporte, carpeta o ruta autorizada;
- elementos incluidos y excluidos;
- versión del estándar que se usará;
- nivel y perfiles declarados, si existen;
- si hay control de versiones y qué acceso se permite;
- comprobaciones de solo lectura permitidas;
- objetivo del propietario: retomabilidad, normalización mínima, nivel completo o preparación de migración.

Si el alcance es ambiguo, preguntar antes de inventariar. No explorar carpetas personales fuera del proyecto.

## 2. Inventario mínimo

Adaptar el inventario a la naturaleza real del proyecto. No buscar código, manifiestos ni Git si el trabajo no es software.

### Trabajo vivo y propósito

- Qué es el proyecto, para quién y qué resultado entrega.
- Dónde está el trabajo en curso y el material activo.
- Componentes que se despliegan, entregan, operan o mantienen por separado: aplicación, sitio, curso, documento, dispositivo, automatización, carpeta compartida u otros.
- Puntos de entrada, límites entre componentes y lugares claros de uso.
- Trabajo duplicado, copias «old/», archivos muertos o material fuera de toda copia observable.

### Documentación, materiales y estado

- Entrada del proyecto (`README*`, ficha, portada, índice o equivalente), instrucciones de agentes si existen, estado y próximo paso.
- Propósito, uso, requisitos o materiales, comprobación y decisiones de uso o licencia.
- Contradicciones entre lo que dice la documentación y lo que existe.
- Enlaces relativos rotos relevantes.
- Estado único o registros duplicados con valores distintos.
- Material sensible de terceros o con permiso limitado, sin abrirlo si no corresponde.

### Estructura y elementos de trabajo

- Organización actual de carpetas, documentos, materiales, piezas, entornos o procedimientos.
- Si hay software: código, manifiestos, lockfiles, versiones declaradas, comandos reales de arranque, lint/formato, pruebas, build y despliegue; lógica no trivial sin red de seguridad; dependencias sin fijar o abandonadas solo si hay evidencia.
- Si hay dispositivos o hardware: inventario, firmware, cableado, configuración, repuestos y procedimiento de recuperación observable.
- Si hay documentación o formación: fuentes, versiones, guiones, materiales, derechos de uso y relación entre originales y derivados.
- Si hay web o automatización: contenidos, configuración, cuentas o servicios externos y credenciales asociadas por tipo, sin valores.

### Configuración, datos y secretos

- Separación entre contenido o código y configuración.
- Ejemplos de configuración sin valores reales y protección de secretos locales o versionados.
- Presencia de archivos sensibles por nombre y ubicación lógica, sin abrir valores reales.
- Indicios de secretos en documentación, logs o historial solo mediante métodos que no reproduzcan valores.
- Si aparece un posible secreto: registrar ruta o ubicación, tipo probable y recomendación de rotación o revisión. No copiar el valor.

### Datos, integraciones y operación

- Datos, materiales o piezas no regenerables.
- Datos personales o sensibles declarados en documentación o contexto.
- Dependencias y servicios externos, incluidos proveedores, plataformas, piezas o personas.
- Respaldos, restauración, responsabilidad, continuidad y recuperación documentados o evidenciados.
- Operación real: local, servidor, nube, dispositivo físico, aula, uso puntual u otra.

### Control de versiones y gobierno

- Si existe Git: rama actual, estado observable, ramas, tags e historial reciente. Si no existe, no es un hallazgo negativo por sí mismo.
- Estrategia de cambios documentada o inferible con cautela.
- Licencia o decisión de uso o propiedad.
- Aprobaciones humanas, permisos de agentes y `AGENTS.md` o instrucciones equivalentes, coherentes con límites reales.

## 3. Evidencia

Para cada hallazgo relevante registrar:

- **Tipo:** hecho, sospecha o pendiente de evidencia.
- **Evidencia:** ruta y línea, sección, comprobación de solo lectura y resultado, o respuesta del propietario.
- **Regla relacionada:** `CORE-*`, nivel o perfil, solo si su disparador concurre.
- **Impacto práctico:** qué puede romperse, perderse o costar al retomar.
- **Prioridad:** seguridad o datos, retomabilidad, regla aplicable o mejora.
- **Clasificación del hallazgo:** Conservar, Actualizar, Añadir, Consolidar, Deprecar, Investigar o No tocar.

No inventar líneas, comandos ejecutados ni estados. Si no se pudo comprobar, decirlo.

No declarar obsoleto un elemento por no seguir la estructura del estándar. Un material útil en otro formato se conserva o se actualiza, no se deprecia automáticamente.

## 4. Comprobaciones durante la auditoría

Permitidas solo si son de solo lectura y están dentro del alcance, por ejemplo listar archivos, buscar texto, leer documentos o consultar estado de control de versiones sin modificarlo.

Deben omitirse o pedir autorización concreta y aislamiento verificable si pueden:

- escribir archivos, cachés o bases de datos;
- descargar dependencias;
- ejecutar comprobaciones que modifiquen estado;
- acceder a red o servicios externos;
- tocar producción;
- generar artefactos dentro del proyecto.

La duda se resuelve omitiendo la prueba y marcando `Pendiente de evidencia`.

## 5. Clasificación y perfiles

Clasificar cada componente con el modelo de `core/maturity-model.md` vigente, incluido el contexto `Cliente` si existe. No clasificar por tamaño, antigüedad ni tecnología.

Usar una tecnología convierte su perfil en candidato; obliga solo tras adopción del propietario registrada con fecha. Sin adopción registrada, evaluar como «brechas si se adopta» y preguntar la decisión. Si una tecnología aparece en documentación pero no en el trabajo real, marcar sospecha y preguntar. No adoptar un perfil por una mención histórica ni por el dominio.

## 5 bis. Trazado de entrypoints hasta su efecto

Por cada comando, entrypoint o procedimiento principal declarado, seguir la cadena hasta su efecto observable y contrastarla con lo que la documentación promete: qué se ejecuta realmente, con qué entrada, qué produce y qué código o señal devuelve. Inventariar el comando no basta.

- Si el efecto coincide con lo documentado, registrar la evidencia del trazado.
- Si el efecto difiere —por ejemplo, un entrypoint que ejecuta una autocomprobación en vez del trabajo principal—, es un hallazgo funcional, no una brecha de normalización, y se clasifica con su riesgo real.
- Si el efecto no puede comprobarse en solo lectura, registrar `Pendiente de evidencia`; nunca darlo por cumplido.
- Aplica también sin software: el procedimiento principal de un curso, una carpeta compartida o un dispositivo debe producir el entregable que promete.

## 6. Evaluación

Aplicar solo las reglas cuyo disparador concurra y registrar cada requisito con el vocabulario de estados de `validation/checklist.md` y evidencia o motivo. No redefinir aquí los estados.

Reglas:

- Un incumplimiento exige evidencia de la obligación y de su incumplimiento.
- Un cumplimiento exige evidencia suficiente.
- Una exención exige exención formal vigente y aplicable.
- `No aplica` exige que la condición no concurra y motivo escrito.
- Falta de evidencia es `Pendiente de evidencia`, no una salida cómoda.

## 7. Cierre de la auditoría

- Confirmar comprobaciones ejecutadas y que fueron de solo lectura.
- Comparar estado observable inicial y final si puede hacerse sin escribir.
- Declarar zonas no revisadas.
- No corregir hallazgos durante la auditoría, ni siquiera los triviales.
- Entregar informe y propuesta de tandas para decisión del propietario.
- Sin control de versiones, ejemplo no obligatorio de línea base de solo lectura: registrar antes y después el árbol (`find`), `sha256sum` y mtime, y comparar para demostrar que no hubo cambios.
