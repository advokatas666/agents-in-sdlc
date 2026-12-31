---
title: "Lección 10 - Resumen y próximos pasos"
description: "Recapitula el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y los recursos adicionales."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI durante un flujo de trabajo continuo de Tailspin Toys:

- preparaste un Codespace, instalaste Copilot CLI, exploraste el proyecto y encontraste la incidencia de filtrado ya preparada;
- añadiste valoraciones por estrellas, revisaste el resultado en un navegador reenviado y combinaste manualmente tu primera solicitud;
- comenzaste desde la incidencia de filtrado, definiste el enfoque en modo Plan, lo implementaste en modo Autopilot y lo revisaste en modo Interactive;
- orientaste al agente con instrucciones personalizadas, personalizaste `quality-checks` y ejecutaste pruebas, lint y comprobaciones de tipos;
- añadiste el servidor MCP de Playwright y exploraste el filtrado en un navegador real;
- creaste y seleccionaste un agente personalizado de control de calidad;
- revisaste el cambio completo y autorizaste Agent Merge;
- exploraste comandos de barra para contexto, modelos, compartición y delegación opcional a la nube.

## Diferentes tipos de verificación

Comprobaste el código mediante pruebas automatizadas, inspección manual del navegador y exploración de Copilot mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos y presentó el resultado en el formato nuevo.

QA reunió esos resultados con la revisión de los requisitos y la cobertura de pruebas antes de crear la solicitud. Las pruebas nuevas deben cubrir brechas reales; una ejecución de QA que no necesite nuevas pruebas puede ser correcta. Revisa el código y la evidencia antes de autorizar la combinación y actualiza la evidencia afectada después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. En este taller actualizaste instrucciones, personalizaste una habilidad, creaste un perfil de QA y configuraste un servidor MCP. Reutiliza estas personalizaciones y ajústalas a las necesidades del equipo.

Adapta el **modo y el modelo** a la tarea: usa **Plan** para pensar el enfoque, **Interactive** para mantenerte implicado y **Autopilot** para tareas bien acotadas.

El contexto sigue siendo tan importante como la infraestructura. Describir claramente qué quieres crear, por qué y cómo cambia de forma significativa el resultado.

## Más por explorar

- `/review` para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck` para hablar de un problema y obtener otra perspectiva.
- `/fleet` para coordinar subtareas independientes en paralelo.
- `/worktree` para aislar una tarea independiente.
- `/delegate` para enviar una tarea a Copilot cloud agent.

## Próximos pasos

La mejor manera de mejorar con cualquier herramienta es seguir utilizándola. Compártelo con tu equipo y aprende de sus experiencias. Si quieres ampliar Tailspin Toys desde la terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, consulta el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente en la nube][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
