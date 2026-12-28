---
title: "Lección 3: Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia e Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos por añadir una pequeña función al proyecto. Sin embargo, los cambios más grandes requieren un proceso más sólido. GitHub Copilot CLI está diseñado para trabajar con el flujo de trabajo existente de una organización y ayudarnos a crear lo que necesitamos de la forma adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso habitual de desarrollo con agentes: partirás de una incidencia para crear una función, comprobarás que el código es válido y que la función se comporta como se espera y, por último, la fusionarás correctamente en el proyecto.

> [!NOTE]
> A medida que avances en el flujo de trabajo de esta función, utilizarás la misma conversación y rama. Normalmente usarías ramas o pull requests distintas para cada tipo de archivo, pero aquí simplificaremos el proceso para centrarnos en los conceptos principales.

En esta lección, aprenderás a:

- iniciar una conversación nueva de Copilot desde una incidencia de GitHub.
- definir los requisitos en el modo Plan.
- implementar la función con el modo Autopilot.
- revisar el código.
- validar la función manualmente en un navegador reenviado.

Mientras avanzas con esta función, actualizarás las instrucciones del repositorio, personalizarás el skill existente `quality-checks`, añadirás la validación de MCP, crearás un agente de QA y abrirás la PR de la función.

## Situación

El catálogo de Tailspin Toys no deja de crecer y los visitantes necesitan filtrar los juegos por categoría y editor. La incidencia del backlog describe la función, pero antes de empezar a programarla hay que acordar algunos detalles, como la combinación de categorías. Usarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación con límites definidos mediante Autopilot.

## Información de contexto

Incorporar agentes de programación con IA al flujo de desarrollo no cambia los principios básicos; al contrario, hace que sean aún más importantes. La mayoría de los desarrolladores siguen un proceso parecido a este:

1. Partir de una incidencia registrada que describa el trabajo necesario.
2. Crear un plan para decidir qué hay que desarrollar.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validarlo.
5. Validar manualmente la nueva funcionalidad.
6. Crear una pull request (PR).
7. Cuando se haya revisado el código y se hayan superado las comprobaciones de integración continua, fusionar el código.

> [!NOTE]
> Los detalles concretos dependerán del equipo y de la organización, pero la mayoría de los procesos se parecerán al que acabamos de describir.

Seguir este proceso estándar permite asegurarse de que el código generado por IA cumple los requisitos y pasa por el mismo proceso de revisión que el código escrito manualmente.

## Modos de conversación

El **modo de conversación** determina el nivel de autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar de modo:

- **Interactive**: tú y el agente trabajáis en equipo. El agente propone cambios y espera a que le indiques cómo continuar.
- **Plan**: primero crea un plan y no puede modificar los archivos del proyecto.
- **Autopilot**: trabaja de forma autónoma, escribe código, ejecuta pruebas e itera hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y, después, usa Autopilot para implementarlo.

## Empieza por la incidencia

Antes de empezar a trabajar en el filtrado, vuelve a tu Codespace y comprueba que el repositorio y el terminal estén listos.

1. Vuelve a tu Codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que se ha fusionado la PR de la valoración con estrellas.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para trabajar en el filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Usa las flechas para seleccionar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia al mensaje y volver a la pestaña **Session**.

Observa que el mensaje ahora empieza por `#7` (o por un número parecido). El símbolo `#` permite incluir una incidencia o pull request (PR) de GitHub en el contexto.

## Planifica la función de filtrado

La planificación permite definir el enfoque de implementación de una función o una tarea antes de asignársela a Copilot. Dedica algo de tiempo a planificar las tareas complejas. Cambiemos al modo Plan y pidamos a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Comprueba que el indicador bajo el mensaje muestra **Plan**.
2. Después de la referencia a la incidencia que has añadido en el paso anterior, introduce el siguiente mensaje:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot empezará a elaborar el plan. Primero explorará el proyecto y, después, determinará el mejor enfoque.

3. Mientras trabaja, puede que Copilot te haga preguntas sobre el funcionamiento del filtrado. Respóndelas según tus preferencias. ¡No hay respuestas incorrectas!
4. Cuando termine el plan, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para ampliarlo.
5. Desplázate por el plan para revisarlo.
6. Pide a Copilot que revise cualquier parte del plan que no refleje tus decisiones.

## Aprueba Autopilot

Una vez redactado y revisado el plan, es el momento de implementarlo. Deja que Copilot se encargue del trabajo con el modo Autopilot.

Autopilot permite a Copilot seguir iterando hasta que considere que ha completado la tarea.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con un nombre similar de la versión instalada.
2. Comprueba que el indicador bajo el mensaje muestra **Autopilot**.
3. Observa cómo Copilot sigue el plan acordado, genera código y ejecuta pruebas.

> [!NOTE]
> Al aprobar el plan, puede que la implementación empiece de inmediato. Revísalo primero. Si Copilot informa de que faltan dependencias o de que hay un conflicto de puertos, resuelve el problema de configuración antes de dar por terminadas las comprobaciones.

## Revisa y verifica la implementación

Una vez generado el código, debes revisarlo antes de fusionarlo, como cualquier otro código. Revisemos el código y ejecutemos el sitio para confirmar que todo tiene el aspecto esperado.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactive. Comprueba que el indicador ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` e inspecciona la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y con las decisiones que tomaste durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista del diff.
5. Revisa los resultados de las comprobaciones del proyecto y pide a Copilot que corrija los errores.

## Explora la nueva funcionalidad

De acuerdo, el código parece correcto, pero ¿funciona? Iniciemos la aplicación, como antes, y abramos el sitio mediante el puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editor y las combinaciones que acordaste en el plan.
4. Confirma que el comportamiento de restablecimiento y de resultados vacíos coincide con la incidencia y con tus decisiones.
5. Vuelve a tu Codespace y pide a Copilot que detenga el servidor de desarrollo que ha iniciado.

## Resumen y siguientes pasos

Has utilizado varios modos de conversación para crear y revisar una función. En esta lección, has:

- iniciado una conversación nueva de Copilot desde una incidencia de GitHub.
- definido los requisitos en el modo Plan.
- implementado la función con el modo Autopilot.
- revisado el código.
- validado la función manualmente en un navegador reenviado.

A continuación, veremos cómo conseguir que el código siga las prácticas documentadas [mediante instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
