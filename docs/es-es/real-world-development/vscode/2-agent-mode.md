---
title: "Ejercicio 2 - Añadir nueva funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Instrucciones personalizadas][previous-lesson] · [Siguiente ejercicio: MCP y Playwright →][next-lesson]

El modo agente permite que Copilot actúe de forma más autónoma en tu IDE. Puede explorar la estructura del proyecto, realizar cambios coordinados, ejecutar pruebas y corregir automáticamente los errores detectados.

> [!NOTE]
> El modo agente y el agente cloud ofrecen experiencias distintas. El modo agente trabaja en tu IDE y proporciona ciclos de revisión rápidos. El agente cloud trabaja de forma asincrónica mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio vas a:

- explorar cómo el modo agente localiza los archivos relevantes y realiza cambios coordinados;
- implementar una funcionalidad a través de la interfaz y la capa de datos;
- revisar los cambios y las pruebas antes de confirmar.

## Escenario

A medida que crece el listado de juegos, los usuarios necesitan filtrar por categoría y editorial. Ya existe un helper de editoriales y ahora completarás el trabajo restante en la capa de datos, la interfaz y las pruebas.

## Ejecuta el sitio

1. Vuelve a tu codespace y asegúrate de estar en `main`.
2. Crea una rama nueva:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicia el sitio:

   ```bash
   npm run dev
   ```

4. Abre el enlace `http://localhost:4321` mostrado en el terminal.

> [!NOTE]
> Tailspin Toys es una única aplicación Astro. Renderiza HTML estático y consulta una base de datos SQLite local mediante Drizzle ORM. Los helpers reutilizables viven en `src/lib/` y la interactividad utiliza scripts Astro con API DOM estándar.

## Explora el backlog con Copilot

> [!TIP]
> Abre Copilot Chat, selecciona **New Chat** y empieza una conversación nueva.

1. Selecciona **Agent** en la lista de agentes.
2. Selecciona un modelo disponible, como **Claude Sonnet 4.5** si está disponible.
3. Pide a Copilot que muestre el backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Revisa la lista y las prioridades que genere Copilot.

> [!CAUTION]
> Las respuestas de los modelos pueden variar. El modelo indicado en el taller ayuda a obtener resultados más coherentes, pero las recomendaciones de IA siguen siendo probabilísticas.

## Revisa los archivos de instrucciones

Antes de generar código, revisa el archivo de instrucciones de interfaz:

1. Abre `.github/instructions/ui.instructions.md`.
2. Observa la arquitectura, los principios de diseño, pruebas y accesibilidad, y los enlaces a instrucciones específicas para Astro, Tailwind CSS y Drizzle.

Los archivos de instrucciones pueden enlazar otros archivos e recursos del proyecto mediante rutas relativas a su ubicación.

## Implementa el filtrado

1. Continúa en la conversación actual o abre una nueva.
2. Añade el archivo de instrucciones `ui` como contexto.
3. Mantén seleccionado **Agent** y el modelo elegido.
4. Envía:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Observa cómo Copilot explora el proyecto, localiza los archivos de datos e interfaz y modifica las pruebas.
6. Cuando se solicite, permite las ejecuciones de pruebas necesarias.
7. Revisa las diferencias generadas y la salida de las pruebas.
8. Abre el sitio y prueba la nueva funcionalidad.
9. Selecciona **Keep** solo después de confirmar que el código y el comportamiento son correctos.

> [!CAUTION]
> Revisa siempre el código que genera Copilot o cualquier otra herramienta de IA.

## Resumen y próximos pasos

Has utilizado el modo agente para explorar el proyecto, identificar los archivos relevantes, realizar cambios coordinados y ejecutar las pruebas. Ahora [probarás la funcionalidad con el servidor MCP de Playwright][next-lesson] antes de abrir una solicitud de incorporación de cambios.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
