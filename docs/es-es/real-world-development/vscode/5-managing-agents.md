---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Agentes personalizados][previous-lesson] · [Siguiente ejercicio: Iterar sobre el trabajo →][next-lesson]

En el modo agente, Copilot puede explorar el código, proponer cambios, editar archivos y ejecutar comandos de forma autónoma. En VS Code puedes revisar cada diferencia, conservar o rechazar cambios individuales y dirigir la conversación.

En este ejercicio vas a:

- supervisar el trabajo del agente de accesibilidad en tiempo real;
- revisar y aceptar las modificaciones propuestas;
- dirigir la sesión para añadir un modo claro junto al modo de alto contraste.

## Escenario

El agente de accesibilidad está implementando el modo de alto contraste. El equipo de diseño solicita además un interruptor de modo claro para las personas que prefieran una interfaz más clara.

## Supervisa el progreso

1. Vuelve a Copilot Chat.
2. Observa las lecturas, modificaciones y comandos que realiza el agente.
3. Revisa cada diferencia que aparezca:
   - selecciona **Keep** para conservar el cambio;
   - selecciona **Undo** para revertirlo.
4. Si una herramienta solicita permiso para ejecutar un terminal, revisa la operación y aprueba solo lo que estés dispuesto a permitir.
5. Espera a que el agente termine y lee el resumen final.

## Añade el modo claro

Continúa en la misma conversación y envía:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

Revisa cada cambio nuevo. Utiliza **Keep** o **Undo** y, si el agente se desvía del objetivo, deténlo y envía una instrucción aclaratoria.

> [!TIP]
> Continuar una sesión existente es más rápido que empezar una nueva. Utiliza prompts de seguimiento para simplificar CSS, corregir el alcance o ampliar una funcionalidad.

## Revisa el conjunto de cambios

1. Abre el panel **Source Control**.
2. Revisa los archivos modificados.
3. Confirma atributos ARIA, navegación por teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios antes de publicar la solicitud.

## Resumen y próximos pasos

Has supervisado el trabajo del agente, revisado modificaciones individuales y enviado prompts de seguimiento sin perder el contexto. A continuación, [iterarás sobre el trabajo de Copilot][next-lesson], revisarás la solución completa y decidirás los siguientes pasos.

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
