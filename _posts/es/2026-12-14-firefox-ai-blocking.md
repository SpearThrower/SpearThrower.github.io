---
title: "Cómo bloquear las funciones de IA y la basura de IA en Firefox: de los controles de IA a los filtros de uBlock Origin"
date: 2026-12-14 18:00:00 +0900
lang: es
translation_key: firefox-ai-blocking
permalink: /es/posts/firefox-ai-blocking/
description: "Cómo apagar las funciones de IA de Firefox con Controles de IA y filtrar los resúmenes de IA de Google con dos listas de uBlock Origin, paso a paso."
image:
  path: /assets/img/posts/2026-12-14-firefox-ai-blocking-cover.jpg
  alt: "Ilustración de un zorro mirando un escudo que filtra una pila de tarjetas junto a un portátil"
toc: true
pin: false
hidden: true
---

Abres el navegador y lo primero que te llama la atención es un botón de resumen; haces una búsqueda y arriba del todo hay un resumen de IA que no pediste. Mucha gente lo ha visto, no ha sabido dónde se apaga y simplemente ha pasado de largo. Firefox incorpora desde la versión 148, publicada en febrero de 2026, un interruptor que apaga sus funciones de IA de golpe, y la basura de IA fuera del navegador —contenido generado por IA de baja calidad que aparece en búsquedas y al navegar— se puede cubrir aparte con listas de filtros de uBlock Origin.

| | Controles de IA de Firefox | Listas de filtros de uBlock Origin |
| --- | --- | --- |
| Qué bloquea | La IA integrada en el navegador | Elementos de IA en las páginas web |
| Dónde se activa | Una pantalla de ajustes | El panel de la extensión |
| Funciones nuevas | Se bloquean solas | Requieren actualizar las listas |
| Falsos positivos | Casi ninguno | Pueden romperse sitios |
| Soporte móvil | Android compatible | Solo Android |

## Qué ha cambiado

En resumen: ya no hace falta rebuscar en about:config, la página de ajustes oculta de Firefox, para apagar las funciones de IA. Antes de la versión 148 había que buscar entrada por entrada cosas como `browser.ml.enable` y ponerlas en false. Ahora el panel Controles de IA de ajustes hace ese trabajo por ti.

Al entrar en el panel, el interruptor de arriba del todo es «Bloquear funciones de IA». Si lo activas, se bloquean juntas las funciones que existen ahora y las que se añadan más adelante, y también desaparecen las ventanas emergentes que recomiendan funciones. Estas son las entradas que la versión 148 reunió bajo un mismo techo:

- Traducción de páginas web: traduce una página a tu idioma preferido con IA generativa
- Texto alternativo de imágenes en PDF: lee una imagen y propone una frase descriptiva
- Grupos de pestañas con IA: mira los títulos de las pestañas y propone nombres de grupo y qué pestañas agrupar
- Puntos clave de la vista previa de enlaces: resume el comienzo de la página al mantener pulsado un enlace
- Chatbot de IA en la barra lateral: abre chatbots como ChatGPT, Gemini o Copilot en la barra lateral

En versiones posteriores se añadieron al listado gestionado el reconocimiento de voz y Smart Window (una pantalla donde la IA ordena y resume tus pestañas abiertas). El desplegable de cada entrada tiene tres opciones. Disponible significa que la función se ve y se puede usar; Activada, que la activaste tú; Bloqueada, que la función se oculta y no se puede usar. Al elegir Bloqueada también se borra cualquier modelo de IA en el dispositivo que ya se hubiera descargado.

Hay un punto que conviene señalar. Como su nombre indica, este interruptor solo se ocupa de la IA generativa. Las técnicas de clasificación, clasificación por relevancia y personalización que Firefox usa desde hace años quedan fuera, así que Firefox Suggest, los mosaicos patrocinados, las historias recomendadas y la participación en experimentos siguen igual. La documentación de soporte de Mozilla lo dice expresamente. Por eso, si creías que «ya habías apagado toda la IA» y las búsquedas sugeridas siguen apareciendo en la barra de direcciones, eso no es cosa de los Controles de IA: hay que apagar esas funciones en sus ajustes individuales.

En móvil pasa lo mismo. Firefox para Android ofrece Controles de IA desde la versión 151, publicada el 19 de mayo de 2026. Pero las entradas difieren del escritorio: en Android lo gestionado es agitar para resumir, traducción, búsqueda por voz y notificaciones y experimentos relacionados con IA.

## Cómo bloquearlo en la práctica, paso a paso

