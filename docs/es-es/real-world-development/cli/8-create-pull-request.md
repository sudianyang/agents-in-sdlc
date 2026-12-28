---
title: "Lección 8: Crear y fusionar la PR de la función"
description: "Revisa conjuntamente el filtrado, las instrucciones, la actualización del skill, el perfil de QA y las pruebas. Después, crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la actualización del skill, el perfil de control de calidad (QA) y las pruebas están guardados en una misma rama. Es el momento de revisarlos conjuntamente y abrir una pull request. Tú mismo fusionaste la pull request (PR) de las valoraciones con estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente dividiríamos la función, las actualizaciones de las instrucciones, la actualización del skill y el agente de QA en varias PR. Para agilizar el taller, has mantenido todo el flujo de trabajo del filtrado y de calidad en una sola conversación y rama, y todo ese trabajo se incluirá en esta PR.

En esta lección, aprenderás a:

- entender qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión.
- inspeccionar el cambio completo de la función y las pruebas de verificación.
- crear la PR del filtrado.
- habilitar Agent Merge solo después de la revisión y confirmar que la PR se ha fusionado.

## Situación

Durante el flujo de trabajo del filtrado, has utilizado Copilot para planificar, implementar y verificar una función. Ahora Tailspin Toys quiere automatizar el trabajo restante de la PR y dejar la autorización de la fusión en manos del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para integrar una pull request. Cuando lo habilitas, Copilot se ocupa de los impedimentos de la PR —por ejemplo, corrige las comprobaciones de integración continua (CI) que han fallado, responde a comentarios de revisión y vuelve a establecer la base cuando es necesario— y, después, habilita la fusión automática de GitHub si el repositorio lo permite.

Hasta ahora, tú mismo seleccionabas **Merge pull request**. Agent Merge puede encargarse de ello. Revisa el trabajo y confirma que está listo antes de habilitar Agent Merge.

## Utiliza Agent Merge para gestionar la PR

Ya has creado todo el código. Revisémoslo conjuntamente, creemos la PR y dejemos que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el cuadro de diálogo del agente con `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una PR con el comando `/pr create`.
5. Activa la fusión de agentes con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todas las comprobaciones se hayan superado, realizará la fusión.
7. Comprueba que Copilot muestre un mensaje parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite las aprobaciones obligatorias, la protección de ramas, las colas de fusión, la configuración del repositorio ni los permisos que falten. Si el proceso se bloquea, lee el motivo indicado y completa manualmente la fusión revisada cuando el repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varios pasos del proceso de desarrollo, como generar, probar y validar código, y ahora también gestionar la pull request. En esta lección, has:

- aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión.
- inspeccionado el cambio completo de la función y las pruebas de verificación.
- creado la PR del filtrado.
- habilitado Agent Merge solo después de la revisión y confirmado que la PR se ha fusionado.

A continuación, [explorarás otros comandos slash útiles de Copilot CLI][next-lesson] para gestionar el contexto y los modelos, compartir sesiones y delegar tareas opcionalmente en la nube.

## Recursos

- [Gestionar pull requests con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
