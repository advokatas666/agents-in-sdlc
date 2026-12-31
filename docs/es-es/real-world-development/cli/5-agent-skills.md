---
title: "Lección 5 - Personalizar y utilizar una habilidad quality-checks"
description: "Explora la habilidad existente quality-checks, personaliza el formato de su informe y úsala para validar el filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Escribir código es solo una parte del trabajo. Ya hemos comprobado que el código funciona manualmente y hemos usado los archivos de instrucciones para garantizar que sigue nuestros estándares. ¿Qué ocurre con las pruebas, el lint y las demás partes de integración continua (CI)?

Para este tipo de tareas, las **habilidades de agente** son la opción adecuada. Las habilidades ayudan a Copilot a comprender cómo ejecutar operaciones como estas.

En esta lección, vas a:

- explorar la habilidad existente `quality-checks`;
- personalizar el formato de los resultados;
- recargar y ejecutar la habilidad.

## Escenario

Tailspin Toys utiliza la habilidad `quality-checks` para las pruebas unitarias, el lint y las comprobaciones de tipos. El equipo quiere mejorar el informe para que los resultados sean más fáciles de leer.

## Instrucciones, scripts y recursos

Las habilidades de agente agrupan instrucciones reutilizables, scripts ejecutables y recursos de apoyo que un agente carga bajo demanda. En esencia, son una carpeta con el nombre de la habilidad y un archivo Markdown llamado `SKILL.md`. El Markdown contiene frontmatter con un nombre y una descripción que indican qué hace la habilidad y cuándo debe llamarse. La carpeta también puede contener subcarpetas con scripts y otros recursos.

> [!NOTE]
> Las carpetas y los archivos adicionales no son obligatorios. La habilidad `quality-checks` de Tailspin Toys solo contiene `SKILL.md`, porque utiliza los comandos existentes del proyecto.

Las habilidades pueden residir en `.github/skills` de un proyecto para convertirse en un recurso compartido por el equipo o en `~/.copilot/skills`, dentro de la carpeta de habilidades del usuario.

## Explora la habilidad

Explora la habilidad creada por el equipo de Tailspin Toys para ejecutar pruebas unitarias, lint y comprobaciones de tipos.

1. Vuelve a tu Codespace y abre `.github/skills/quality-checks/SKILL.md`.
2. Lee los campos `name` y `description` del principio. La descripción ayuda a Copilot a entender cuándo debe invocar la habilidad.
3. Lee las instrucciones y observa cómo guían a Copilot durante las pruebas y el lint.
4. Fíjate en que la habilidad todavía no contiene una sección **Results output formatting**.

## Ejecuta la habilidad antes de modificarla

Las habilidades se pueden invocar directamente desde Copilot CLI o mediante lenguaje natural.

1. Vuelve a la conversación de filtrado en modo Interactive.
2. Utiliza este prompt:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Observa el informe final.

## Personaliza el informe

Queremos un informe mejor que indique qué se ejecutó, si tuvo éxito y qué comunicaron las herramientas.

1. Abre `.github/skills/quality-checks/SKILL.md`.
2. Añade al final la siguiente sección:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. Guarda el archivo.

## Ejecuta la habilidad actualizada

1. Recarga las habilidades sin reiniciar la conversación:

   ```plaintext
   /skills reload
   ```

2. Utiliza exactamente el mismo prompt de antes:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Observa el informe final y compáralo con el primero.

## Resumen y próximos pasos

Has personalizado y utilizado una habilidad de agente existente:

- exploraste la habilidad `quality-checks` para las pruebas unitarias, el lint y las comprobaciones de tipos;
- personalizaste el formato de sus resultados;
- recargaste y ejecutaste la habilidad.

Ese cambio acompañará al filtrado en la solicitud de incorporación de cambios de la funcionalidad. A continuación, permitirás que Copilot interactúe directamente con el sitio mediante el [servidor MCP de Playwright][next-lesson].

## Más ejemplos de habilidades

- [Especificación de Agent Skills][skill-spec]
- [Flujo de contribución: `make-repo-contribution`][contribution-example]
- [Documentos de requisitos: `prd`][prd-example]
- [Diagramas y script de exportación: `drawio`][drawio-example]
- [Pruebas de navegador: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
