---
title: "Ejercicio 5: Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando utilizas el modo de agente de GitHub Copilot, este trabaja de forma autónoma: explora la base de código, propone cambios, edita archivos y ejecuta comandos. Como el trabajo se realiza en tu equipo y en tiempo real, Copilot Chat en VS Code muestra todas las llamadas a herramientas y modificaciones de archivos a medida que ocurren. Puedes revisar cada diff integrado en el chat, aceptar o rechazar cambios concretos y orientar la conversación con mensajes de seguimiento para mejorar o ampliar el trabajo sin salir del editor.

En este ejercicio, aprenderás a:

- supervisar en tiempo real el trabajo del agente de accesibilidad.
- revisar y aceptar las ediciones de archivos propuestas.
- dirigir el agente mientras está trabajando para que añada un selector de modo claro junto al de alto contraste.

## Situación

El agente personalizado de accesibilidad que utilizaste en el [ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño ha hecho otra solicitud: también quiere un selector de modo claro para quienes consideran que el tema predeterminado es demasiado oscuro. En lugar de empezar una conversación desde cero, dirigirás la sesión actual para ampliar el trabajo.

## Supervisa el progreso de Copilot

La vista de Copilot Chat muestra cada paso que realiza el agente: los archivos que explora, los comandos que ejecuta y las ediciones que propone. Cada edición aparece en el chat con un diff y los controles **Keep** y **Undo**.

1. Vuelve a la vista de Copilot Chat desde el ejercicio 4.
2. Mientras trabaja el agente, desplázate por el chat para ver cada llamada a herramienta. Verás lecturas y modificaciones de archivos, y los comandos de terminal cuya ejecución solicite.
3. Cuando el agente proponga una modificación de archivo, el diff aparecerá integrado en el chat:
   - Selecciona **Keep** para aceptar el cambio.
   - Selecciona **Undo** para revertirlo y dejar que el agente lo intente de nuevo.
4. También puedes abrir el indicador **Files changed** en la parte superior del chat para ver todos los archivos modificados por el agente durante la sesión.

> [!NOTE]
> Si una llamada a una herramienta requiere permiso, por ejemplo, para ejecutar un comando de terminal, el agente se detendrá y mostrará la opción **Allow**. Aprueba únicamente los comandos que te parezcan adecuados.

5. Espera a que el agente termine de implementar el modo de alto contraste. Deberías ver un mensaje final con un resumen de los cambios.

## Pide al agente que añada un modo claro

Ahora que está listo el modo de alto contraste, ampliarás la misma conversación para añadir un selector de modo claro. Como continuarás en la misma sesión de chat, el agente conservará el contexto de su trabajo anterior, incluidos los componentes que ha modificado, el enfoque de estilo y el patrón de almacenamiento local.

1. En el campo de entrada de Copilot Chat, envía este mensaje de seguimiento:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. El agente continuará donde lo dejó, explorará los cambios existentes y propondrá modificaciones para el modo claro.
3. Revisa cada nuevo cambio a medida que aparezca, como hiciste con el modo de alto contraste. Utiliza **Keep** o **Undo** para cada diff.
4. Si el agente toma un rumbo que no quieres —por ejemplo, si intenta reorganizar la interfaz de los selectores de una forma que no te convence—, detenlo con el botón **Stop** junto al campo de entrada y envíale un mensaje para aclarar la petición.

> [!TIP]
> Dirigir una sesión en curso es más rápido que empezar de nuevo. Utiliza mensajes de seguimiento para pedir ajustes («simplifica el CSS: utiliza variables CSS en lugar de duplicar selectores»), corregir el rumbo («no añadas un tercer selector; integra el modo claro en el panel de configuración existente») o ampliar el alcance («añade también atajos de teclado para ambos selectores»).

## Revisa los archivos modificados

Antes de confirmar el trabajo, revisa rápidamente todos los archivos modificados por el agente.

1. Abre la vista **Source Control** de VS Code.
2. Revisa la lista completa de archivos modificados. Deberías ver cambios en componentes de Astro, estilos y las pruebas relacionadas.
3. Abre algunos de los archivos y revisa los diffs. Confirma que se aplican los patrones de accesibilidad del agente personalizado: atributos ARIA, navegación con teclado, HTML semántico y preferencias guardadas en el almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios desde el panel Source Control. Los publicarás en [la siguiente lección][next-lesson].

## Resumen y siguientes pasos

Has utilizado el modo de agente de Copilot Chat para supervisar y dirigir una sesión en curso: has revisado cada cambio de archivo, lo has aceptado o rechazado y has enviado mensajes de seguimiento para ampliar el trabajo sin perder el contexto.

En esta lección, has aprendido a:

- supervisar el trabajo del agente en tiempo real.
- aceptar y rechazar modificaciones individuales de archivos.
- dirigir una sesión en curso con mensajes de seguimiento.

En la [siguiente lección][next-lesson], publicarás el trabajo de accesibilidad en una pull request y revisarás los cambios que ha generado el agente personalizado local durante el laboratorio.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Utilizar el modo de agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
