---
title: "Lección 4 - Guiar a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es clave al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta, esa orientación debe estar disponible para Copilot. Los [archivos de instrucciones][instruction-files] describen no solo *qué* código quieres, sino también *cómo* debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones que Copilot utilizó, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección, vas a:

- explorar cómo llegan al agente las instrucciones del repositorio y los archivos de instrucciones con ámbito por ruta;
- actualizar el archivo de instrucciones para garantizar el cumplimiento de los estándares de código;
- observar el impacto de los archivos de instrucciones en el código.

## Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas de desarrollo:

- Los comentarios deben explicar la intención y las decisiones no evidentes, no repetir el código.
- Las funciones exportadas en `db/` y `src/lib/` deben documentar su finalidad, parámetros y valores de retorno con TSDoc/JSDoc, incluida una base de datos inyectada en `db` cuando corresponda.
- Los componentes reutilizables de Astro deben documentar los contratos de sus `Props`, y los comentarios deben mantenerse actualizados cuando cambie el código relacionado.
- Deben conservarse las orientaciones existentes de formato y lint.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de desarrollo y tus requisitos. Puedes crear instrucciones para todo el repositorio o para tipos de archivos concretos.

Existen dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en **todas** las solicitudes del repositorio;
- `.github/instructions/*.instructions.md`, archivos que ofrecen directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Otros formatos e compatibilidad pueden variar según el entorno. Consulta la [referencia de compatibilidad con instrucciones personalizadas][custom-instructions-support] antes de basarte en un formato concreto.

## Explora los archivos de instrucciones personalizadas de este proyecto

1. Vuelve a tu Codespace.
2. En el editor de Codespaces, abre `.github/copilot-instructions.md`.
3. Explora el archivo y observa la descripción breve del proyecto y sus orientaciones de desarrollo.
4. Abre la carpeta `.github/instructions` y explora los archivos disponibles para Astro, Drizzle, pruebas y otros temas.
5. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`, que establece el glob que determina a qué archivos se aplican las instrucciones.
6. Abre `.github/instructions/drizzle.instructions.md` y revisa sus enlaces a otros archivos de instrucciones y a archivos existentes del proyecto.

## Actualiza los archivos de instrucciones según la orientación del equipo

Los archivos existentes son un buen punto de partida, pero todavía hay una brecha. Modifica `copilot-instructions.md` para garantizar que el código TypeScript nuevo incluya comentarios TSDoc.

1. En `.github/copilot-instructions.md`, localiza la sección **Code formatting guidance**, cerca de la línea 35.
2. Añade la siguiente viñeta al final:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

El archivo se guardará automáticamente.

## Utiliza la orientación actualizada

Copilot CLI carga las instrucciones del repositorio al iniciar una conversación. Después de guardar las instrucciones actualizadas, sal de la conversación y vuelve a ella para que Copilot empiece con la nueva orientación sin perder el contexto de la funcionalidad.

1. Si la conversación de filtrado sigue abierta, introduce `/exit` para cerrarla.
2. Desde la raíz del repositorio, en la rama `game-filters-cli`, reanuda la conversación guardada:

   ```bash
   copilot --resume
   ```

3. Pide a Copilot que aplique la orientación actualizada:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Introduce `/diff` y revisa los archivos TypeScript modificados. Confirma que los comentarios TSDoc recién generados explican el código con precisión.

## Resumen y próximos pasos

Has explorado cómo Copilot CLI obtiene contexto de los archivos de instrucciones y aplicado un nuevo estándar a tu funcionalidad. En concreto:

- exploraste cómo las instrucciones del repositorio y los archivos con ámbito por ruta llegan al agente;
- actualizaste el archivo de instrucciones para garantizar el cumplimiento de los estándares de código;
- observaste el impacto de las instrucciones en el código.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson] para ejecutar las comprobaciones y las pruebas de forma coherente.

## Recursos

- [Añadir instrucciones personalizadas a Copilot CLI][instruction-files]
- [Compatibilidad con instrucciones personalizadas][custom-instructions-support]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot: una colección de archivos de instrucciones y otros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[awesome-copilot]: https://awesome-copilot.github.com/
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
