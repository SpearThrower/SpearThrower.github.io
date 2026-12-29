---
title: "Cómo programar rutinas de Notion Agent: rutinas personales y diferencias con los agentes personalizados"
date: 2026-12-27 18:05:00 +0900
lang: es
translation_key: notion-agent-routines
permalink: /es/posts/notion-agent-routines/
description: "Cómo ejecutar rutinas de Notion Agent a una hora fija, en qué se diferencian de los Custom Agents y qué cuidar con planes, permisos y créditos."
image:
  path: /assets/img/posts/2026-12-27-notion-agent-routines-cover.jpg
  alt: ""
toc: true
hidden: true
---

Para automatizar tareas repetitivas en Notion, primero hay que distinguir si lo que me encaja es una rutina personal (Routine) o un agente personalizado (Custom Agent) para equipos. La rutina es la automatización más sencilla: el agente de Notion trabaja solo a la hora que se fije. El agente personalizado es como un miembro del equipo con permisos propios y capacidad de reaccionar a eventos.

| Criterio | Llamada directa en el chat | Rutina personal | Agente personalizado |
| --- | --- | --- | --- |
| Inicio | Lo pregunto yo | Hora fijada | Horario y eventos |
| Permisos | Los míos tal cual | Los míos tal cual | Permisos propios |
| Compartir | Solo yo lo veo | No se puede compartir | Todo el equipo |
| Modelo | Se elige en el chat | Fijado en Auto | Se elige a mano |
| Reacción | Cuando hablo yo | A la hora fijada | Cuando se cumple una condición |
| Tarea adecuada | Preguntas puntuales | Repetición personal | Repetición de equipo |

## Qué se puede hacer

