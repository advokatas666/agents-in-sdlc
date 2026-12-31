---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente a la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier buena herramienta de terminal, GitHub Copilot CLI incluye numerosos comandos de barra para interactuar con ella. Ya has utilizado `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Ahora explorarás otros útiles.

En esta lección, vas a:

- usar `/context` y `/compact` para ver cómo Copilot administra el contexto;
- usar `/model` para explorar los modelos disponibles;
- aprender cómo `/share` puede exportar o compartir una sesión;
- explorar opciones adicionales para trabajo paralelo, worktrees y delegación al agente en la nube.

## Explora el contexto de Copilot CLI

1. Vuelve a tu Codespace y inicia Copilot CLI desde la raíz del repositorio.
2. Introduce `/context`.
3. Observa el modelo, el uso actual de tokens y cómo se divide el contexto.
4. Compacta la conversación con `/compact`.
5. Introduce `/context` de nuevo y compara el resultado.

Es posible que el cambio no sea drástico si la conversación ya es pequeña.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto cuando se llena la ventana. Usa `/compact` para elegir el momento. Usa `/clear` o `/new` al cambiar a una tarea distinta y querer una conversación nueva.

## Elige el modelo

Introduce `/model`, explora los modelos disponibles y conserva el actual o selecciona otro. Pulsa <kbd>Esc</kbd> para cerrar la lista.

## Comparte una sesión

El comando `/share` puede exportar una sesión a Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share`.
2. Si quieres compartir la sesión, elige `/share file` para exportar Markdown localmente.
3. Revisa el contenido antes de enviarlo o publicarlo. Las exportaciones pueden incluir prompts, respuestas y detalles del proyecto.

Publicar un enlace o gist es opcional. No publiques contenido del repositorio o de la conversación que el equipo no tenga previsto compartir.

## Opcional: escala el trabajo o delega

- `/fleet` puede repartir subtareas independientes entre subagentes y ejecutarlas en paralelo.
- `/worktree` puede crear un worktree aislado para una tarea independiente.
- `/delegate` puede enviar una tarea a Copilot cloud agent.

Antes de probar estos comandos, inicia una tarea nueva y bien acotada. Revisa el resultado con el flujo de trabajo normal. Si quieres profundizar en el trabajo asincrónico, continúa con el [taller del agente en la nube][cloud-workshop].

## Resumen y próximos pasos

Usando los comandos de barra puedes configurar Copilot CLI, compartir sesiones y ver qué ocurre detrás de escenas. Finaliza el recorrido [revisando lo aprendido][next-lesson] y los próximos pasos.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca de Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