El orden empieza dentro del navegador. Primero apaga las funciones de IA que fabrica el propio Firefox y después cubre el lado de las páginas web con uBlock Origin. El interruptor interno casi no tiene riesgo de falsos positivos, así que conviene hacerlo primero.

### Apagar las funciones de IA propias de Firefox

1. Comprobar la versión actual
2. Abrir Ajustes y elegir Controles de IA en la lista de la izquierda
3. Activar el interruptor «Bloquear funciones de IA» de arriba
4. Con los desplegables, devolver solo las entradas que quieras conservar
5. Si hace falta un ajuste fino, poner cada entrada en blocked desde `about:config`
6. Volver a abrir la pantalla de ajustes y comprobar que sigue la etiqueta Bloqueada
7. En Android, abrir Controles de IA desde el menú de tres puntos

Puedes ver la versión escribiendo `about:support` en la barra de direcciones o en la pantalla General de Ajustes. En la versión 148 o superior, Controles de IA está en la lista de la izquierda; por debajo de esa, primero toca actualizar. Al activar el interruptor se bloquean a la vez las funciones existentes y las que se añadan más adelante, y las ventanas emergentes que presentan funciones nuevas desaparecen con ellas.

No hace falta apagarlo todo. Si quieres conservar solo la traducción, devuelve a Disponible el desplegable de la entrada de traducción. El interruptor puede seguir activado mientras revives entradas sueltas. El chatbot de la barra lateral también tiene un campo para elegir qué proveedor usa.

Las partes que cuesta tocar en la pantalla de ajustes se pueden manejar directamente en `about:config` modificando entradas de texto. El método consiste en poner en blocked entradas como `browser.ai.control.sidebarChatbot` o `browser.ai.control.smartTabGroups`. La documentación para administradores de Mozilla detalla qué entrada se une a qué preferencia. El chatbot de la barra lateral se mueve junto con `browser.ml.chat.enabled`, la traducción con `browser.translations.enable`, el texto alternativo de PDF con `pdfjs.enableAltText`, la vista previa de enlaces con `browser.ml.linkPreview.enabled` y los grupos de pestañas con `browser.tabs.groups.smart.userEnabled`.

Para confirmar, vuelve a abrir la pantalla de ajustes y mira si sigue la etiqueta Bloqueada. Comprueba también si ha desaparecido el icono del chatbot de la barra de herramientas o de la barra lateral. En Android, abre Controles de IA en Ajustes, activa el interruptor y pasa la ventana de confirmación; con eso está hecho.

Aquí aparece una restricción. Un dispositivo entregado por la empresa o la escuela puede tener esta entrada bloqueada por una política de administrador. La documentación para administradores de Mozilla tiene una política específica de Controles de IA y permite bloquear cada entrada. Si el interruptor no se deja pulsar en la pantalla de ajustes, es más probable que sea cosa de una política y no un problema del navegador.

### Filtrar la basura de IA con uBlock Origin

Los ajustes del navegador no pueden bloquear los resúmenes de IA de los resultados de búsqueda ni los botones de IA dentro de los sitios. De ese lado se encargan uBlock Origin y las listas de filtros de IA. Una lista de filtros es un conjunto de reglas que ocultan ciertos elementos de la pantalla o bloquean ciertas peticiones, así que funciona a nivel de página web, no dentro del navegador.

Mejor empezar por Firefox. La documentación para desarrolladores de uBlock Origin indica que es donde funciona mejor, y la extensión salió de la Chrome Web Store el 31 de agosto de 2026. uBlock Origin Lite, el que se usa en Chrome, carece de funciones como los filtros de expresión regular o la sustitución del cuerpo de la respuesta, así que incluso adjuntando las mismas listas los resultados pueden variar.

1. Instalar uBlock Origin desde el sitio de complementos de Firefox
2. Pulsar el engranaje del icono de la barra de herramientas para abrir el panel
3. Ir a la pestaña Listas de filtros
4. Desplegar Importar en la parte inferior de la pantalla
5. Pegar las dos direcciones de lista, una por línea, y pulsar Aplicar cambios
6. Pulsar el icono del reloj junto a las listas para ejecutar una actualización ahora
7. Comprobar el resultado con una búsqueda en Google y un vídeo de YouTube

```
https://raw.githubusercontent.com/laylavish/uBlockOrigin-HUGE-AI-Blocklist/main/list.txt
https://raw.githubusercontent.com/Stevoisiak/Stevos-AI-Blocklist/refs/heads/main/GenAI-Blocklist.txt
```

