---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Modo agente →][next-lesson]

El contexto es clave al trabajar con IA generativa. Hay varias formas de compartir contexto específico con Copilot. Una de las principales son los [archivos de instrucciones][instruction-files], que permiten indicar cómo debe generarse el código.

En este ejercicio vas a:

- explorar cómo llegan a Copilot el contexto específico del proyecto, las directrices de desarrollo y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos con ámbito por ruta;
- generar el primer fragmento de datos para el filtrado con las instrucciones actuales;
- añadir un nuevo estándar global al repositorio;
- volver a ejecutar el mismo prompt y observar cómo adopta el nuevo estándar el código generado;
- confirmar las instrucciones y el fragmento de filtrado en `main`.

> [!CAUTION]
> El código generado puede diferir de algunos estándares definidos. Copilot no es determinista. El objetivo es observar la tendencia del cambio de comportamiento después de actualizar las instrucciones, no conseguir una salida idéntica carácter por carácter.

## Archivos de instrucciones

### Escenario

Tailspin Toys tiene directrices y requisitos para sus prácticas de desarrollo:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe tener un tema oscuro y una apariencia moderna.
- Debe añadirse documentación al código mediante comentarios TSDoc.
- Debe añadirse al principio de cada archivo un bloque de comentarios que describa su propósito.

### Instrucciones personalizadas

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, enviado a Copilot en todas las solicitudes del repositorio;
- `.github/instructions/*.instructions.md`, utilizados para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> En tu IDE, los archivos de instrucciones solo se utilizan para generar código en Copilot Chat, no para las finalizaciones ni las sugerencias de siguiente edición.

## Explora las instrucciones

1. Abre `.github/copilot-instructions.md`.
2. Revisa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions` y explora las instrucciones disponibles para Astro, Drizzle, pruebas y otros temas.
4. Abre `.github/instructions/unit-tests.instructions.md` y revisa el campo `applyTo`.
5. Abre `.github/instructions/drizzle.instructions.md` y sigue sus enlaces a otros archivos de instrucciones y a archivos existentes del proyecto.

## Añade un nuevo estándar

1. Abre `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, cerca de la línea 27.
3. Añade las siguientes líneas debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo.

## Observa el impacto

Pide a Copilot que actualice el helper de editoriales generado anteriormente:

```plaintext
Update src/lib/publishers.ts to follow the latest documentation conventions in .github/copilot-instructions.md.
```

Revisa el archivo y confirma que ahora contiene comentarios TSDoc y un encabezado de archivo.

## Confirma los cambios

Cuando estés satisfecho, confirma las instrucciones y la base del filtrado en `main` para que Copilot pueda utilizar la orientación actualizada en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede desviarse de los estándares establecidos. Revisa el helper y las diferencias antes de confirmar.

## Resumen

Has explorado cómo Copilot recibe contexto de los archivos de instrucciones y has aplicado un nuevo estándar al proyecto.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
