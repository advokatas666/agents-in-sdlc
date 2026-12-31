---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Utiliza Plan para acordar un enfoque, Autopilot para crear el filtrado desde una incidencia y modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos añadiendo una funcionalidad pequeña al proyecto. Los cambios mayores requieren un proceso más sólido. GitHub Copilot CLI está diseñado para integrarse con el flujo existente de una organización y ayudarte a crear lo correcto de la manera adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso típico dirigido por agentes: partirás de una incidencia para generar una nueva funcionalidad, comprobarás que el código es válido, confirmarás el comportamiento de la funcionalidad y, finalmente, la combinarás.

> [!NOTE]
> Utilizarás la misma conversación y rama mientras avanzas por el flujo de trabajo de la funcionalidad. Normalmente tendrías ramas o solicitudes de incorporación de cambios distintas para distintos tipos de archivos, pero usaremos este atajo para centrarnos en los conceptos principales.

En esta lección, vas a:

- iniciar una conversación nueva de Copilot desde una incidencia de GitHub;
- definir los requisitos en modo Plan;
- implementar la nueva funcionalidad con el modo Autopilot;
- revisar el código;
- validar la funcionalidad manualmente en un navegador reenviado.

## Escenario

El catálogo de Tailspin Toys está creciendo y los visitantes necesitan reducir los juegos por categoría y editorial. La incidencia del backlog describe la funcionalidad, pero detalles como la combinación de categorías requieren acuerdo antes de desarrollar. Utilizarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Antecedentes

Introducir agentes de programación con IA en el flujo de desarrollo no cambia los fundamentos:

1. Empezar desde una incidencia registrada.
2. Crear un plan de lo que hay que desarrollar.
3. Crear y revisar el código.
4. Ejecutar las pruebas.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios.
7. Combinar el código cuando haya sido revisado y cuando superen los procesos de integración continua.

Este enfoque garantiza que el código generado por IA cumpla los requisitos y pase por el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar de modo:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tu entrada antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma, escribe código, ejecuta pruebas y repite el proceso hasta completar la tarea.

Empieza en modo Plan, revisa el plan y, después, utiliza Autopilot para implementarlo.

## Comienza desde la incidencia

1. Vuelve a tu Codespace y asegúrate de que el repositorio y el terminal estén listos.
2. Confirma que la solicitud de incorporación de cambios de la valoración por estrellas esté combinada.
3. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

4. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

5. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
6. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
7. Utiliza las teclas de dirección para seleccionar la incidencia titulada **Allow users to filter games by category and publisher**.
8. Pulsa <kbd>C</kbd> para añadir la incidencia al prompt y volver a la pestaña **Session**.

## Planifica la funcionalidad de filtrado

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar a modo Plan. Confirma que el indicador muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, introduce:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Revisa el plan y amplíalo con <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux).
4. Pide a Copilot que revise cualquier parte que no coincida con tus decisiones.

## Aprueba Autopilot

Con el plan escrito y revisado, es el momento de implementarlo.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con una etiqueta similar.
2. Confirma que el indicador muestra **Autopilot**.
3. Observa cómo Copilot sigue el plan, genera código y ejecuta las pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, por lo que debes revisar el plan primero. Si Copilot informa de dependencias faltantes o un conflicto de puertos, resuelve el problema antes de dar por completas las comprobaciones.

## Revisa y verifica la implementación

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en modo Interactive.
2. Introduce `/diff` y revisa la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explora la nueva funcionalidad

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, editorial y las combinaciones acordadas en el plan.
4. Confirma que las acciones de restablecer y los resultados vacíos coinciden con la incidencia y tus decisiones.
5. Pide a Copilot que detenga el servidor.

## Resumen y próximos pasos

Has utilizado distintos modos de conversación para crear y revisar una funcionalidad:

- iniciaste una conversación desde una incidencia de GitHub;
- definiste los requisitos en modo Plan;
- implementaste la funcionalidad con Autopilot;
- revisaste el código;
- validaste la funcionalidad manualmente en un navegador reenviado.

A continuación, profundizarás en cómo se genera el código y cómo puede seguir prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
