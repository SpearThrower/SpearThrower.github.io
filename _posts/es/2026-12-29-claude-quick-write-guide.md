---
title: "Claude Quick Write: dictado y borradores en cualquier app de Mac, Windows y Linux"
date: 2026-12-29 18:10:00 +0900
lang: es
translation_key: claude-quick-write-guide
permalink: /es/posts/claude-quick-write-guide/
description: "Cómo configurar Claude Quick Write en macOS, Windows y Linux X11, qué hace cada tecla y dónde no funciona, según la documentación oficial."
image:
  path: /assets/img/posts/2026-12-29-claude-quick-write-guide-cover.jpg
  alt: ""
toc: true
hidden: true
---

Claude Quick Write mete una tecla de dictado y dos atajos de escritura dentro de la app donde ya está el cursor, para no tener que copiar texto de un chat de Claude y pegarlo de vuelta. Llegó en [beta el 17 de diciembre de 2026](https://claude.com/changelog/dictate-with-quick-write) a la app de escritorio de Claude para macOS, Windows y Linux.

| Criterio | Copiar y pegar | Quick Write |
| --- | --- | --- |
| Dónde escribo | Ventana del chat | Cursor en la app actual |
| Pasos | Copiar y pegar | Mantener tecla y hablar |
| Borrador | Pedir en el chat | Pedir en el sitio |
| Editar texto | Seleccionar, volver al chat | Seleccionar, pedir ahí |
| Preparación | Nada que hacer | Activar dictado |

## Qué se puede hacer

Quick Write vive en la app de escritorio de Claude, pero el texto aterriza en otras apps. Haz clic donde debe ir el texto, mantén pulsada una tecla y suéltala al terminar; lo que has dicho aparece en el cursor.

No hace falta abrir la ventana de Claude ni crear una conversación. Es seguir con lo que estás haciendo en la pantalla y rellenar solo el texto con la voz.

Las tres teclas reparten el trabajo. Dictado lleva tus palabras tal como las dices, una petición hablada pide a Claude que redacte o edite y una petición escrita envía ese mismo encargo por texto.

Los requisitos son [Claude Desktop 19.28495.0 o posterior](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop). En macOS hace falta la versión 14 o posterior, y en Linux una sesión X11, porque Wayland no es compatible. La beta está abierta en los planes Free, Pro, Max y Ultra, y aún no está en Team ni Enterprise. En un equipo gestionado por una escuela o empresa, un administrador tiene que activarla.

La tecla de dictado es Command derecha en macOS y Ctrl derecha en Windows y Linux. Claude solo escucha mientras mantienes pulsada la tecla y al soltarla termina la entrada.

Con Clean up dictation activado, Claude pule los lapsus y las autocorrecciones. La [publicación oficial](https://claude.com/resources/articles/talk-instead-of-type) muestra cómo «Let's meet at 3, actually, make it 4» queda en «Let's meet at 4». La limpieza viene activada por defecto y se puede apagar en los ajustes.

Si no hay dónde escribir, el texto dictado se copia al portapapeles. El dictado admite 60 idiomas, con los que no son inglés en beta, y el modo de voz admite 50 idiomas.

Para pedir por voz, mantén pulsadas Command derecha y Option derecha en macOS, o Ctrl derecha y Shift derecha en Windows y Linux, y di lo que quieres. Si dices algo como «dile que el jueves le viene bien», Claude redacta una respuesta o edita el texto.

La petición escrita usa Option derecha en macOS y Alt derecha en Windows y Linux. Mantén la tecla y escribe el encargo. Va bien cuando ya sabes qué frase quieres o cuando necesitas nombres y números que cuesta decir en voz alta.

Las tres teclas empiezan igual: haz clic donde va el texto. Si hay texto seleccionado, sirve para editarlo o preguntar por él; el texto nuevo corto se escribe al momento y el largo o las preguntas aparecen antes en una vista previa o una tarjeta de respuesta.

[Añade aquí una nota de dos líneas sobre lo que probaste tú mismo]

## Paso a paso: cómo usarlo

La instalación se resuelve con un interruptor y un permiso en macOS. Una vez encendido, cambias de app y usas las tres teclas para dictar o pedir texto sin abrir Claude.

### Activar Quick Write

- Actualizar Claude Desktop: hace falta la versión 19.28495.0 o posterior. macOS 14 o posterior, Windows o Linux con X11.
- Abrir el ajuste: en Claude Desktop ve a Settings > Desktop app. En la interfaz de ajustes antigua, los mismos controles están en Settings > System, dentro de This computer.
- Activar Dictate anywhere: enciende el interruptor que hay bajo Quick write.
- Leer el aviso de datos: lee qué se envía y pulsa «Got it.». Apagar el mismo interruptor detiene la función cuando quieras.
- Permitir los permisos de macOS: concede Accesibilidad y Micrófono. Sin ellos, la tecla pulsada no hace nada o no entra sonido.
- Revisar plan y equipo gestionado: la beta cubre Free, Pro, Max y Ultra, no Team ni Enterprise. En un equipo gestionado, pide a un administrador que la active.

### Usar las tres teclas

- Dictar una frase: haz clic en el campo donde va el texto, mantén Command derecha o Ctrl derecha y habla. Suelta al terminar.
- Confiar en la limpieza: con Clean up dictation activado, una corrección hablada como «a las 3, no, a las 4» acaba en la intención final.
- Recuperar tus palabras exactas: si pulsas Esc mientras Claude está limpiando, se escribe el texto tal como lo dijiste.
- Pedir por voz: mantén Command derecha + Option derecha, o Ctrl derecha + Shift derecha, y di lo que necesitas. Algo como «dile que el jueves le va bien y pregunta si puede a las 2» vuelve como borrador de respuesta.
- Pedir escribiendo: mantén Option derecha o Alt derecha y escribe el encargo. Es la opción para lugares silenciosos o para nombres y cifras exactos.
- Mirar la vista previa: el texto nuevo corto suele escribirse al momento. El texto largo y las preguntas salen primero como vista previa o tarjeta de respuesta.
- Editar texto seleccionado: arrastra para seleccionar la frase que quieres cambiar y pide. Claude puede acortarla, hacerla más amable o responder a una pregunta sobre ella.
- Recordar el límite de dos minutos: el dictado se detiene solo a los dos minutos. Parte un correo largo en trozos de un párrafo.

### Ajustar la configuración

- Cambiar o apagar teclas: en Settings > Desktop app > Quick write, elige otro atajo o ponlo en Off.
- Ajustar Clean up dictation: déjalo activado si prefieres la frase pulida; apágalo si quieres cada palabra tal como se dijo.
- Rellenar Words to recognize: añade hasta 30 nombres y productos que uses mucho. La lista se envía en cuanto pulsas la tecla y ayuda al reconocimiento.
- Elegir modelo: escoge en la misma pantalla el modelo que atiende tus peticiones.
- Configurar la lista never-type: apunta las apps en las que Claude nunca debe escribir. Los gestores de contraseñas y las apps bancarias son buenos candidatos.

## Qué tener en cuenta

Quick Write escribe en casi cualquier app, pero hay sitios vedados y, al editar texto con formato, el formato se pierde. El momento en que se envían los datos también tiene un detalle de 0,7 segundos que conviene conocer.

- **Dónde no funciona**

  No escribe en terminales, gestores de contraseñas, campos de entrada seguros, apps de la lista never-type ni en nada que no sea un campo de texto. En un editor de código, si pides más de una línea, aparece un botón Copy en lugar de escribir.

  Dentro de Claude Desktop no funciona en vistas previas ni en páginas incrustadas, y en los artefactos y chats secretos solo funciona el dictado.

  En Google Docs hay que pegar a mano el texto que se quiere cambiar en el campo de la petición escrita. El dictado no sirve para sobrescribir un párrafo.

- **El formato se vuelve texto plano**

  Cuando Claude reemplaza el texto seleccionado, el resultado entra como texto plano. Se pierden enlaces, negritas y otros formatos, así que guarda una copia antes de editar un documento con formato.

  Para retocar una respuesta corta no importa, pero en un informe o una tabla conviene hacer otra copia antes de cambiar nada.

- **El audio se envía tras 0,7 segundos**

  Al pulsar la tecla se envían al instante hasta 30 palabras de Words to recognize, y a los 0,7 segundos empieza a salir el audio. El audio incluye la voz de personas que hablan cerca.

  El audio en sí no se guarda, y el texto dictado tampoco, salvo que Claude lo limpie o le pidas trabajar sobre él. Las peticiones y los dictados limpiados no aparecen en el historial del chat, pero sí cuentan para los límites de uso.

- **El texto de la ventana necesita tu permiso**

  Quick Write no hace capturas de pantalla. Si no hay nada seleccionado, Claude puede preguntar si puede leer el texto de la ventana, y Always cubre todas las ventanas de esa app o todas las páginas de ese sitio.

  Está diseñado para no leer campos de contraseña, entradas del portapapeles que un gestor marcó como ocultas ni ventanas privadas del navegador. En macOS y Windows nunca lee páginas de claude.ai o claude.com abiertas en el navegador, aunque el texto que selecciones ahí sí se envía con la petición.

  Una ventana puede contener mensajes de otras personas, y el texto de la pantalla puede llevar a Claude por otro camino. Si el resultado no cuadra, niega el permiso para leer esa ventana o añade la app a la lista never-type.

- **No se usa para entrenar modelos, con una excepción**

  Las peticiones y el dictado de Quick Write no se usan para entrenar modelos, sea cual sea el ajuste «Help improve our AI models». Solo el contenido marcado para revisión de seguridad se trata de otra forma, como se describe en el Privacy Center.

  Aun así, aunque borres una petición, queda durante un tiempo limitado un registro de la petición completa o del dictado limpiado. Lo pegado y el texto de ventana permitido forman parte de ese registro, y las peticiones canceladas también pueden guardarse.

- **Límites de plataforma**

  Wayland en Linux no es compatible, así que usa una sesión X11. macOS necesita la versión 14 o posterior. En equipos gestionados, Quick Write sigue apagado hasta que un administrador lo active.

  Los 60 idiomas de dictado y los 50 del modo de voz están en beta fuera del inglés, así que el reconocimiento puede fallar. Revisa la vista previa en lo importante.

## Q&A

Solo las excepciones y soluciones a problemas que no aparecen arriba.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Mantengo la tecla y hablo, pero no pasa nada. ¿Qué reviso primero?</span></summary>
    <div class="qa-a"><p>Mantén la tecla un poco más de tiempo sin pulsar otras. Después comprueba en orden si Dictate anywhere está activado, si el atajo no está en Off, si Claude tiene permiso de micrófono y si tienes conexión.</p><p>Si Quick write ni siquiera aparece en Settings, mira si tu plan lo admite, si Claude Desktop es 19.28495.0 o posterior y si una política de equipo gestionado lo bloquea.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">¿En qué se diferencia Quick Write de Quick Entry y cuál uso?</span></summary>
    <div class="qa-a"><p>Quick Entry es solo para Mac y está abierto en todos los planes. Con doble toque en Option se abre una cajita en cualquier sitio y se inicia un chat nuevo; además suma capturas de pantalla, ventanas de apps compartidas y dictado con Caps Lock. Elígelo cuando quieras preguntar a Claude con la pantalla como contexto.</p><p>Quick Write no abre un chat: escribe en el cursor de la app en la que ya estás. Funciona en macOS, Windows y Linux X11 con los planes Free a Ultra, no en Team ni Enterprise. Elígelo cuando vas a meter una frase directamente en un correo o un mensajero.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">¿Dónde veo, borro o exporto los dictados y peticiones guardados?</span></summary>
    <div class="qa-a"><p>Ve a Settings &gt; Privacy &gt; Your data &gt; Quick write &gt; Manage para ver la lista y borrar elementos. La lista guarda cada petición o dictado limpiado con su texto de origen, respuesta, fecha, tipo de app y tipo de resultado. El contenido del portapapeles, las imágenes y el texto de ventana no se guardan ahí.</p><p>Settings &gt; Privacy &gt; Export data te da una copia. Cada petición y dictado limpiado viene con su texto de origen, respuesta, fecha, tipo de app y tipo de resultado. La exportación deja fuera qué modelo respondió, el contenido del portapapeles, el texto de ventana, Words to recognize y las instrucciones de tu cuenta.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Dos cuentas de Claude en el mismo ordenador comparten la configuración de Quick Write. ¿Por qué?</span></summary>
    <div class="qa-a"><p>La configuración se guarda en el ordenador y las cuentas de Claude dentro del mismo usuario del ordenador la comparten. Los atajos, las respuestas sobre leer ventanas y Words to recognize cambian a la vez para ambas cuentas.</p><p>Si quieres que cada cuenta tenga sus propias teclas y su lista never-type, inicia sesión con otro usuario del ordenador.</p></div>
  </details>
</div>
