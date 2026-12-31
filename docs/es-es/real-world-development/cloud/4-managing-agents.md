---
title: "Ejercicio 4 - Gestionar sesiones de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Agentes personalizados][previous-lesson] · [Siguiente ejercicio: Iterar sobre el trabajo →][next-lesson]

El panel de agentes permite supervisar las tareas asignadas al agente cloud, revisar el progreso y dirigir una sesión cuando sea necesario.

En este ejercicio vas a:

- supervisar la sesión del agente;
- revisar los cambios propuestos;
- enviar orientación adicional si la solución se desvía del requisito.

## Supervisa el progreso

1. Abre el panel de agentes de GitHub.
2. Selecciona la sesión creada para la incidencia de accesibilidad.
3. Sigue su actividad, las herramientas utilizadas y los archivos modificados.
4. Revisa las solicitudes de aclaración o aprobación que presente.

El panel puede mostrar el contenido de la sesión mientras está en ejecución y después de finalizar. Utiliza esta vista para entender qué exploró el agente y qué decisiones tomó.

## Añade orientación

Si la implementación no coincide con el requisito, añade un comentario o continúa la sesión con una instrucción clara. Conserva el alcance acotado:

- indica qué comportamiento no coincide;
- describe qué debe conservarse;
- especifica qué cambio se espera;
- señala las comprobaciones que deben ejecutarse.

> [!NOTE]
> Una sesión de agente puede continuar trabajando mientras revisas otras tareas. No obstante, debes validar el resultado final antes de autorizar una combinación.

## Revisa el conjunto de cambios

Cuando el agente termine, abre la solicitud creada y recorre los archivos modificados. Confirma que se han aplicado los patrones de accesibilidad: atributos ARIA, navegación por teclado, HTML semántico y persistencia mediante almacenamiento local.

## Proporciona instrucciones de seguimiento

Si necesitas corregir el rumbo, usa comentarios específicos. Indica qué archivo o comportamiento debe cambiar, qué resultado debe producirse y qué comprobación debe confirmar el ajuste. Evita instrucciones ambiguas como «mejora esto»; acota el trabajo para que el agente pueda verificarlo.

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
