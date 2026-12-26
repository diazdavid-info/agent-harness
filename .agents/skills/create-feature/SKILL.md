---
name: create-feature
description: Crea y revisa un plan de desarrollo en Markdown. Delega su ejecución en implement-plan tras la aprobación o directamente en modo desatendido.
disable-model-invocation: true
user-invocable: true
metadata:
  opencode/autoinvoke: false
  author: David <diazdavid.info@gmail.com> (https://diazdavid.es)
  version: "1.0"
  license: MIT
---

# Planificar una funcionalidad

Parte de la idea que el usuario describa en el chat. Revisa las instrucciones del proyecto, el código afectado y las pruebas de una funcionalidad parecida, si la hay.

Usa el modo con revisión por defecto. Activa el modo desatendido solo para el desarrollo en curso cuando el usuario lo pida expresamente, por ejemplo con `--desatendido Añade exportación a CSV` o «implementa sin esperar mi aprobación del plan». No preguntes qué modo usar en cada invocación.

En ambos modos, antes de redactar el plan, reúne las dudas que afecten al comportamiento, al alcance o a los criterios de aceptación. Pregunta al usuario lo que no puedas deducir del proyecto, recomienda una opción cuando sea útil y espera sus respuestas. Si no quedan dudas, continúa directamente. Resuelve los detalles técnicos siguiendo las convenciones del proyecto.

## Preparar el plan

Abre el Markdown del plan con un frontmatter YAML como este.

```yaml
---
name: "Exportar pedidos a CSV"
description: "Permitir descargar los pedidos que coinciden con los filtros activos."
created_at: "2026-12-26T09:30:00Z"
created_by:
  model: "gpt-5.4"
  reasoning_effort: "high"
status: draft
---
```

Adapta el nombre y la descripción a la funcionalidad. Usa el instante real de creación en UTC para `created_at` y consérvalo en todas las revisiones. Si cambia el alcance, ajusta el nombre y la descripción cuando corresponda.

Al guardar el primer borrador, registra en `created_by` el modelo y el nivel de esfuerzo de razonamiento de la sesión que redactó el plan. Usa los valores reales de esa sesión y escribe `null` en cada campo desconocido. Conserva estos datos durante todas las revisiones y la implementación, aunque cambie el modelo o el esfuerzo.

Después del frontmatter, incluye estas cinco secciones en orden.

1. **Objetivo**. Describe el resultado esperado con un ejemplo de uso.
2. **Contexto técnico**. Explica el comportamiento actual, enlaza los archivos relevantes e identifica los que se crearán. Incluye aquí el esquema de arquitectura.
3. **Decisiones tomadas**. Recoge los acuerdos y su motivo. Distingue las propuestas pendientes de las decisiones confirmadas.
4. **Tareas de implementación**. Crea una única tarea con un título funcional y una lista de acciones verificables en formato `- [ ]`, incluidas las pruebas. Divide el trabajo en varias tareas solo si el usuario lo pide expresamente. No ofrezcas opciones de división.
5. **Criterios de aceptación**. Indica qué resultado observable debe producir cada caso relevante y cómo comprobarlo.

### Esquema de arquitectura

Incluye siempre un diagrama o varios en bloques `mermaid`. Introduce el esquema con una frase que explique el cambio. Limítalo al flujo afectado y usa los nombres reales del proyecto.

- Si cambia un flujo existente, muestra **Antes** según el código y **Después** según la propuesta, uno debajo del otro. Conserva los identificadores y las etiquetas de los elementos comunes.
- Para un flujo nuevo, muestra solo **Después**.
- Si se mantiene la arquitectura, muestra un único diagrama del flujo e indica que se conserva.

Cuando haya cambios, distingue los elementos añadidos en verde, los eliminados en rojo solo en **Antes** y los modificados en amarillo. Incluye una leyenda breve.

## Guardar y revisar

Escribe un plan que pueda ejecutarse en otra conversación sin consultar el chat. Incluye las decisiones que condicionan la implementación, las rutas relativas a la raíz del proyecto y las comprobaciones necesarias. Deja las dudas pendientes por escrito hasta resolverlas.

En ambos modos, guarda siempre la primera versión del plan en `.agents/plans/YYYY-MM-DD-<nombre-breve>.md` desde la raíz del proyecto. Usa la fecha de creación y un nombre descriptivo en minúsculas separado por guiones. Crea el directorio si hace falta. Si el nombre corresponde a otro plan, añade un sufijo.

Guarda el primer borrador con `status: draft`. Enlázalo en el chat y resume la propuesta. Incorpora cada ajuste al mismo archivo, incluidos los diagramas y criterios afectados. Conserva las ediciones del usuario y vuelve a enlazar el plan actualizado. Si una revisión requiere una nueva aprobación del alcance, vuelve a `draft`.

- **Solo planificación**. Guarda el plan y ofrece hacer commit del archivo sin iniciar la ejecución. Registra `approved` solo si el usuario aprueba el plan expresamente.
- **Con revisión**. Al pedir la aprobación, ofrece también hacer un commit separado del plan. Guarda `status: approved` al recibir la aprobación y respeta la decisión sobre el commit antes de continuar. Si el usuario quiere ejecutar más tarde, indica la ruta que podrá pasar a `implement-plan`. En caso contrario, pasa esa ruta a [implement-plan](../implement-plan/SKILL.md) sin pedir otra confirmación.
- **Desatendido**. En cuanto guardes el plan en `draft`, pasa su ruta y la indicación `--desatendido` a [implement-plan](../implement-plan/SKILL.md) en la misma sesión, sin pedir aprobación ni esperar otra respuesta.

Para ejecutar el plan, lee y sigue las instrucciones de la skill enlazada aunque esté oculta del listado automático. Deja en sus manos la implementación, las pruebas, las casillas y los estados `in-progress` y `completed`.

## Commit del plan

Pregunta «¿Quieres que haga un commit local solo del archivo del plan?». Si el usuario acepta, usa [git-all-commit](../git-all-commit/SKILL.md) con la ruta del plan como único alcance. Aprobar el plan por sí solo no autoriza el commit. Si el usuario ya decidió, respeta su respuesta sin volver a preguntar. En modo desatendido deja que `implement-plan` ofrezca el commit al final.
