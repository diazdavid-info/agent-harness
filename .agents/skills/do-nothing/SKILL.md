---
name: do-nothing
description: "Skill de prueba para comprobart que la skill está instalada y se puede leer por el modelo"
disable-model-invocation: true
user-invocable: true
metadata:
  opencode/autoinvoke: false
  author: David <diazdavid.info@gmail.com> (https://diazdavid.es)
  version: "1.0"
  license: MIT
---

# Como hacer la verificación

Tienes que confirmar que has leido la skill correctamente y tienes que dar al usuario la siguiente información:

```markdown
---
created_at: "{ current_date }"

created_by:
  tool: "{ tool }"
  model:
    name: "{ model.name }"
    version: "{ model.version }"
    reasoning_effort: "{ model.reasoning_effort }"
---
```

- `current_date`: La fecha actual in formato ISO 8601 RFC 3339 (`YYYY-MM-DDTHH:MM:SSZ`).
- `created_by.tool`: La Agente que se está usando (ejemplo `Claude Code`, `Cursor`, `Copilot`, `Codex`)
- `created_by.model.name`: El nombre del modelo que se esta usando (ejemplo `Claude Opus`, `Cursor Composer`, `OpenAI GPT`)
- `created_by.model.version`: La versión del modelo que se esta usando (ejemplo `4.6`, `1.5`, `5.4`)
- `created_by.model.reasoning_effort`: El esfuerzo del modelo que se esta usando (ejemplo `low`, `medium`, `high`)