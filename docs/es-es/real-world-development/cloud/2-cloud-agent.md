---
title: "Ejercicio 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Instrucciones personalizadas][previous-lesson] · [Siguiente ejercicio: Agentes personalizados →][next-lesson]

El agente cloud de GitHub Copilot puede realizar tareas en segundo plano y crear una solicitud de incorporación de cambios como haría un desarrollador. Asignarás tareas, supervisarás la sesión y revisarás la solución propuesta.

## Escenarios

Tailspin Toys tiene deuda técnica que quiere abordar. El equipo necesita comentarios TSDoc en todas las funciones exportadas y una funcionalidad inicial de juegos relacionados en las páginas de detalles.

Estas tareas son ejemplos de trabajo que puede delegarse al agente cloud. El agente puede trabajar de forma asincrónica mientras el desarrollador se ocupa de otras tareas y, después, el desarrollador puede revisar el trabajo y comprobar que cumple las expectativas.

## Introduce el agente cloud

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano como lo haría una persona. Al asignar una [incidencia al agente](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions), este crea una solicitud de incorporación de cambios en borrador, prepara un entorno y empieza a trabajar.

## Importancia de las instrucciones bien acotadas

No existe una alternativa automática al razonamiento. Incluso las operaciones sencillas pueden ganar complejidad al revisar el contexto. [Acota bien las tareas para el agente cloud][cloud-agent-best-practices], trátalo como a una pareja de programación y trabaja por etapas.

## Configura el entorno

El agente cloud utiliza GitHub Actions como entorno de trabajo. La configuración de `.github/workflows/copilot-setup-steps.yml` instala las herramientas necesarias, las dependencias, los navegadores de Playwright y la base de datos migrada y poblada antes de que empiece el agente.

> [!NOTE]
> Puedes ejecutar manualmente el flujo de trabajo desde la pestaña **Actions** con el desencadenador `workflow_dispatch` para comprobar que la configuración funciona.

El flujo de trabajo puede configurar Node.js, instalar las dependencias con `npm ci`, instalar los navegadores de Playwright y ejecutar `npm run db:setup` para migrar y sembrar la base de datos SQLite.

## Importancia de la seguridad

Revisa los permisos del entorno y no otorgues permisos de escritura innecesarios. El token que recibe el agente debe limitarse a las operaciones necesarias. Si el flujo necesita una herramienta o credencial adicional, documenta por qué es necesaria y dónde se utiliza.

## Añade documentación

1. Abre tu repositorio en GitHub.
2. Selecciona la pestaña **Issues**.
3. Busca la incidencia titulada **Code lacks documentation**.
4. Abre la incidencia y selecciónala.
5. En el panel lateral, selecciona **Assign to Copilot**.
6. Confirma que el agente ha creado una solicitud de incorporación de cambios en borrador.
7. Utiliza el panel de agentes para supervisar la sesión mientras trabaja.

## Revisa la solicitud

Cuando el agente termine:

- revisa todos los archivos modificados;
- confirma comentarios TSDoc, convenciones TypeScript y encabezados de archivo;
- ejecuta o valida las comprobaciones necesarias;
- verifica que la solución coincide con el alcance de la incidencia;
- decide si se debe combinar, solicitar cambios o descartar la solución.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-best-practices]: https://docs.github.com/copilot/concepts/agents/cloud-agent/best-practices
