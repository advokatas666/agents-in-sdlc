---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes especializados para tareas o ámbitos concretos dentro del flujo de desarrollo. Se definen mediante archivos Markdown en `.github/agents` y permiten reunir instrucciones, patrones y conocimiento específico del dominio.

Los agentes personalizados tienen su propia ventana de contexto y pueden utilizar habilidades como parte de su trabajo. Un agente personalizado es el trabajador y las habilidades son las herramientas que puede utilizar.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Prueba e itera hasta encontrar el diseño adecuado para tus entornos y escenarios.

## Escenario

Tailspin Toys quiere garantizar que su plataforma sea accesible para todas las personas. El equipo ha solicitado un modo de alto contraste que se pueda activar y desactivar.

En este ejercicio vas a:

- revisar un agente personalizado de accesibilidad existente;
- utilizarlo en Copilot Chat para implementar el modo de alto contraste.

## Revisa el agente de accesibilidad

1. Cambia a una rama nueva:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abre `.github/agents/accessibility.md`.
3. Fíjate en el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios.

4. Revisa las responsabilidades principales, las buenas prácticas, los ejemplos de HTML, CSS y JavaScript y los errores comunes.

## Utiliza el agente en Copilot Chat

VS Code muestra los agentes definidos en `.github/agents` en la lista de agentes de Copilot Chat.

> [!TIP]
> Abre Copilot Chat, selecciona **New Chat** y empieza una conversación nueva. El modo y el modelo pueden variar según el ejercicio.

1. Selecciona **Agent** si no está seleccionado.
2. Abre la lista de agentes y selecciona **Accessibility agent**.
3. Envía:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Copilot explorará el código, propondrá cambios y editará los archivos del proyecto.
5. Revisa las diferencias que aparecen en el chat y utiliza el indicador **Files changed** para revisar el conjunto completo.

> [!NOTE]
> El proceso puede tardar varios minutos. Copilot puede modificar componentes Astro, CSS y pruebas relacionadas.

En el siguiente ejercicio revisarás y dirigirás este trabajo mientras se ejecuta.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en tu IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