Una [rutina](https://www.notion.com/help/set-a-routine-for-notion-agent) es una función que le pone horario al agente de Notion. El agente, que normalmente se mueve cuando yo le hablo, repite solo la misma tarea en el día de la semana y la hora que se han dejado fijados.

Se le puede pedir que resuma cada mañana las actas de reuniones que cambiaron durante la noche, o que ordene la base de datos de tareas cada lunes por la mañana. La documentación oficial pone como ejemplos adecuados para una rutina trabajos que se repiten con regularidad, como el resumen diario y la limpieza semanal.

No hace falta rebuscar menús para crearla. En el chat con el agente de Notion basta con hablarle como «recuérdame» y explicar la tarea y el ciclo, y el agente crea la rutina en el momento.

Todas las rutinas creadas se ven en Library, y allí se editan también las instrucciones y el horario. En móvil también se pueden crear y ejecutar rutinas.

Eso sí, la rutina tiene una cerca clara. Como pertenece a una sola persona, no se puede compartir con los miembros del equipo, y por ahora solo admite horarios basados en tiempo, así que no puede ejecutarse reaccionando a sucesos como el momento en que se añade una página.

Por eso la automatización a nivel de equipo le toca a los [agentes personalizados](https://www.notion.com/help/custom-agents). El agente personalizado es un miembro aparte que vive en Agents de la barra lateral y puede combinar horarios recurrentes y disparadores de eventos.

Por ejemplo, cuando llega un reporte de error al canal de Slack, lo pasa al responsable y crea cada viernes el informe semanal. También reacciona en el momento en que se añade un comentario en Notion, entra una fila nueva en una base de datos o termina una reunión grabada por Notetaker.

Si es un resumen o una limpieza para uso propio, con una rutina basta. Si varias personas tienen que ver el mismo resultado o hace falta reaccionar de inmediato a eventos, se elige un agente personalizado.

## Cómo se hace, paso a paso

La configuración se divide en dos ramas. La rutina personal se crea con una línea en el chat; el agente personalizado empieza a funcionar después de revisar en Settings el alcance de acceso y los disparadores y publicarlo.

### Crear una rutina personal y editarla en Library

- Elegir la tarea que se repite — empezar por algo que se repite con la misma forma cada día o cada semana y cuyo resultado se puede comprobar de inmediato. La documentación oficial recomienda trabajos de ciclo fijo, como el resumen diario y la limpieza semanal.
- Comprobar el plan — las rutinas están disponibles en los planes Business y Enterprise. Primero mirar mi plan en la pantalla de facturación.
- Pedirlo en el chat — hablarle al agente de Notion como «recuérdame» y escribir qué hay que hacer y cuándo. Por ahora solo admite horarios basados en tiempo, así que hay que poner con claridad el día de la semana y la hora.
- Decidir el formato y el lugar — pedir también en qué forma se ordena, en qué página o base de datos se deja el resultado y quién lo verá.
- Afinarlo en Library — las rutinas creadas se reúnen en Library, y las instrucciones y el horario se pueden abrir y corregir en cualquier momento.
- Tener créditos — las rutinas usan los créditos de Select del propietario. Si se acaban los créditos, la rutina se detiene y aparece un aviso en el chat donde se comparte la tarea.
- Ejecutarla en móvil — las rutinas también se crean y se ejecutan en el móvil.

### Crear un agente personalizado y ponerle horario y disparadores

- Crear uno nuevo en Agents — pulsar + en Agents de la barra lateral. Elegir entre crear un borrador con el chat de IA, escoger una plantilla o empezar con un agente vacío.
- Escribir las instrucciones — poner primero el resultado deseado y adjuntar ejemplos reales. Si se anota también a dónde va el resultado, qué no hay que hacer y qué hacer cuando no hay novedades, el resultado no tiembla.
- Definir el alcance en Tools and access — elegir a mano las páginas y bases de datos de Notion que lee el agente, los canales de Slack, el calendario, el correo y MCP (el estándar que conecta herramientas externas con la IA de Notion). Poner un enlace de página en las instrucciones no crea el permiso de acceso.
- Decidir el acceso a la web — si la tarea necesita información de fuera, activar Web access; si solo trata documentos internos, dejarlo apagado.
- Poner el horario recurrente — en Triggers de Settings añadir Recurring y elegir diario, semanal, mensual o anual, la hora y la zona horaria. Comprobar la próxima hora de ejecución y guardar.
- Añadir disparadores de eventos — elegir comentario añadido, fila de base de datos añadida, eliminada o con propiedad cambiada, fin de reunión de Notetaker (la función de actas automáticas de Notion), mensaje de Slack, reacción con emoji o mención. Acotar con filtros para recibir solo cierto valor de estado o cierta palabra clave.
- Pasar trabajo a otro agente — añadir en Tools and access el agente personalizado al que se encarga el trabajo y escribir en Instructions qué trabajo se le pasa.
- Elegir el modelo y publicar — en Model de Settings dejar Auto o elegir el modelo que encaje con la tarea, y publicar con Publish. Los modelos que el administrador ha bloqueado aparecen como Restricted models y no se pueden elegir.
- Probar primero con Run — antes de activar los disparadores, pulsar Run y ver el resultado. Cuando el resultado está bien, activar horario y disparadores.
- Comprobar en Activity — en Activity del icono del reloj ver qué inició la ejecución y dónde falló. Si el resultado es incorrecto, escribir las instrucciones con más concreción; si faltan datos, añadir páginas y bases de datos en Tools and access.

### Usarlo junto con Slack

- Conectar primero el espacio de trabajo de Slack — el administrador de Slack tiene que conectar antes el espacio de trabajo de Slack con Notion mediante el conector Slack AI. Para ver canales privados hay que autenticar aparte también mi cuenta de Slack.
- Aprobar con el mismo correo — aprobar el permiso de la solicitud con la cuenta de Slack que usa el mismo correo que la cuenta de Notion y elegir los canales por los que entra y sale el agente.
- Condición del disparador de menciones — para llamar al agente por su nombre en Slack, el administrador del espacio de trabajo de Slack tiene que permitir antes la creación de grupos de usuarios por los miembros.
- Apagar el indicador de escritura — en More settings del disparador de Slack, apagar Show typing indicator in Slack.

### Una vez creado, mantenerlo y corregirlo

Las reglas de mantenimiento se basan en la [documentación oficial de buenas prácticas](https://www.notion.com/help/best-practices-for-creating-and-optimizing-a-custom-agent).

- Volver atrás con el historial de versiones — en Version history se ve quién cambió qué y cuándo, y se vuelve a una versión anterior.
- Activar la memoria — si se activa Memories en Advanced de Settings, el contexto aprendido en las conversaciones pasa a la siguiente tarea. Aunque se apague, lo guardado permanece.
- Reducir las ejecuciones que se paran a menudo — empezar con un horario semanal y un solo canal, y cuando el resultado se estabiliza ampliar el ciclo. Si vuelve a leer la misma página una y otra vez o repite la misma acción, es señal de reescribir las instrucciones.

## Qué tener en cuenta al aplicarlo

Las rutinas y los agentes personalizados se atascan fácilmente en tres muros: el plan, los permisos y los créditos. Antes de encargar nada, comprobar estos puntos.

- **Si se acaban los créditos, la rutina se detiene**

  La rutina usa los créditos de Select del propietario y el modelo siempre es Auto, así que el modelo elegido en el chat no se aplica. Si se acaban los créditos, la rutina se detiene y aparece un aviso en el chat donde se comparte la tarea.

  Cuando los créditos del propietario se vuelven a cargar, la rutina arranca sola. No hace falta buscar un botón de reanudar.

  El agente personalizado usa por defecto los créditos de Select del propietario y, si se permiten los créditos del espacio de trabajo, también tira de ahí. En la pestaña Credits se cambia la fuente de financiación, y en los agentes que tienen que correr sin falta se pone el límite en Unlimited para evitar que se detengan.

- **La rutina es solo personal y el trabajo de equipo es cosa del agente personalizado**

  La rutina pertenece a una persona y no se puede compartir con el equipo, así que si todo el equipo tiene que ejecutarla con el mismo ciclo, se crea un agente personalizado.

  A diferencia del agente de Notion, el agente personalizado no hereda los permisos de quien lo creó ni de quien lo llama. Por eso puede sacar en la respuesta una página o una fila de base de datos que yo no veo si el agente sí la ve.

  El ejemplo de BudgetBot, creado por el equipo financiero, es típico. Aunque el documento de presupuesto sea privado, el jefe de departamento al que se le ha dado acceso a BudgetBot puede preguntar por el contenido de ese documento.

- **Entender bien qué significa que no haya herencia de permisos (heredar tal cual los permisos de otra persona)**

  El agente personalizado se mueve solo con [sus propios permisos](https://www.notion.com/help/custom-agents-sharing-and-permissions), así que no puede leer páginas a las que no se le ha dado acceso. Aunque se enlace una página en las instrucciones, si no se pone en Tools and access no se crea el permiso de acceso.

  El agente nuevo empieza sin acceso a todo el espacio de trabajo, y el acceso público solo se puede dar hasta Can view. Los invitados y los miembros restringidos no pueden crear agentes personalizados ni hacerles preguntas.

  El propietario de una página o base de datos puede cortar el acceso en cualquier momento quitando al agente en el menú Share, y si se quita el recurso en Tools and access de la herramienta se refleja de inmediato.

- **Distinguir los tres niveles de permiso**

  Can view and interact permite ejecutar el agente y ver en solo lectura sus ajustes e instrucciones. Can edit permite editar instrucciones y ajustes, leer las conversaciones de todos los usuarios y añadir o quitar páginas y bases de datos.

  Full access permite además compartir y borrar. Antes de compartir ampliamente un agente, comprobar primero qué hay en Tools and access.

- **Límites de plan y plataforma**

  Las rutinas y los agentes personalizados están disponibles en los planes Business y Enterprise. Los agentes personalizados solo se crean y editan en escritorio o web; las rutinas también se crean y ejecutan en móvil.

  Las rutinas todavía solo admiten horarios basados en tiempo. Si hace falta una automatización que reaccione a eventos, se usan los disparadores del agente personalizado.

## Q&A

Aquí solo van excepciones y casos límite que no se tratan en el texto.

<style>
  .qa-box {
    margin: 1.5rem 0 2rem;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }
  .qa-item {
    border: 1px solid var(--border-color, #e5e7eb);
    border-radius: 10px;
    background: var(--card-bg, rgba(128, 128, 128, 0.04));
    overflow: hidden;
    transition: border-color 0.2s ease, box-shadow 0.2s ease;
  }
  .qa-item[open] {
    border-color: var(--link-color, #2a7ae2);
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  }
  .qa-q {
    list-style: none;
    cursor: pointer;
    padding: 1rem 1.15rem;
    display: flex;
    align-items: center;
    gap: 0.7rem;
    font-weight: 600;
    color: var(--heading-color, inherit);
    line-height: 1.45;
  }
  .qa-q::-webkit-details-marker {
    display: none;
  }
  .qa-badge {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 1.55rem;
    height: 1.55rem;
    border-radius: 6px;
    background: var(--link-color, #2a7ae2);
    color: #fff;
    font-size: 0.8rem;
    font-weight: 700;
  }
  .qa-q-text {
    flex: 1;
  }
  .qa-q::after {
    content: "+";
    flex-shrink: 0;
    font-size: 1.15rem;
    font-weight: 500;
    color: var(--text-muted-color, #888);
    transition: transform 0.2s ease;
  }
  .qa-item[open] .qa-q::after {
    content: "−";
  }
  .qa-a {
    padding: 0.9rem 1.15rem 1.1rem 3.4rem;
    border-top: 1px solid var(--border-color, #e5e7eb);
    color: var(--text-color, inherit);
    font-size: 0.96rem;
    line-height: 1.7;
  }
  .qa-a p:last-child {
    margin-bottom: 0;
  }
</style>
<div class="qa-box">
  <details class="qa-item" open>
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Tras compartir el agente, sacó en la respuesta el contenido de una página privada que yo no puedo ver</span></summary>
    <div class="qa-a"><p>El agente personalizado responde con sus propios permisos, no con los de quien lo llama. Así que las páginas privadas o filas de base de datos que el agente puede ver también las puede ver el usuario a través del agente.</p><p>El propietario de la página o base de datos corta el acceso de inmediato quitando a ese agente del menú Share. El administrador del agente quita el recurso en Tools and access o retira el acceso de esa persona al agente.</p><p>Si se saca a una persona de una página privada pero esa persona puede seguir usando el agente, obtiene la información a través del agente. Para bloquearlo del todo hay que cortar el recurso o el acceso al agente, y los administradores Enterprise corrigen los permisos en el <a href="https://www.notion.com/help/custom-agents-sharing-and-permissions">Agent Directory</a>.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">¿Por qué desaparecieron la conexión de Slack y el historial de ejecución en un agente personalizado duplicado?</span></summary>
    <div class="qa-a"><p>Duplicate copia solo las instrucciones y las páginas, bases de datos y disparadores que yo puedo ver, según mis permisos. Los enlaces a páginas a las que no tengo acceso quedan como una ficha no-access y no se añaden a los recursos.</p><p>Las herramientas conectadas como Slack, los ajustes de Worker, el historial de ejecución y el límite de créditos no pasan a la copia. Como el modelo usa el mismo que el original, si es un modelo que gasta mucho crédito, la copia también gasta el crédito del mismo modo.</p><p>En la copia hay que autenticar Slack otra vez y comprobar si los disparadores se trasladaron. La copia empieza como privada, así que se comparte cuando la preparación ha terminado.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Si quien creó el agente deja el espacio de trabajo, ¿qué pasa con las ejecuciones automáticas?</span></summary>
    <div class="qa-a"><p>Los administradores Enterprise buscan los agentes privados del usuario que se fue en la pestaña Recently Left de Settings > Members y los pasan a un nuevo propietario. Si pasan 7 días sin propietario, el agente se detiene.</p><p>Los administradores Enterprise pueden cambiar permisos y borrar, como se explica en la documentación de <a href="https://www.notion.com/help/custom-agents-sharing-and-permissions">traspaso de propiedad y gestión de permisos</a>, y también traspasar el propietario con la API pública. Los administradores Business ven el uso de créditos de los agentes privados sin propietario y fijan un límite o los pausan.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">La rutina se detuvo por falta de créditos de Select y no aparece ningún botón para volver a encenderla</span></summary>
    <div class="qa-a"><p>La rutina arranca sola cuando al propietario se le vuelven a cargar los créditos de Select. Al detenerse aparece un aviso en el chat donde se comparte la tarea, así que el estado se comprueba en ese chat.</p><p>Como la rutina siempre usa el modelo en Auto, elegir otro modelo en el chat no sirve de nada. Para ahorrar créditos, alargar el ciclo o limpiar las rutinas que ya no hacen falta en <a href="https://www.notion.com/help/set-a-routine-for-notion-agent">Library</a>.</p></div>
  </details>
</div>
