---
title: "Lección 6 - Validar la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y úsalo para explorar la funcionalidad de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Escribir código es solo una parte del trabajo. También hay que trabajar con datos, servicios externos y automatizaciones disponibles para Copilot. Para ello sirven los servidores MCP: permiten que Copilot vaya más allá de las capacidades integradas en la CLI y acceda a herramientas y servicios adicionales.

En esta lección, vas a:

- comprender qué es Model Context Protocol (MCP) y cómo lo utiliza Copilot CLI;
- añadir el servidor MCP de Playwright si todavía no está disponible;
- pedir al agente que controle un navegador y explore la funcionalidad de filtrado.

## Escenario

Las pruebas unitarias y las pruebas de extremo a extremo son importantes, pero validar cambios en la interfaz requiere interactuar con ella. Conviene permitir que Copilot utilice el sitio como lo haría una persona para automatizar la validación y aumentar la confianza en el resultado.

## Qué es Model Context Protocol (MCP)

[Model Context Protocol (MCP)][mcp-blog-post] permite que los agentes de IA se comuniquen con herramientas y servicios externos en tiempo real. Los servidores MCP actúan como puente entre el agente y esos recursos.

- **[Servidor MCP de GitHub][github-mcp]**: ofrece acceso a API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios de GitHub.
- **[Servidor MCP de Playwright][playwright-mcp-server]**: proporciona automatización de navegador con Playwright.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia del proyecto. Antes de usarlos, revisa su código fuente, verifica el editor y considera sus implicaciones de seguridad.

## Añade el servidor MCP de Playwright

Si el servidor MCP de Playwright todavía no está disponible, añádelo para que Copilot pueda interactuar con el sitio como lo haría una persona.

1. Vuelve a tu Codespace.
2. Introduce `/mcp add` en Copilot CLI.
3. Como nombre, escribe `playwright` y pulsa <kbd>Tab</kbd>.
4. Confirma el tipo de servidor **STDIO** y pulsa <kbd>Enter</kbd>.
5. Pega el siguiente comando:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Guarda con <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux).

## Pide a Copilot que explore la funcionalidad con Playwright

Antes validaste manualmente que la funcionalidad se comportaba como esperabas. Ahora utiliza el servidor MCP de Playwright disponible en Copilot para hacer lo mismo.

1. Usa el siguiente prompt para indicar a Copilot que utilice Playwright MCP:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

   > [!NOTE]
   > No es imprescindible pedir explícitamente el uso del servidor MCP, porque Copilot suele detectarlo por sí mismo. Indicarlo puede mejorar la coherencia y ahorrar tokens.

2. Observa los pasos que Copilot realiza en el navegador para confirmar el comportamiento.
3. Lee el informe y comprueba que todo coincide con lo esperado.

Copilot iniciará el servidor, utilizará Playwright para interactuar con el sitio, detendrá el servidor y te entregará un informe.

## Resumen y próximos pasos

Has utilizado el servidor MCP de Playwright para explorar la funcionalidad en un navegador real desde Copilot CLI. A continuación, [crearás un agente personalizado de control de calidad][next-lesson] que reúne la habilidad y las herramientas del navegador en un rol especializado.

## Recursos

- [Qué es MCP][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Añadir servidores MCP a Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
