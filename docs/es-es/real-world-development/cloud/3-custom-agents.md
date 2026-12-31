---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Agente cloud][previous-lesson] · [Siguiente ejercicio: Gestionar agentes →][next-lesson]

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes especializados para tareas o ámbitos concretos dentro del flujo de desarrollo. Se definen mediante archivos Markdown en `.github/agents` y permiten reunir responsabilidades, instrucciones y buenas prácticas.

Los agentes personalizados tienen su propia ventana de contexto y pueden utilizar habilidades como parte de su trabajo. Un agente personalizado es el trabajador; las habilidades son herramientas reutilizables que puede utilizar.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Prueba e itera hasta encontrar el diseño adecuado para tus entornos y escenarios.

## Escenario

Tailspin Toys quiere que su plataforma sea accesible para todas las personas. El equipo ha solicitado un modo de alto contraste que se pueda activar y desactivar. Como la accesibilidad es crítica, utilizarás un agente personalizado para implementar la funcionalidad.

## Revisa el agente de accesibilidad

El proyecto ya incluye un agente personalizado de accesibilidad.

1. Vuelve a tu codespace y abre `.github/agents/accessibility.md`.
2. Observa el frontmatter YAML y los campos `name` y `description`.
3. Revisa las responsabilidades principales, las buenas prácticas de accesibilidad, los ejemplos de HTML, CSS y JavaScript y los errores comunes.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios.

## Crea y asigna una incidencia

1. Navega hasta tu repositorio en GitHub.
2. Selecciona **Issues**.
3. Selecciona **New issue** y después **Blank issue**.
4. Define el título: `Add high contrast mode to website`.
5. Define la descripción:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

6. Selecciona **Create**.
7. En el panel lateral, selecciona **Assign to Copilot**.
8. Selecciona **Accessibility agent** en la lista.
9. Selecciona **Assign**.
10. El agente comenzará a trabajar en segundo plano.

## Resumen y próximos pasos

Has revisado cómo los agentes personalizados pueden codificar la experiencia y los estándares del equipo. A continuación, supervisarás y dirigirás la sesión del agente desde el panel de agentes.

## Recursos

- [Acerca de los agentes personalizados][custom-agents-concept]
- [Crear agentes personalizados en el IDE][custom-agents-ide]
- [Concepto de habilidades de agente][agent-skills-concept]

[custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
