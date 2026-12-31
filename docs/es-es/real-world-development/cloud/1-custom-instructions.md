---
title: "Ejercicio 1 - Instrucciones personalizadas (agente cloud)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Agente cloud de Copilot →][next-lesson]

El contexto es clave al trabajar con IA generativa. Si una tarea debe hacerse de una forma concreta — o si Copilot debe conocer información de contexto — debes asegurarte de que ese contexto esté disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación para que Copilot entienda no solo qué quieres que haga, sino cómo quieres que lo haga.

En este ejercicio vas a:

- explorar cómo llegan a Copilot el contexto específico del proyecto, las directrices de desarrollo y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos de instrucciones con ámbito por ruta;
- añadir un nuevo estándar global al repositorio en `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los recorridos de VS Code y CLI, aquí no ejecutarás un prompt de comparación antes/después: el agente cloud de Copilot trabaja de forma asincrónica en incidencias de GitHub, así que el impacto es más difícil de demostrar en tiempo real. Verás la influencia del archivo de instrucciones más adelante, al revisar las solicitudes de incorporación de cambios que produzca el agente.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas de desarrollo. Entre ellos se incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe tener un tema oscuro y una apariencia moderna.
- Debe añadirse documentación al código en forma de comentarios TSDoc.
- Debe añadirse un bloque de comentarios al principio de cada archivo que describa su propósito.

Gracias a los archivos de instrucciones, te asegurarás de que Copilot tenga la información correcta para realizar las tareas de acuerdo con las prácticas indicadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, de modo que pueda comprender mejor tu estilo de desarrollo y tus requisitos. Puedes crear instrucciones para todo el repositorio o para tipos de archivo concretos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en **todas** las solicitudes del repositorio. Debe contener información a nivel de proyecto, como la pila tecnológica, una visión general de lo que se construye, buenas prácticas y orientaciones globales.
- `.github/instructions/*.instructions.md`, archivos que pueden proporcionar directrices para lenguajes concretos, como TypeScript o Astro, o para tareas como crear un componente de interfaz o un conjunto nuevo de pruebas unitarias.

> [!NOTE]
> En tu IDE, los archivos de instrucciones solo se utilizan para generar código en Copilot Chat, no para las funciones de finalización ni las sugerencias de siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente cloud de Copilot utilizan tanto los archivos a nivel de repositorio como los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.
>
> Finalmente, Copilot admite otros formatos de instrucciones, incluidos AGENTS.md y CLAUDE.md.

### Buenas prácticas para gestionar archivos de instrucciones

- Mantén las instrucciones de `copilot-instructions.md` centradas en orientaciones a nivel de proyecto, como una descripción de lo que se construye, la estructura del proyecto y los estándares globales.
- Utiliza archivos `*.instructions.md` para proporcionar instrucciones específicas según el tipo de archivo (pruebas unitarias, componentes Astro, capa de datos) o la tarea.
- Utiliza lenguaje natural y directrices claras. Añade ejemplos de cómo debe o no debe verse el código.

## Explora los archivos de instrucciones personalizadas de este proyecto

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y fíjate en las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions` y revisa las instrucciones disponibles para Astro, Drizzle, pruebas y otros temas.
4. Abre `.github/instructions/unit-tests.instructions.md` y fíjate en el campo `applyTo`.
5. Abre `.github/instructions/drizzle.instructions.md` y sigue sus enlaces a otros archivos de instrucciones y a archivos existentes del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** documenta los estándares del proyecto, pero todavía no exige documentación dentro del código. En los pasos siguientes añadirás reglas para comentarios TSDoc y encabezados de comentarios a nivel de archivo.

## Añade un nuevo estándar global

1. Desde el terminal del codespace, crea y cambia a una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abre `.github/copilot-instructions.md`.
3. Localiza la sección **Code formatting requirements**, cerca de la línea 27.
4. Añade debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Guarda el archivo y confirma los cambios en la rama.

## Siguiente paso

Continúa con el [Ejercicio 2 - Agente cloud de GitHub Copilot][next-lesson].

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
