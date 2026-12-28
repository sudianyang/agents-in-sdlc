---
title: "Lección 7: Crear y utilizar un agente de QA"
description: "Crea un agente personalizado de QA que combine los requisitos de la incidencia, el skill quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has utilizado el skill `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado en un navegador. Ahora combinarás esas capacidades en un agente personalizado con un proceso de QA claramente definido.

En esta lección, aprenderás a:

- explorar cómo trabaja un agente personalizado con instrucciones, skills y herramientas MCP.
- crear e inspeccionar un perfil de control de calidad reutilizable.
- seleccionar el agente de QA y revisar sus conclusiones a partir de la incidencia de filtrado.

## Situación

Antes de abrir una pull request (PR), Tailspin Toys quiere una revisión coherente de los requisitos, la calidad del código, las comprobaciones automatizadas, la cobertura de pruebas y el comportamiento en el navegador. Un agente personalizado puede coordinar este proceso de QA y generar un informe reutilizable.

## ¿Qué es un agente personalizado?

Un agente personalizado es una versión especializada de Copilot definida en un perfil de Markdown. El perfil describe su objetivo, sus instrucciones y las herramientas disponibles. En este taller, definirás una función de QA en `.github/agents/qa.agent.md` y la seleccionarás en Copilot CLI.

Las personalizaciones utilizadas tienen funciones distintas. Las instrucciones del repositorio describen los estándares del equipo. El skill `quality-checks` agrupa las comprobaciones repetibles. Playwright MCP proporciona herramientas para el navegador. El perfil de QA indica a Copilot cómo usar esas capacidades para evaluar los requisitos e informar de sus resultados. No sustituye a las demás herramientas ni requiere otra conversación.

## Crea el perfil de QA

Antes de abrir la PR de la función, pide a Copilot que cree un perfil de QA reutilizable. El perfil definirá las comprobaciones que realizará y los límites que debe respetar.

1. Vuelve a tu Codespace y confirma que la conversación del filtrado está en el modo Interactive.
2. Pide al agente predeterminado que cree el nuevo agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecciona el perfil

Antes de utilizar el agente nuevo, revisa su perfil para confirmar que Copilot ha recogido el proceso de QA y los límites previstos. Así evitarás que un perfil incompleto o demasiado amplio cambie la función cuando solo quieres verificarla.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Lee los metadatos de la parte superior. El campo `description` es obligatorio; `name` es opcional, pero al incluirlo el agente tendrá un nombre claro en la interfaz.
3. Lee las instrucciones del perfil y confirma que QA parte de los requisitos, sigue las instrucciones del repositorio, ejecuta el skill `quality-checks` y utiliza Playwright MCP.
4. Confirma que QA presenta pruebas que respaldan sus resultados, pregunta antes de cambiar el código de implementación y no confirma cambios ni abre pull requests.
5. Si al perfil generado le falta alguna de estas responsabilidades o límites, pide al agente predeterminado que lo revise antes de continuar.

## Ejecuta QA para la incidencia

Copilot CLI carga los agentes del proyecto al iniciar una conversación. Reanuda la misma conversación del filtrado después de crear el perfil y, después, selecciona QA para que pueda utilizar la incidencia y las decisiones de planificación que ya están en el contexto.

1. Activa el agente con este mensaje:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como acabas de crear el agente, puede que no aparezca en la lista de agentes disponibles. Está configurado; el comando anterior lo activará.

2. Pide al agente de QA que revise la función:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. El agente de QA empezará a trabajar.
4. Cuando termine, lee el informe que te proporcione.

## Resumen y siguientes pasos

Has añadido una función especializada reutilizable al flujo de trabajo y has revisado sus resultados. En esta lección, has:

- explorado cómo trabaja un agente personalizado con instrucciones, skills y herramientas MCP.
- creado e inspeccionado un perfil de control de calidad reutilizable.
- seleccionado el agente de QA y revisado sus conclusiones a partir de la incidencia de filtrado.

Ya tienes la implementación, la actualización del skill, el perfil de QA, las pruebas y el informe de verificación listos para revisar. A continuación, [los reunirás en una PR de la función y utilizarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
