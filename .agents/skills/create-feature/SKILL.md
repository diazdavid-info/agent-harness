---
name: create-feature
description: Planifica, implementa y prueba una funcionalidad o mejora. Por defecto solicita aprobación del plan y admite un modo desatendido bajo petición.
disable-model-invocation: true
user-invocable: true
metadata:
  opencode/autoinvoke: false
  author: David <diazdavid.info@gmail.com> (https://diazdavid.es)
  version: "1.0"
  license: MIT
---

# Crear una funcionalidad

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

## Actualizar el estado del plan

Actualiza `status` en el mismo archivo en cuanto ocurra cada transición, sin esperar a que el usuario lo solicite.

- `draft` al guardar la primera versión en ambos modos. Si solo se pide planificar, deja el plan en este estado salvo aprobación expresa.
- `approved` cuando el usuario apruebe la versión vigente. En modo desatendido pasa directamente de `draft` a `in-progress`.
- `in-progress` justo antes de iniciar la implementación. Mantén este estado si hay bloqueos, pruebas fallidas o verificaciones pendientes.
- `completed` solo cuando todas las casillas estén marcadas, las pruebas acordadas hayan pasado y se hayan verificado los criterios de aceptación.

Si una revisión requiere una nueva aprobación del alcance, vuelve a `draft` hasta recibirla. Si reabres una acción de un plan completado dentro del alcance acordado, cambia a `in-progress` al desmarcarla.

## Guardar y revisar

En ambos modos, guarda siempre la primera versión del plan en `.agents/plans/YYYY-MM-DD-<nombre-breve>.md` desde la raíz del proyecto. Usa la fecha de creación y un nombre descriptivo en minúsculas separado por guiones. Crea el directorio si hace falta. Si el nombre corresponde a otro plan, añade un sufijo.

Enlaza el archivo en el chat y resume la propuesta. Si el usuario pidió solo planificar, termina aquí. En los demás casos, sigue el modo elegido.

- **Con revisión**. Pide al usuario que revise el plan. Espera la aprobación de la versión vigente antes de implementar.
- **Desatendido**. En cuanto guardes el plan, continúa con la implementación y las pruebas sin solicitar aprobación ni esperar otra respuesta.

En ambos modos, incorpora cada ajuste al mismo archivo, incluidos los diagramas y criterios afectados. Conserva las ediciones del usuario y vuelve a enlazar el plan actualizado.

## Implementar y comprobar

Implementa lo acordado. Si descubres que hace falta ampliar el alcance, consulta esa decisión con el usuario y actualiza el plan antes de aplicar el cambio. En modo desatendido, reanuda el trabajo tras resolver la duda sin pedir aprobación del plan.

En cuanto completes cada acción, cambia su casilla de `- [ ]` a `- [x]` en el archivo antes de pasar a la siguiente. Mantén abiertas las acciones pendientes o bloqueadas. Si una revisión invalida una acción completada, vuelve a abrir su casilla. Conserva el progreso del resto.

Añade o adapta las pruebas pertinentes y ejecútalas. Marca cada comprobación solo cuando pase. Al terminar, contrasta el resultado con los criterios de aceptación, enlaza el plan actualizado y resume los fallos o verificaciones pendientes.
