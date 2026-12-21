---
name: git-all-commit
description: Crea commits locales de todos los cambios pendientes cuando el usuario lo pide. Agrupa los cambios por propósito y sigue el formato del historial de Git.
disable-model-invocation: false
user-invocable: false
metadata:
  opencode/autoinvoke: true
  author: David <diazdavid.info@gmail.com> (https://diazdavid.es)
  version: "1.0"
  license: MIT
---

# Crear commits

Incluye todos los cambios pendientes salvo que el usuario limite el alcance. Si solo pide propuestas de mensajes, deja el índice intacto y devuelve las propuestas.

1. **Revisa todo.** Ejecuta `git status --short --untracked-files=all`, `git diff` y `git diff --cached`. Lee también los archivos nuevos sin seguimiento antes de decidir cómo agruparlos.
2. **Consulta el historial.** Usa `git log -15 --format=full` y toma como referencia los commits comparables. Respeta su idioma, prefijos, estructura y tono, salvo que el usuario indique un mensaje concreto.
3. **Agrupa por propósito.** Si los cambios tienen sentido por separado, crea un commit por grupo. Mantén juntos la implementación, sus pruebas y la documentación asociada. Si todo responde a un único propósito, crea un solo commit.
4. **Crea cada commit.** Selecciona solo los archivos o fragmentos del grupo, respetando los cambios ya preparados de otros grupos. Revisa el diff exacto que vas a confirmar y ejecuta las comprobaciones pertinentes. Omite las atribuciones a IA.
5. **Verifica el resultado.** Comprueba cada commit con `git show --stat` y el estado final con `git status --short`. Informa del hash y el mensaje de cada commit, de los cambios pendientes y de las comprobaciones que no se hayan podido ejecutar.
