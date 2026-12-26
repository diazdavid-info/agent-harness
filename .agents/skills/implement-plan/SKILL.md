---
name: implement-plan
description: Ejecuta o reanuda un plan Markdown, implementa las acciones pendientes, verifica los criterios de aceptación y actualiza el progreso en el mismo archivo.
disable-model-invocation: true
user-invocable: true
metadata:
  opencode/autoinvoke: false
  author: David <diazdavid.info@gmail.com> (https://diazdavid.es)
  version: "1.0"
  license: MIT
---

# Ejecutar un plan

## Elegir el plan

Empieza siempre por listar los archivos Markdown de `.agents/plans/` desde la raíz del proyecto. Lee solo el frontmatter para identificar los planes disponibles. Excluye los que tengan `status: completed`.

Si se recibió una ruta explícita, comprueba que exista y usa ese plan. Si falla, pide una ruta válida sin ejecutar otro plan. Sin ruta explícita, aplica estas reglas.

- **Ninguno**. Si el directorio falta, está vacío o solo contiene planes completados, pide al usuario la ruta de un plan y comprueba que exista.
- **Uno**. Ejecuta directamente el único plan disponible, sin pedir confirmación.
- **Varios**. Muestra una lista numerada con el nombre, estado y ruta de cada plan. Espera a que el usuario elija uno.

Lee completo únicamente el plan elegido. Consulta las instrucciones del proyecto y contrasta el plan con el código actual. Recupera el progreso a partir de las casillas y las notas del archivo.

## Iniciar o reanudar

Si el plan ya está completado, informa de ello y termina. En los demás casos, inicia o reanuda la ejecución sin solicitar aprobación adicional. Actualiza `status` a `in-progress` y conserva `created_at`, `created_by`, los diagramas y las ediciones del usuario. Trabaja siempre sobre el mismo archivo.

## Implementar y verificar

1. Empieza por la primera acción pendiente de **Tareas de implementación** y continúa hasta terminar el plan, salvo que el usuario limite el alcance a una tarea. Al reanudar, comprueba el trabajo existente para evitar repetirlo. Si todas las casillas están marcadas pero falta la verificación final, pasa a comprobar los criterios de aceptación.
2. Implementa cada acción y añade o adapta las pruebas pertinentes. Si surge una decisión que cambia el alcance, acuerda el cambio con el usuario antes de aplicarlo y refleja el acuerdo en el plan, incluidos los diagramas y criterios afectados. En modo desatendido continúa tras resolver la duda sin pedir otra aprobación.
3. En cuanto completes una acción, cambia `- [ ]` a `- [x]` en el archivo antes de pasar a la siguiente. Ejecuta las comprobaciones previstas con los comandos del proyecto y corrige los fallos relacionados con el cambio. Marca las comprobaciones solo cuando pasen. Si una acción deja de cumplirse, vuelve a abrir su casilla.
4. Mantén `in-progress` mientras haya acciones abiertas, bloqueos, pruebas fallidas o verificaciones pendientes. Cambia a `completed` únicamente cuando todas las casillas del plan estén marcadas, las pruebas acordadas hayan pasado y hayas verificado todos los criterios de aceptación.

Si el trabajo queda a medias, anota junto a la acción pendiente qué se hizo, qué falta y cualquier bloqueo o comprobación fallida. Actualiza o retira esa nota al resolverla. Si solo falta la verificación final, deja constancia junto al criterio correspondiente.

## Entrega y commit

Enlaza el plan y resume los cambios, las comprobaciones, el estado y lo que quede pendiente. Si hay cambios de esta ejecución, pregunta «¿Quieres que haga commit de la implementación, las pruebas y el plan actualizado?». Si el usuario ya decidió sobre estos cambios, respeta su respuesta sin volver a preguntar.

Si acepta, usa [git-all-commit](../git-all-commit/SKILL.md) con el alcance indicado en la pregunta. Excluye los cambios ajenos al desarrollo. La autorización para guardar un commit previo del plan no se extiende a la implementación. Haz push solo si el usuario lo pide expresamente.
