---
title: "Lección 8 - Crear y combinar la solicitud de incorporación de cambios de la funcionalidad"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas, y luego crea una solicitud y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones, la actualización de la habilidad, el perfil de control de calidad y las pruebas están guardados en una rama. Es el momento de revisarlos juntos y abrir una solicitud de incorporación de cambios. Esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente conviene separar la funcionalidad, las instrucciones, la habilidad y el agente QA en varias solicitudes. Para simplificar el taller, el flujo completo de filtrado y calidad se conserva en una conversación y una rama, y todo el trabajo se incluye en esta solicitud.

En esta lección, vas a:

- aprender qué es Agent Merge y cómo automatiza el ciclo de combinación;
- inspeccionar el cambio completo de la funcionalidad y la evidencia de validación;
- crear la solicitud de incorporación de cambios del filtrado;
- habilitar Agent Merge solo después de la revisión y confirmar la combinación.

## Introducción a Agent Merge

**Agent Merge** automatiza el trabajo necesario para integrar una solicitud de incorporación de cambios. Cuando lo habilitas, Copilot intenta resolver los bloqueos, corrige las comprobaciones fallidas de integración continua, responde a comentarios de revisión y reorganiza la rama si hace falta. Después habilita la combinación automática cuando el repositorio lo permite.

Hasta ahora has seleccionado **Merge pull request** tú mismo. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide que está listo antes de habilitarlo.

## Utiliza Agent Merge para gestionar la solicitud

1. Vuelve a tu Codespace.
2. Abre el diálogo de agentes con `/agent`.
3. Selecciona **Default** y pulsa <kbd>Enter</kbd>.
4. Crea una nueva solicitud con `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot seguirá la integración continua de la solicitud y realizará la combinación cuando todo termine correctamente.
7. Confirma que ves un mensaje similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita aprobaciones obligatorias, protección de rama, colas de combinación, restricciones del repositorio ni permisos faltantes. Si se bloquea, lee el motivo indicado y realiza la combinación revisada manualmente cuando tu repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo. A continuación, [explorarás comandos de barra adicionales][next-lesson] para contexto, modelos, compartición y delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
