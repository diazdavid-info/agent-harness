<div align="center">

# 🧰 Agent Harness

**De la idea al commit, con un plan que puedes retomar en cualquier conversación.**

[Skills](#skills) · [Instalación](#instalación) · [Ejemplo de uso](#ejemplo-de-uso)

</div>

## Skills

| Quiero… | Skill | Qué hace |
| :--- | :--- | :--- |
| 📝 **Planificar una funcionalidad** | [`create-feature`](.agents/skills/create-feature/SKILL.md) | Estudia el código, aclara dudas y guarda un plan en Markdown con tareas y criterios de aceptación. Por defecto, espera tu aprobación antes de empezar a implementar. |
| 🛠️ **Ejecutar o retomar un plan** | [`implement-plan`](.agents/skills/implement-plan/SKILL.md) | Continúa desde la primera tarea pendiente, marca el progreso en el plan y verifica los criterios de aceptación y las pruebas. |
| 🌱 **Organizar los commits** | [`git-all-commit`](.agents/skills/git-all-commit/SKILL.md) | Revisa los cambios pendientes, los agrupa por propósito y crea commits locales siguiendo el estilo del historial de Git. Puedes limitar el alcance a archivos concretos. |

## Instalación

Elige **una** de las dos opciones y ejecuta el comando desde la raíz del proyecto donde quieras usar las skills. Los ejemplos instalan las tres para **Codex** en `.agents/skills/`.

### Con APM

Si usas [Agent Package Manager](https://github.com/microsoft/apm), registra las tres skills como dependencias del proyecto en `apm.yml` con un solo comando.

```sh
apm install --target codex \
  diazdavid-info/agent-harness/.agents/skills/create-feature \
  diazdavid-info/agent-harness/.agents/skills/implement-plan \
  diazdavid-info/agent-harness/.agents/skills/git-all-commit
```

Si tu equipo ya tiene `apm.yml` y `apm.lock.yaml` en el repositorio, basta con ejecutar `apm install` tras clonarlo.

### Con skills.sh

Con [Node.js](https://nodejs.org/) y `npx` puedes ejecutar la [CLI de skills.sh](https://skills.sh/docs/cli) directamente.

```sh
npx skills add diazdavid-info/agent-harness --skill '*' -a codex -y
```

Para elegir las skills y el agente de forma interactiva, ejecuta `npx skills add diazdavid-info/agent-harness`.

> [!TIP]
> Instala las tres juntas para usar el flujo completo. `create-feature` delega la ejecución en `implement-plan` y ambas usan `git-all-commit` si autorizas un commit.

## Ejemplo de uso

### 1 · De la idea al plan

Escribe en el chat de Codex lo que quieres construir.

```text
$create-feature Añade un botón para exportar a CSV los pedidos que coincidan con los filtros activos.
```

El agente guarda el plan en `.agents/plans/`. Puedes pedir ajustes, quedarte solo con el plan o aprobarlo para que empiece la implementación.

### 2 · Retoma el trabajo en otra conversación

```text
$implement-plan
```

Si solo hay un plan pendiente, el agente continúa con él. Si hay varios, te deja elegir. También puedes pasarle la ruta del archivo.

### 3 · Guarda los cambios

Pídelo en lenguaje natural e indica qué quieres incluir.

```text
Haz commits locales solo de la exportación a CSV, sus pruebas y el plan actualizado.
```

**Aprobar el plan y autorizar un commit son decisiones independientes.** El agente solo hace push si se lo pides expresamente.

<details>
<summary><strong>⚡ ¿Quieres pasar del plan a la implementación sin esperar?</strong></summary>

```text
$create-feature --desatendido Añade la exportación de pedidos a CSV.
```

El agente aclara las dudas de alcance, guarda el borrador y empieza a ejecutarlo sin esperar la aprobación del plan. Este modo solo se aplica a esa funcionalidad.

</details>
