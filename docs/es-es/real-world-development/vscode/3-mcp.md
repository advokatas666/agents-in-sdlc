---
title: "Ejercicio 3 - Probar la funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Modo agente][previous-lesson] · [Siguiente ejercicio: Agentes personalizados →][next-lesson]

Antes de abrir una solicitud de incorporación de cambios, confirma que la funcionalidad de filtrado funciona en el navegador. Conectarás el **servidor MCP de Playwright** y permitirás que Copilot controle un navegador real.

En este ejercicio vas a:

- aprender qué es Model Context Protocol (MCP) y cómo los servidores MCP amplían las herramientas de Copilot;
- añadir el servidor MCP de Playwright al espacio de trabajo;
- pedir a Copilot que pruebe manualmente la funcionalidad;
- publicar la rama y abrir una solicitud de incorporación de cambios.

## Qué es Model Context Protocol (MCP)

[Model Context Protocol (MCP)][mcp-blog-post] permite que los agentes de IA se comuniquen con herramientas y servicios externos. Un servidor MCP actúa como puente entre el agente y las herramientas externas.

- **[Servidor MCP de GitHub][github-mcp-server]** proporciona acceso a API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright][playwright-mcp-server]** proporciona automatización de navegador.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Revisa su código fuente, verifica el editor y considera sus implicaciones de seguridad antes de usarlo.

## Revisa la configuración de MCP

El archivo `.vscode/mcp.json` configura los servidores disponibles en el espacio de trabajo.

1. Abre `.vscode/mcp.json`.
2. Comprueba que incluye el servidor `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

El servidor remoto de GitHub permite a Copilot leer el backlog y acceder a herramientas de GitHub sin una instalación local.

## Añade el servidor MCP de Playwright

Añade `playwright` junto a `github`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

Guarda el archivo. VS Code iniciará Playwright bajo demanda y te pedirá que confirmes que confías en el servidor la primera vez.

> [!NOTE]
> Tailspin Toys ya utiliza Playwright para las pruebas de extremo a extremo. Si falta un navegador, pide a Copilot que ejecute `npx playwright install chromium` e inténtalo de nuevo.

## Prueba el filtrado

Con la aplicación ejecutándose en `http://localhost:4321`, pide a Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Lee el resumen frente a los criterios de aceptación de la incidencia. Si algo falla, pide a Copilot que corrija el código antes de abrir la solicitud.

## Publica la rama y crea una solicitud

1. Abre el panel **Source Control** y revisa los cambios.
2. Prepara los cambios.
3. Genera un mensaje de confirmación y publica la rama `filtering-vscode`.
4. Abre Copilot Chat con **Agent** seleccionado.
5. Pide a Copilot que encuentre la incidencia relacionada y cree la solicitud:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

No combines la solicitud todavía.

## Resumen y próximos pasos

Has aprendido qué es MCP, has añadido Playwright MCP, has probado la funcionalidad en un navegador y has abierto una solicitud de incorporación de cambios. A continuación, [crearás un agente personalizado][next-lesson] para tareas centradas como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
