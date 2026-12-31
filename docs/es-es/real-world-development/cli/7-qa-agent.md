---
title: "Lección 7 - Crear y utilizar un agente QA"
description: "Crea un agente personalizado de QA que combine los requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ya has utilizado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado en un navegador. Ahora reunirás esas capacidades en un agente personalizado con un proceso de QA claramente definido.

En esta lección, vas a:

- explorar cómo un agente personalizado trabaja con instrucciones, habilidades y herramientas MCP;
- crear e inspeccionar un perfil reutilizable de control de calidad;
- seleccionar el agente QA y revisar sus conclusiones frente a la incidencia de filtrado.

## Qué es un agente personalizado

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe el propósito del agente, sus instrucciones y sus herramientas disponibles. Para este taller, definirás un rol QA en `.github/agents/qa.agent.md` y lo seleccionarás en Copilot CLI.

Las personalizaciones que has utilizado tienen funciones distintas: las instrucciones del repositorio describen los estándares del equipo; la habilidad `quality-checks` agrupa comprobaciones repetibles; Playwright MCP proporciona herramientas del navegador; y el perfil QA indica a Copilot cómo usar esas capacidades para evaluar los requisitos e informar de las conclusiones.

## Crea el perfil de QA

1. Vuelve a tu Codespace y confirma que la conversación de filtrado está en modo Interactive.
2. Pide al agente predeterminado que cree el nuevo agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecciona el perfil

Antes de utilizar el agente, revisa su perfil para confirmar que Copilot ha registrado el flujo de QA y sus límites.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Comprueba el frontmatter: `description` es obligatorio y `name` es opcional.
3. Confirma que QA parte de los requisitos, sigue las instrucciones del repositorio, ejecuta `quality-checks` y utiliza Playwright MCP.
4. Confirma que informa de evidencia, pide permiso antes de cambiar código de implementación y no confirma cambios ni abre solicitudes de incorporación de cambios.
5. Si el perfil generado omite alguna responsabilidad o límite, pide al agente predeterminado que lo revise antes de continuar.

## Ejecuta QA frente a la incidencia

1. Activa el agente con:

   ```plaintext
   /agent QA
   ```

2. Pídele al agente QA que revise la funcionalidad:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Lee el informe que proporciona el agente.

## Resumen y próximos pasos

Has añadido un rol especializado reutilizable al flujo de trabajo. A continuación, [reunirás el trabajo en una solicitud de incorporación de cambios y utilizarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
