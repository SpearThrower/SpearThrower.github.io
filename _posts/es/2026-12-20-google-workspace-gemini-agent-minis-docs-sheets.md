---
title: "Cómo usar Gemini agent y Minis en Google Docs y Sheets: permisos y flujos de trabajo reales"
date: 2026-12-20 18:00:00 +0900
lang: es
translation_key: google-workspace-gemini-agent-minis-docs-sheets
permalink: /es/posts/google-workspace-gemini-agent-minis-docs-sheets/
description: "Cómo usar Gemini agent y Minis en Docs y Sheets: menciones en comentarios según permisos, rastreadores entre apps y aprobaciones en Workspace Studio."
image:
  path: /assets/img/posts/2026-12-20-google-workspace-gemini-agent-minis-docs-sheets-cover.jpg
  alt: ""
toc: true
hidden: true
---

Para usar Gemini agent (un asistente de IA al que se le da un objetivo y va recorriendo varios pasos entre distintas apps) y las minis (agentes personalizados hechos para un rol o proyecto concreto) en Google Docs y Sheets, lo primero que hay que decidir es si la función está abierta en tu Workspace y qué permisos dar al documento. Google anunció el 9 de diciembre de 2026 la expansión de Gemini agent y minis a todo Workspace, el 16 de diciembre abrió el opt-in de administrador (el paso en que el administrador activa la configuración a mano) para clientes Business, y el 18 de diciembre añadió a la lista de conversaciones de Google Chat una sección Agents que reúne solo a los agentes. Como las funciones están repartidas entre varios documentos y apps parece complicado, pero el recorrido real es sencillo: comprobar la cuenta, elegir el permiso de Docs, ordenar el rastreador entre apps en Sheets y gestionar aprobaciones y cancelaciones en Workspace Studio.

| Criterio | Trabajo manual o panel lateral normal | Gemini agent y minis |
| --- | --- | --- |
| Alcance del trabajo | Solo dentro de una pantalla | Varios pasos entre apps |
| Memoria del contexto | Se acaba al cerrar la conversación | Se mantiene en todas las apps |
| Colaboración en documentos | Copiar y pegar | Escribe en el texto según el permiso |
| Orden de hojas de cálculo | Copiar y ordenar a mano | Extraer de correo y archivos |
| Aprobación y control | La persona lo revisa todo | Tarjeta de aprobación |
| Seguimiento del trabajo | Se termina al cerrar la ventana | Integrado en Studio Tasks |

## Qué se puede hacer

Gemini agent y las minis no se quedan en corregir una celda de un documento: enlazan en un mismo flujo el contexto repartido entre Gmail, Drive, Docs, Sheets, Chat y Calendar. Si el panel lateral normal de Gemini se queda en responder preguntas dentro de la ventana abierta, el agente lee material dentro del mismo alcance de permisos que tu cuenta de Workspace, ejecuta trabajos en segundo plano (trabajo que sigue corriendo aunque cierres la ventana) y recibe la aprobación de una persona en los puntos necesarios. Eso sí, no es una función que se abra en cualquier cuenta. Se está desplegando por fases en Gemini Beta para organizaciones Enterprise Standard y Plus y Business Standard y Plus, y el administrador tiene que activar el acceso a Gemini Beta para que aparezca en la pantalla del usuario.