La primera es una lista de unos 1.000 sitios donde se han publicado imágenes de IA, seleccionados a mano por personas. Se centra en limpiar las búsquedas de imágenes de Google, DuckDuckGo y Bing, y su licencia CC0 permite usarla libremente. La segunda es una lista que oculta elementos de IA dentro de los sitios. Los resúmenes de IA y la pestaña de modo IA de la Búsqueda de Google, los resúmenes y el doblaje automático de YouTube, los botones de Copilot en GitHub y Bing, las imágenes etiquetadas como IA en Pixiv y DeviantArt, los resúmenes de reseñas de Amazon, las respuestas de IA de Reddit y el botón Grok de X son algunas de las cosas que atrapa.

Una vez añadidas, las listas se actualizan solas una vez al día. Cuando necesites una lista nueva con urgencia, pulsa otra vez Actualizar ahora junto al icono del reloj.

Si queda algún elemento que no está en ninguna lista, puedes borrarlo tú con el selector de elementos. Pulsa el icono de uBlock Origin, activa el botón en forma de cuentagotas y haz clic en la parte que quieras quitar; aparecen filtros candidatos. Afina el alcance mirando la vista previa y pulsa Crear para guardarlo en Mis filtros. El zapper en forma de rayo que está al lado es una eliminación temporal que vuelve al recargar, así que usa el selector cuando quieras que algo siga oculto.

Si después de adjuntar las listas no cambia nada, puede ser porque el navegador lleva mucho tiempo abierto. El método que indican los mantenedores de las listas es cerrar todas las ventanas, esperar unos segundos y volver a abrirlas. Si sigue igual, borra la caché y prueba en una pestaña nueva.

## Qué tener en cuenta al aplicarlo

Los filtros no distinguen si algo «lo escribió una IA». Solo borran dominios y elementos de la pantalla, así que conviene saber qué estás filtrando y qué estás dejando pasar. Estos son los puntos que dan problemas en la práctica.

- La lista de imágenes de IA se rellena a mano. Los sitios se comprueban uno a uno y se añaden, así que un sitio recién aparecido puede no estar en la lista todavía. Al revés, un sitio que antes tenía imágenes de IA aunque ya no las tenga puede seguir filtrado.
- Las listas estrictas rompen sitios. La segunda lista de arriba mantiene aparte listas adicionales llamadas Extra y URLs; es una lista que se usa aceptando efectos secundarios como que un chatbot de atención quede bloqueado y no puedas llegar a un agente humano, o que la pantalla de un vídeo se recargue una vez. Es más seguro añadirlas solo cuando hagan falta.
- Las listas pueden chocar entre sí. Cuando dos listas tocan el mismo elemento puede quedar un espacio en blanco encima de los resultados de búsqueda. El repositorio de la segunda lista incluso trae filtros de excepción que resuelven los conflictos con la primera.
- Algunos filtros ejecutan código en la página. Por seguridad, uBlock Origin bloquea estos filtros de confianza por defecto, y hay que poner la dirección de la lista en `trustedListPrefixes` de los ajustes avanzados para que funcionen. No abras este ajuste a listas cuyo origen no conozcas.
- Cuando se rompe un sitio, apaga uBlock Origin un momento solo para ese sitio, o recupera una sola regla con un filtro de excepción (`#@#`). La ventana de registro del panel muestra qué regla es el problema.
- Queda un área que Controles de IA no toca. Firefox Suggest, los mosaicos patrocinados, las historias recomendadas y la participación en experimentos no son funciones de IA generativa, así que permanecen. Para ordenar eso hay que mirar los ajustes de cada función.
- En móvil el entorno se divide. Firefox para Android puede usar uBlock Origin tal cual, pero iPhone y iPad no tienen uBlock Origin, así que el sustituto es suscribirse en uBlacklist a la dirección en formato uBlacklist de la misma lista.
- Smart Window se despliega por fases según la región. EE. UU. y Canadá lo recibieron desde la versión 150 y Francia desde la 155, así que en Corea puede que aún no aparezca. Cuando salga más adelante, aparecerá una entrada en la lista de Controles de IA y podrás bloquearla allí.

## Para terminar

Apagar las funciones de IA ahora se resuelve con un par de visitas a los ajustes. Activa el interruptor de Controles de IA en los ajustes de Firefox y adjunta las dos listas de filtros de IA en uBlock Origin, y tanto el interior del navegador como las páginas web quedan ordenados.

En cambio, el lado de los filtros es una herramienta que sigue pidiendo mano. Cuando cambia la estructura de un sitio las reglas fallan, y cuando se actualiza una lista puede hacer falta un filtro de excepción. Por eso dura más empezar solo con las dos listas base y añadir elementos de uno en uno con el selector de elementos cuando algo estorbe de verdad. Cuando el navegador se queda en silencio, ya casi no queda nada de lo que preocuparse.
