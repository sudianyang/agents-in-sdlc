---
title: "Lección 5: Personalizar y utilizar un skill de comprobaciones de calidad"
description: "Explora el skill quality-checks existente, personaliza el formato del informe y utilízalo para validar el filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Programar implica mucho más que escribir código. Ya hemos comprobado manualmente que el código funciona y utilizado archivos de instrucciones para asegurarnos de que sigue nuestros estándares. Pero ¿qué ocurre con las pruebas, el lint y el resto de los aspectos de la integración continua (CI)?

Para estas tareas, los **agent skills** son la mejor opción. Ayudan a Copilot a entender cómo ejecutar correctamente operaciones como estas.

En esta lección, aprenderás a:

- explorar el skill existente `quality-checks`.
- personalizar el formato de sus resultados.
- volver a cargar y ejecutar el skill.

## Situación

Tailspin Toys utiliza el skill `quality-checks` para ejecutar pruebas unitarias, lint y comprobaciones de tipos. El equipo quiere mejorar el informe para que los resultados sean más fáciles de leer.

## Instrucciones, scripts y recursos

Los agent skills agrupan instrucciones de tareas reutilizables, scripts ejecutables y recursos complementarios que un agente carga cuando los necesita. En esencia, son carpetas con el nombre del skill y un archivo Markdown llamado `SKILL.md`. El Markdown incluye metadatos con un nombre y una descripción que definen el skill, una descripción general de su función y directrices que indican cuándo debe utilizarse. La carpeta también puede contener subcarpetas con scripts y otros recursos.

> [!NOTE]
> Los archivos y las carpetas adicionales son opcionales. El skill `quality-checks` de Tailspin Toys solo contiene `SKILL.md`, ya que utiliza los comandos existentes del proyecto.

Los skills pueden estar en la carpeta `.github/skills` del proyecto para compartirlos y reutilizarlos como recursos del repositorio, o en la carpeta global de skills del usuario `~/.copilot/skills`.

## Explora el skill

Exploremos el skill que ha creado el equipo de Tailspin Toys para ejecutar pruebas unitarias, lint y comprobaciones de tipos: `quality-checks`.

1. Vuelve a tu Codespace. En el editor de Codespaces, abre `.github/skills/quality-checks/SKILL.md`.
2. Lee los campos `name` y `description` de la parte superior. La descripción ayuda a Copilot a determinar cuándo utilizar el skill.
3. Lee las instrucciones y observa cómo guían a Copilot durante las pruebas y el lint.
4. Fíjate en que el skill todavía no incluye una sección **Results output formatting**.

## Ejecuta el skill antes de realizar cambios

Puedes invocar los skills directamente desde Copilot CLI o utilizar lenguaje natural. Pidamos a Copilot que ejecute las tres comprobaciones del skill.

1. Vuelve a la conversación del filtrado en modo Interactive.
2. Envía este mensaje:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Lee el informe final.

## Personaliza el informe

Queremos mejorar el informe para que indique qué se ha ejecutado, si se ha superado y qué han comunicado las herramientas. Actualicemos el skill para que genere ese tipo de informe.

1. Vuelve a `.github/skills/quality-checks/SKILL.md`.
2. Añade esta sección al final del archivo:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. El archivo se guarda automáticamente.

## Ejecuta el skill actualizado

Ya hemos hecho el cambio. Veamos el resultado. Copilot CLI puede volver a cargar los skills editados sin reiniciar la conversación.

1. Introduce:

   ```plaintext
   /skills reload
   ```

2. Envía exactamente el mismo mensaje que antes:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Lee el informe final y compáralo con el primero.

## Resumen y siguientes pasos

Has personalizado y utilizado un skill de agente existente. En esta lección, has:

- explorado el skill `quality-checks` para ejecutar pruebas unitarias, lint y comprobaciones de tipos.
- personalizado el formato de sus resultados.
- vuelto a cargar y ejecutar el skill.

Ese cambio formará parte de la PR del filtrado. A continuación, permitirás que Copilot interactúe directamente con el sitio [mediante el servidor MCP de Playwright][next-lesson].

## Más ejemplos de skills

Estos ejemplos de la comunidad son referencias, no tareas adicionales:

- [Especificación de Agent Skills][skill-spec]
- [Flujo de contribución: `make-repo-contribution`][contribution-example]
- [Documentos de requisitos: `prd`][prd-example]
- [Diagramas y script de exportación incluido: `drawio`][drawio-example]
- [Pruebas del navegador: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