Los agentes se dividen en tres tipos, cada uno con un titular de cuenta y un límite de datos distintos. Si no se conoce esta diferencia, puede pasar que el correo personal se filtre a los miembros del equipo o, al contrario, que no se pueda leer material del equipo; por eso conviene aclararlo una vez al principio. La comparativa detallada está en la [ayuda de Google Workspace Studio](https://support.google.com/workspace-studio/answer/18991145?hl=en).

| Criterio | Gemini agent (básico) | Personal minis | Team minis |
| --- | --- | --- | --- |
| Naturaleza | Asistente ya incluido | Agente personalizado de uso personal | Agente personalizado compartido por el equipo |
| Titular de la cuenta | Mi cuenta de Workspace | Mi cuenta de Workspace | Cuenta y correo de Workspace dedicados |
| Acceso a datos | Igual que mis permisos | Igual que mis permisos | Solo lo compartido explícitamente |
| Conectores externos | Compatibles si el administrador lo aprueba | Compatibles si el administrador lo aprueba | No compatibles |
| Skills | Comparte la biblioteca personal | Comparte la biblioteca personal | Biblioteca independiente |
| Cantidad | 1 por defecto | — | Hasta 8 |
| Disponibilidad | Incluido de serie | Despliegue por fases previsto | Vista previa |

- **Gemini agent (agente básico)** funciona con la cuenta personal de Google Workspace del usuario. Comparte y recuerda el contenido de Gmail, Drive, Docs, Sheets, Calendar, Chat y Voice al que puede acceder mi cuenta en todas las apps, y en Tasks de Workspace Studio (la pantalla donde se reúnen y gestionan las tareas y ajustes de los agentes) se administran en un solo sitio los trabajos en segundo plano. Cada agente puede correr hasta 10 trabajos a la vez, y los trabajos siguen aunque se cierre la ventana.
- **Personal minis (agentes personalizados de uso personal)** funcionan como una extensión de mi cuenta personal. Comparten y gestionan la biblioteca personal de Skills y pueden llevar conectores externos aprobados por el administrador (el canal que enlaza con otras apps de trabajo). Jira, Slack, Confluence, OneDrive, Outlook, SharePoint y Microsoft Teams son los ejemplos típicos. Son cómodos dentro de mis permisos, pero en la misma medida, en principio, el agente también puede ver todo lo que veo yo.
- **Team minis (agentes personalizados para colaboración en equipo)** tienen una cuenta y un correo de Workspace propios (`mini_name@yourdomain.com`). Por privacidad se aplica el acceso automático cero (zero automatic access, el principio de que al principio no puede tocar nada por su cuenta): no puede acceder a correo personal, Drive, chat ni contenido de Voice, y solo ve los archivos, carpetas, espacios de Chat, correos y eventos de calendario que el usuario comparte explícitamente. No admiten conectores externos, usan una biblioteca independiente de Skills y se pueden crear hasta 8. Desde que se crea la cuenta hasta poder enviar correo a esta mini por Gmail pasan unos 10 minutos. Trabaja como una persona más en menciones en comentarios de Docs, comentarios de Drive como lector, DM 1:1 y espacios de Chat, correo y copia de Gmail e invitaciones de Calendar.

Aquí Skills (habilidades) son los conjuntos de instrucciones que el agente llama para las tareas repetitivas. La búsqueda web, el análisis de CSV y hojas de cálculo y la búsqueda en lo compartido de Docs, Gmail y Calendar vienen como skills básicas, y procedimientos frecuentes como rellenar formularios o aplicar el estilo del equipo se pueden crear en Skills de Workspace Studio. Si las instrucciones de una skill chocan con la instrucción principal del agente, en esa tarea tiene prioridad la skill.

En Docs el agente aparece de dos formas. Si se abre `Ask Gemini` en el panel lateral, la coeedición de todo el documento se refleja directamente en el texto a nombre de mi cuenta, y puede leer a la vez espacios de Chat, Gmail reciente y material de Drive para escribir borradores o sincronizar una cronología. En cambio, si se menciona `@Gemini` o `@[nombre de la mini del equipo]` en un comentario, la instrucción entra centrada en el párrafo indicado y, según el permiso de documento que haya elegido, solo propone o escribe directamente.

En Sheets se le puede encargar desde crear desde cero en una hoja vacía un presupuesto, un rastreador de proyecto o un modelo financiero, hasta generar fórmulas complejas, ordenar datos, analizar a fondo datos masivos y crear gráficos y paneles. Lo más práctico es el flujo entre apps (aplicaciones de varias apps). Por ejemplo, extraer de hilos de Gmail o archivos de Drive el responsable, el importe, la fecha límite y el estado de aprobación y ordenarlos automáticamente en un rastreador de Google Sheets. Eso sí, los archivos de trabajo que crea el agente, como CSV, código o imágenes, se guardan primero en una carpeta privada, así que para compartirlos con el equipo hay que pasar aparte por el paso de mover la carpeta.

## Cómo se hace, paso a paso

El orden real es: comprobar la activación del administrador, decidir los permisos de comentarios de Docs y la forma de colaborar, montar el rastreador entre apps en Sheets y gestionar aprobaciones y cancelaciones en Workspace Studio. Donde más se atasca uno por el camino es en la elección del permiso del documento y en la cancelación del trabajo en segundo plano. Si se fijan estos dos criterios de antemano, se reducen los ensayos y errores. El funcionamiento completo por app lo comprobé con la [ayuda de Use agents across Google Workspace](https://support.google.com/workspace-studio/answer/18992393?hl=en).

### Comprobar si mi organización tiene la puerta abierta

- Iniciar sesión en `admin.google.com` con la cuenta de superadministrador y abrir `AI and agents > Settings > Gemini for business`
- Si aparece el apartado de opt-in, el dominio está listo; si aparece `Manage service`, comprobar que está activado
- Distinguir entre clientes existentes, que necesitan el opt-in del administrador, y clientes nuevos de autoservicio directo, que lo tienen activado por defecto
- Después del opt-in, ajustar el alcance de acceso por unidad organizativa (OU) o grupo
- Revisar conectores, uso, límites de gasto y políticas de aprobación en `gemini.admin.google.com`
- El usuario abre Gemini agent desde el menú de apps de Google para empezar
- Comprobar la nueva sección Agents en la lista de conversaciones de Google Chat y el nombre cambiado a `Gemini`
- Si en móvil no aparece la sección Agents, actualizar la app de Chat o Gmail a la última versión

Los clientes existentes de Business Starter, Standard y Plus lo tienen disponible desde el 16 de diciembre de 2026 tras un opt-in del administrador. Los clientes nuevos de Business de autoservicio directo, en cambio, lo tienen activado por defecto según el despliegue por fases que empezó el 11 de diciembre. De estos, Business Starter solo incluye Gemini for business en web y móvil, y el mismo agente dentro de Gmail, Docs, Drive, Calendar, DM 1:1 de Chat y Workspace Studio entra en Business Standard y Plus. El despliegue sigue hasta enero de 2027 y, al hacer opt-in se abre para toda la organización, así que después se ajusta con OU o grupos. Si no aparece ni el apartado de opt-in ni `Manage service`, el despliegue por fases aún no ha llegado a la organización o no es una de las destinatarias. Este calendario y el procedimiento de configuración del administrador están en el [anuncio de Google Workspace Updates](https://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html).

Los conectores, el uso, los límites de gasto y las políticas de aprobación del administrador se gestionan en `gemini.admin.google.com`, y a esa página solo se accede tras hacer opt-in. El usuario empieza a usar Gemini agent abriéndolo en el menú de apps de Google, y las cuentas que ya hicieron opt-in pueden seguir entrando a la app de Gemini anterior para ver conversaciones antiguas y Gems. En la lista de conversaciones de Chat de escritorio, Android e iOS aparece automáticamente la sección exclusiva Agents, con Gemini fijado arriba del todo. En escritorio aparece bajo los accesos directos, y en móvil arriba del todo en la pestaña de la sección; cuando se reciben los nuevos permisos de Gemini agent, el nombre también cambia de `Ask Gemini` a `Gemini`. Este cambio está en el [anuncio de Workspace Updates del 18 de diciembre](https://workspaceupdates.googleblog.com/2026/12/find-and-organize-your-ai-agents-in-new-Agents-section-in-Google-Chat.html).

### Elegir el permiso en Docs y colaborar con comentarios

- Abrir el archivo de Docs y abrir el panel lateral con `Ask Gemini`
- La coeedición de todo el documento se refleja directamente en el texto a nombre de mi cuenta
- Para un párrafo concreto, arrastrar para seleccionarlo, añadir un comentario y mencionar `@Gemini` o `@[nombre de la mini del equipo]`
- Si aparece el aviso de permisos, elegir entre Commenter, Editor y Viewer según la tarea
- Commenter si se quieren revisar una a una las sugerencias en línea, Editor para corregir directamente y Viewer como solo lectura
- Escribir borradores o sincronizar una cronología consultando espacios de Chat, Gmail reciente y material de Drive
- En las respuestas de seguimiento, volver a mencionar `@[nombre del agente]`
- Ver el punto de notificación de aprobaciones en el icono de Gemini de arriba a la derecha
- Cancelar desde Tasks de Workspace Studio, no desde el hilo de comentarios

Los tres niveles de permiso se dividen según la naturaleza del trabajo. `Commenter` solo puede editar sugerencias en línea (que se pueden aceptar o rechazar) y responder en comentarios, y no puede corregir directamente. Es adecuado cuando se quiere revisar y aceptar cambio por cambio: revisión de tono, revisión de contratos, edición de textos o revisión de cumplimiento normativo. `Editor` modifica directamente el texto, las tablas y las pestañas nuevas del documento, y también responde en comentarios. Eso sí, todavía no admite edición por sugerencias y siempre escribe encima, así que va bien para redactar borradores de secciones nuevas, crear tablas, crear y rellenar pestañas del documento o reescribir párrafos enteros. `Viewer` no puede modificar, sugerir ni comentar, y solo sirve como material de consulta de solo lectura que no cambia el contenido.

Si se le encarga todo el documento desde el panel lateral, la coeedición del documento se refleja directamente en el texto a nombre de mi cuenta, y se puede usar para corregir el apartado de cronología según las últimas decisiones leyendo a la vez espacios de Chat, Gmail reciente y material de Drive. Cuando se encarga trabajo en un comentario, también en las respuestas dentro de un hilo ya abierto hay que volver a poner `@[nombre del agente]` cada vez para que actúe. Una respuesta escrita sin mención se queda como comentario normal para personas. Si la tarea necesita aprobación, aparece un punto de notificación en el icono de Gemini de arriba a la derecha. Aunque se resuelva o se borre el hilo de comentarios en ejecución, el trabajo en segundo plano no se cancela, y cuando termina el agente vuelve a abrir el hilo. La cancelación hay que hacerla obligatoriamente en Tasks de Workspace Studio.

### Encargar rastreadores entre apps y análisis en Sheets

- Encargar desde el panel lateral de la hoja la creación de una plantilla de presupuesto, un rastreador de proyecto o un modelo financiero
- En hojas existentes, fijar una pestaña y un periodo concretos y encargar generación de fórmulas, orden de datos, análisis y gráficos
- Extraer de hilos de Gmail o archivos de Drive responsable, importe, fecha límite y estado de aprobación y pasarlos al rastreador
- Acotar por periodo, remitente, etiqueta y nombre de archivo para reducir omisiones
- Revisar primero unas filas de ejemplo del resultado de la extracción antes de aplicar todo
- Ver los archivos de trabajo en la carpeta privada de Drive `Agents [Agent name] [Task]`
- Para compartir con el equipo, mover a `My Drive Artifacts` con `Share` > `Move and share` en Drive web
- Pedir que los resultados de Studio se suban a Drive

Desde crear desde cero en una hoja vacía un presupuesto, un rastreador de proyecto o un modelo financiero hasta generar fórmulas complejas, ordenar datos, analizar a fondo datos masivos y crear gráficos y paneles, todo se puede encargar. Lo más práctico es el flujo entre apps (que cruza varias aplicaciones). Por ejemplo, extraer de hilos de Gmail o archivos de Drive el responsable, el importe, la fecha límite y el estado de aprobación y ordenarlos automáticamente en un rastreador de Google Sheets. Cuanto más largo es el hilo, más conviene acotar las condiciones para reducir omisiones, y también es más seguro comprobar primero unas filas de ejemplo de que la extracción es correcta antes de pedir que rellene todo.

Cuando el agente crea archivos de trabajo como CSV, código o imágenes, se guardan primero en la carpeta privada `Agents [Agent name] [Task]` de Drive. Como esa carpeta tiene desactivados compartir y buscar, para compartirla con el equipo hay que pulsar `Share` en el archivo en Drive web y moverlo a `My Drive Artifacts` con `Move and share`. Si en Workspace Studio se crea audio, vídeo, imagen, código o CSV, se guarda primero en el entorno virtual temporal del agente, así que para abrirlo o compartirlo directamente hay que pedirle que lo suba a Google Drive.

### Gestionar aprobaciones, cancelaciones y registros en Workspace Studio

- Ver en Tasks de Workspace Studio los trabajos iniciados desde todas las apps
- Pulsar un trabajo para ver los pasos completados, los previstos y los documentos que está consultando
- En trabajos en curso, responder o enviar una instrucción nueva para ajustar la dirección
- Para detenerlo, pulsar `Cancel` en la tarjeta del trabajo o `Stop` en el DM 1:1 de Chat
- Las aprobaciones pendientes se gestionan en Approvals de Workspace Studio
- Revisar en `Gemini agent settings > Activity` las acciones de los últimos 7 días
- Revisar o modificar la memoria estructurada en `Memory` o pedir que olvide algo
- En la pestaña Skills, volver a pulsar `Turn on` para activar las skills existentes
- Las tareas repetitivas se programan con Routines

La página Tasks de Workspace Studio muestra en una sola lista los trabajos iniciados en Workspace Studio, en Gmail AI Inbox, en los paneles laterales de cada app, en Chat, en comentarios de Docs y Drive y por correo. Se filtran por estado y, pulsando un trabajo, se pueden ver los pasos completados, los próximos previstos y los documentos y hojas de cálculo que está consultando. Si falta información, se responde en el hilo del trabajo o se envía una instrucción nueva para ajustar el plan. Por cada agente corren hasta 10 trabajos a la vez y siguen aunque se cierre la ventana.

En `Gemini agent settings > Activity` se pueden ver las acciones reales de los últimos 7 días: URLs externas visitadas por el agente, búsquedas en Gmail, Drive, Docs, Calendar y Chat, los scripts de cálculo que ejecutó para ordenar tablas y los borradores pendientes de aprobación. Al pulsar un elemento se abre directamente el archivo o material original. Las skills básicas se usan solas, y las creadas a mano en Skills de Workspace Studio se pueden activar y desactivar. Las skills creadas en productos de Workspace anteriores pueden necesitar volver a activarse, así que hay que comprobar con `Turn on` en la pestaña Skills. También se pueden crear Routines que se ejecutan repetidamente a una hora programada o ante un evento concreto; las Core routines que vienen por defecto se pueden modificar, pero no desactivar. Los trabajos sensibles que lanza una rutina también pasan por la aprobación de una persona antes de ejecutarse.

## Qué tener en cuenta al aplicarlo

La primera línea que hay que respetar es la frontera de permisos. Gemini agent y las personal minis se mueven con los permisos de mi cuenta tal cual, y las team minis tienen acceso automático cero, así que solo ven lo compartido explícitamente. Si se olvida este principio, o no se encuentra la razón por la que algo no es accesible o, al contrario, material que he dejado abierto puede llegar lejos a través del agente. Los criterios detallados de la restricción de acceso a datos están en [What controls Gemini's access to Workspace data](https://support.google.com/a/users/answer/17010577?hl=en).

- **Las restricciones del propietario y las cuentas delegadas no se traspasan.** Un archivo de Drive cuyo propietario ha bloqueado la descarga, la copia y la impresión no lo puede leer Gemini aunque esté compartido conmigo. Tampoco puede acceder al correo de un buzón de Gmail delegado (aquel para el que se tiene permiso de gestionar el buzón de otra persona); solo ve mi bandeja de entrada. El administrador puede impedir el propio acceso de Gemini con ajustes de seguridad, restringir el acceso a una parte o a todo el contenido de Workspace, o impedir la lectura de conversaciones compartidas.
- **Por el bloqueo de fuentes no se puede cambiar la fuente a mitad de la conversación.** Al empezar un chat nuevo se activan por defecto las fuentes implícitas accesibles (Gmail, Drive, Chat, Google Search) y una vez iniciada la conversación no se pueden apagar. Google avisa de que añadirá más adelante gestión de fuentes implícitas, pero de momento para cambiar de fuente hay que abrir un chat nuevo. Por eso, cuando cambia la naturaleza del trabajo, es más limpio cortar con una conversación nueva que forzar la misma.
- **Las acciones sensibles pasan obligatoriamente por una tarjeta de aprobación.** Enviar correo, compartir archivos, cambiar el calendario con invitados, operaciones masivas en Gmail que no se pueden deshacer y modificar datos de apps externas se ejecutan tras pulsar en la tarjeta de aprobación (la tarjeta que pregunta antes de ejecutar si se permite) una de estas opciones: `Allow once`, `Allow for this task`, `Allow always`, `Deny`. Escribir «yes» o «go ahead» en el chat no cuenta como aprobación. Hay que leer el destinatario, el enlace y el cambio que muestra la tarjeta y permitir solo cuando sea el trabajo que pedí.
- **Al ser Beta, hay límites en Gems y en las citas.** En esta pantalla de Gemini Beta en web no se pueden usar los Gems existentes, y al ejecutar un Gem se vuelve a la pantalla anterior de Gemini. Las citas de PDF y vídeo solo apuntan al archivo entero y no a páginas o marcas de tiempo concretas.
- **Las team minis tienen su propia cuenta y por eso límites claros.** El correo dedicado de la mini del equipo tarda unos 10 minutos en activarse, no admiten conectores externos y las Skills se gestionan aparte. Aunque el usuario desactive en sus ajustes el selector de funciones inteligentes o del tratamiento de datos personales, esa elección no bloquea ni limita el tratamiento ni los trabajos de la mini del equipo en el espacio compartido. Las team minis salieron primero en vista previa (ofrecida a prueba antes del lanzamiento oficial) y las minis personales se desplegarán por fases.
- **La cancelación no se hace en el origen.** Resolver o borrar el hilo de comentarios, marcar como hecho en Google Tasks un pendiente de AI Inbox, editar o borrar mensajes de Chat o configurar el historial de Chat para que desaparezca a las 24 horas ni cancela el trabajo en segundo plano ni borra del registro de trabajos y peticiones guardados en Studio y Gemini. El trabajo no deseado hay que cancelarlo en Tasks de Workspace Studio, y así también se libera una plaza de trabajo simultáneo.
- **Qué comprobar antes de implantarlo.** Los planes Business incluyen límites de uso por edición, y los modelos de terceros y los créditos de pago por uso están desactivados por defecto en todas las organizaciones, así que el administrador debe activarlos expresamente. En el momento del lanzamiento no se aplican Google Vault, la región de datos ni Google Takeout de autoservicio, y la exportación manual pasa por soporte, así que el superadministrador es mejor que revise primero los términos y los requisitos de conservación antes del opt-in. El contexto de la expansión global y de la vista previa de las minis está en el [blog oficial de Google](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/).

## Q&A

Aquí se tratan solo excepciones y solución de problemas que no aparecen en el texto. Estas cuatro preguntas, en las que se cruzan los ajustes del administrador y la política de aprobación, son las que más se atascan en la práctica.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">¿Quién prepara los conectores de apps externas (Jira, Slack, etc.) y cuándo aparece la tarjeta de aprobación?</span></summary>
    <div class="qa-a"><p>Solo se pueden usar los conectores que el administrador de la organización ha permitido antes. Los conectores están en el catálogo Connectors de Google Workspace Marketplace y en Workspace Studio, y el administrador aprueba de antemano las integraciones que se permiten en la organización. Después, el usuario selecciona el Gemini agent en <code>Agents</code> de Workspace Studio, entra en <code>Manage &gt; Connectors</code> y activa a mano los conectores permitidos. Aquí no hay que iniciar sesión con la contraseña de la cuenta de Google sino con las credenciales de la cuenta de ese servicio externo, y hay que tener una cuenta propia de ese servicio.</p><p>El agente no puede ver, buscar ni modificar un registro externo si mi cuenta personal no tiene ya acceso a él. Las operaciones que cambian o borran datos de sistemas externos se detienen de serie, muestran la tarjeta de aprobación y siguen solo después de permitir. Eso sí, las team minis no admiten conectores externos, y en Google Chat los conectores aún no son compatibles, así que el trabajo que necesita conectores hay que hacerlo en Workspace Studio.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">¿Cómo se bloquea si en correos, documentos o webs que lee el agente hay instrucciones ocultas?</span></summary>
    <div class="qa-a"><p>Hay que suponer que todo lo que lee el agente son datos no fiables. En Gmail, documentos, mensajes de Chat, texto, notas de llamada y buzón de voz de Voice y páginas web puede haber instrucciones ocultas diseñadas para hacer que el agente actúe de forma equivocada (inyección indirecta, indirect prompt injection). Por eso hay que leer el contenido de la tarjeta de aprobación y rechazar si es una tarea que no pedí.</p><p>La aprobación se hace solo con los botones de la tarjeta, y escribir en el chat cosas como «yes», «no» o «go ahead» no se registra como aprobación. También es más seguro comprobar tú mismo los enlaces que el agente mete en correos, documentos, Chat, Calendar o apps externas antes de pulsarlos, aprobarlos o enviarlos. Hay tareas bloqueadas por diseño. Las operaciones financieras y pagos, crear cuentas externas, borrar archivos de forma permanente y acciones con consecuencias legales como firmar contratos o aceptar términos no las ejecuta el agente. El Gemini Agent revisa las skills en busca de contenido malicioso y vulnerabilidades, pero algunas pueden pasar, así que la revisión no es una garantía completa.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">¿Dónde quedan las conversaciones y el registro de trabajos con la mini del equipo, y sigue mi configuración de historial de Chat?</span></summary>
    <div class="qa-a"><p>Las conversaciones de Chat y el registro de trabajos del agente se guardan en sitios distintos. Los mensajes que envío en Chat quedan en Google Chat, y los trabajos y la actividad del agente quedan en Workspace Studio, Gemini y el panel lateral de Gemini. Cambiar uno no cambia automáticamente el otro.</p><p>Aunque se borren mensajes o hilos en Chat, siguen guardados tal cual en Workspace Studio y Gemini, y aunque se edite un mensaje de Chat, el trabajo que corre en segundo plano no cambia. Aunque se configure el historial de Chat para que desaparezca a las 24 horas, el registro de trabajos permanece en Workspace Studio y Gemini. Las peticiones iniciadas en Chat se ven en Workspace Studio, pero las conversaciones iniciadas en Workspace Studio no aparecen en Chat.</p><p>Además, si se apaga Gemini Beta en la organización, el usuario pierde el acceso al historial de conversaciones, pero sigue existiendo la vía de exportarlo con Google Takeout. El registro de aprobaciones de herramientas a través de conectores aprobados por el administrador se puede consultar en solo lectura en <code>Approvals</code> de Workspace Studio.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Si se pulsa Allow always en la tarjeta de aprobación, ¿hasta dónde se abre solo y cuándo se revoca?</span></summary>
    <div class="qa-a"><p>La regla de aprobación automática que se guarda queda muy acotada. Las acciones que salen hacia fuera, como enviar correo o compartir archivos, se aplican solo al destinatario o destino indicado, y para enviar a otra persona vuelve a pedir aprobación. La edición de documentos, hojas de cálculo y eventos de calendario se aplica solo a ese archivo o ID de evento concreto, no se abre a todos los archivos de mi Drive. Mover a la papelera hay que confirmarlo cada vez y no se puede poner en aprobación automática, y el borrado permanente de archivos está bloqueado del todo.</p><p>Por cada agente se pueden guardar hasta 500 reglas de aprobación automática, y las reglas guardadas caducan solas a los 90 días. Para revisarlas y revocarlas, en <code>Gemini agent settings &gt; Permissions</code> se pulsa el menú junto al elemento y se elimina. Las aprobaciones de herramientas MCP de terceros se revocan del mismo modo en la pestaña <code>Non-Google</code> de los ajustes de Workspace Studio.</p></div>
  </details>
</div>
