---
title: "Conectar IA local con Ollama en Obsidian: resumen y preguntas sobre notas frente a Notion AI"
date: 2026-12-16 18:00:00 +0900
lang: es
translation_key: obsidian-local-ai
permalink: /es/posts/obsidian-local-ai/
description: "Cómo conectar Ollama y un modelo de embeddings en Obsidian para resumir notas y preguntar a todo el baúl sin enviar datos fuera, frente a Notion AI."
image:
  path: /assets/img/posts/2026-12-16-obsidian-local-ai-cover.jpg
  alt: "Ilustración editorial de una pila de notas, un cristal violáceo, un chip y una ventana de chat conectados en un mismo panel, con la línea hacia la nube cortada"
toc: true
hidden: true
---

Para resumir notas con IA y hacerles preguntas sin enviar su contenido a un servidor externo, basta con conectar Ollama (Ollama, un programa que ejecuta modelos de lenguaje en tu ordenador) a Obsidian. Las notas y el modelo se mueven enteramente dentro de tu PC.

| Criterio | Notion AI | Obsidian + Ollama |
| --- | --- | --- |
| Almacenamiento de notas | Espacio de trabajo en la nube | Baúl en tu PC |
| Ejecución de la IA | Servidor de modelos externo | GPU de tu ordenador |
| Envío de datos | Se envían al hacer la petición | Ningún envío externo |
| Índice de búsqueda | Base de vectores en la nube | Índice de embeddings local |
| Dificultad de preparación | Inmediata tras registrarse | Requiere configurar plugins |
| Sin internet | No se puede usar | Resúmenes y preguntas posibles |
| Móvil | Directo desde la app | Requiere conectar el servidor del PC |

Notion AI arma un índice con las páginas del espacio de trabajo y, cuando llega una pregunta, selecciona las páginas con embeddings (Embedding, la conversión del significado de una frase en coordenadas numéricas) cercanos y las pasa a un modelo de lenguaje grande externo. Los datos salen a la nube. La documentación oficial de Notion indica que con la configuración predeterminada no se usan para entrenar y que en los planes Free, Plus y Business el proveedor de IA guarda los datos 30 días o menos antes de borrarlos. Ollama, en cambio, por defecto solo atiende peticiones en `127.0.0.1`, en el puerto 11434 (el número que distingue programas dentro del ordenador). Las peticiones locales no usan clave de API. Los prompts y las respuestas no vuelven a ollama.com, y `OLLAMA_NO_CLOUD=1` apaga también las funciones de nube. Notion AI también es cómodo. Si lo prioritario es controlar los datos, la respuesta es lo local.

## Qué se puede hacer

Resumir diarios, apuntes de clase y notas de trabajo sin enviarlos fuera, preguntar a todo el baúl e hilar registros dispersos se puede resolver dentro de la ventana de Obsidian. No hay envío externo. Obsidian es una app que deja los archivos Markdown tal cual en tu carpeta, y todos los textos del baúl (Vault, la carpeta de notas que lee Obsidian) están solo en tu disco. Funciona aunque cortes internet. Como Ollama ejecuta un LLM local (modelo de lenguaje que corre directamente en tu ordenador) con la CPU o la GPU de este PC, maneja también notas sensibles sin API externa.

Las preguntas sobre todo el baúl funcionan con RAG (generación aumentada por recuperación: primero se buscan trozos de notas relacionados con la pregunta y se adjuntan como base para responder). Las notas se dividen en trozos, se indexan con embeddings y, cuando llega una pregunta, se eligen los trozos de significado más cercano y se pasan al modelo. El archivo del índice también queda solo en tu PC.

El referente del directorio de la comunidad es Local LLM Hub. Este plugin se conecta a servidores locales como Ollama y reúne en uno RAG con embeddings locales, cifrado de archivos, historial de ediciones y automatización de flujos de trabajo. El historial de chat se guarda como archivo Markdown dentro del baúl y el índice RAG queda en una carpeta de trabajo local. En el chat se llama a las notas con menciones `@`, y se pueden adjuntar la capa de texto de un PDF e imágenes para seguir con preguntas de seguimiento. Para el chat de la barra lateral se elige Ollama Notes Chat. Se elige el contexto entre nota actual, selección, notas enlazadas, carpeta o fragmentos de búsqueda del baúl, y las citas `[[Note#Heading]]` de la respuesta abren el texto original. El plugin de Ollama para pulir frases, más ligero, dejó de actualizarse hace 3 años.

Por la mañana se resumen el diario y los apuntes de clase y se pegan en la nota diaria, y antes del examen se busca con RAG en la carpeta de la asignatura para seguir los conceptos con citas.

## Cómo se hace, paso a paso

Si avanzas en este orden —instalar Ollama, descargar el modelo, conectar el plugin de Obsidian y crear el índice de embeddings—, en un día puedes tener en marcha las preguntas sobre tus notas.

### Instalar Ollama y descargar el modelo

Primero levanta el servidor de modelos en el PC.

- Descargar e instalar desde `ollama.com/download` el instalador de Ollama para tu sistema operativo
- En Linux, escribir `ollama serve` en la terminal; en macOS y Windows, abrir la app para levantar el servidor
- Descargar el primer modelo de 7,2 GB con `ollama pull gemma4:e2b`
- Comprobar con `ollama ps` si usa la GPU
- Descargar el modelo dedicado a embeddings de 274 MB con `ollama pull nomic-embed-text`
- Poner `disable_ollama_cloud: true` en `~/.ollama/server.json` o definir `OLLAMA_NO_CLOUD=1` y reiniciar para apagar las funciones de nube

La dirección del servidor local queda como `http://localhost:11434`. Las peticiones locales no necesitan clave de API. La API por defecto es `http://localhost:11434/api`, y las apps que siguen la especificación de OpenAI usan en su lugar `http://localhost:11434/v1`. Si falta VRAM, funciona tirando de la RAM del sistema, pero va más lento. `gemma4:e2b`, que la documentación oficial de Ollama recomienda como primer modelo, pide 8 GB de VRAM (memoria gráfica) o memoria unificada en Mac.

### Añadir el plugin de IA local a Obsidian

Obsidian viene en modo restringido (Restricted Mode), así que hay que activar los plugins de la comunidad para poder instalar.

- Abrir Community plugins en ajustes y pulsar Turn on community plugins
- En Browse, buscar, instalar y activar `Local LLM Hub`
- Si prefieres conversar con las notas desde la barra lateral derecha, instalar `Ollama Notes Chat`
- Si quieres añadir búsqueda web, instalar `Local Ollama with Web Search`
- Poner la dirección de Ollama `http://localhost:11434` y pulsar el botón Test para comprobar la conexión

`Ollama Notes Chat` se conecta cuando pones la dirección local en Base URL, pulsas Test y aparece `Connected — N models available`. `Local LLM Hub` también se conecta, además de a Ollama, a LM Studio, vLLM y AnythingLLM.

### Conectar el modelo de embeddings y crear el índice RAG

Al crear el índice RAG se abren las preguntas sobre todo el baúl y, aunque cambien las notas, sigue automáticamente el estado más reciente.

- En Retrieval o RAG de los ajustes del plugin, elegir `nomic-embed-text` como modelo de embeddings
- Pulsar `Reindex vault` o crear el índice con el nodo `rag-sync`
- Fijar el alcance de búsqueda o la carpeta de índice para excluir las notas sensibles
- En `Local LLM Hub`, usar Hybrid search para combinar BM25 y búsqueda vectorial

El índice se guarda en `.obsidian/plugins/ollama-notes-chat/index.json`. Si cambias de modelo de embeddings, el índice se invalida, y para las preguntas hay que usar el mismo modelo.

### Ejecutar resúmenes de notas y consultas al baúl

Cuando termina el índice, el resumen de notas y las consultas al baúl se resuelven directamente en el chat, y se comprueba el original con el enlace de cita de la respuesta.

- Pulsar el icono de chat para abrir el chat de la barra lateral derecha
- Abrir la nota que se va a resumir o seleccionar una frase y elegir en el contexto nota actual, selección o notas enlazadas
- Para preguntar a todo el baúl, cambiar el contexto a Retrieved passages y escribir la pregunta
- Abrir el original con el enlace de cita `[[Note#Heading]]` debajo de la respuesta
- Guardar la conversación como archivo Markdown o pegar la respuesta en el cursor de la nota actual
- En `Local LLM Hub`, llamar a las notas con mención `@` y, si hace falta, limitar Vault tools a Read only
- Comprobar con `ollama ps` si el modelo sigue en la GPU y vaciar la memoria con `ollama stop`

El modo de contexto se elige entre nota actual, selección, notas enlazadas a un salto, carpeta, fragmentos de búsqueda del baúl y sin contexto. Con comandos de barra se pueden lanzar resumen, ampliación y pulido.

### Automatizar resúmenes e indexación con flujos de trabajo

Si no quieres pulsar un botón cada vez, ajusta el índice al arrancar con los disparadores de eventos de `Local LLM Hub`.

- En la pestaña Workflow, añadir un nodo `rag-sync` a un flujo nuevo
- En Event triggers, activar Startup o la creación, modificación y renombrado de archivos
- En History, comprobar la entrada, la salida y el tiempo que ha tardado

Hay 23 tipos de nodos de flujo de trabajo, entre ellos el de sincronización RAG. Si se lanza un evento cuando cambia una nota, el índice no se queda atrás, y en el registro de ejecuciones se puede corregir el paso que falla.

## Qué tener en cuenta al aplicarlo

La IA local tiene la ventaja de que los datos no salen, pero carga con los recursos del PC, el nivel de coreano de los modelos y las limitaciones de sincronización entre dispositivos. Cuanto más grande es el modelo, antes se queda sin memoria. La documentación oficial de Ollama recomienda 8 GB de VRAM para `gemma4:e2b` y fija la longitud de contexto (la cantidad de texto que lee de una vez) en 4k si hay menos de 24 GiB de VRAM, 32k entre 24 y 48 GiB y 256k con 48 GiB o más. Si se amplía con `OLLAMA_CONTEXT_LENGTH` o `num_ctx`, gasta más memoria. El modelo permanece en memoria 5 minutos por defecto; con `ollama ps` se comprueba si está al `100% GPU` o al `100% CPU`. Al terminar, se vacía con `ollama stop`.

Los modelos en coreano no se eligen solo por el nombre ni por el tamaño. Las descripciones de plugins de la comunidad dicen que los de 7B y 8B alucinan más que los de 12B, y `Local LLM Hub` señala Qwen, Llama 3.1 y Mistral como modelos para llamar herramientas. Hay que probar con notas reales de apuntes de clase y preguntas en coreano antes de elegir, y usar el mismo modelo de embeddings para el índice y para las preguntas.

Aunque uses Obsidian en el móvil, los modelos de Ollama están solo en tu PC. Las notas se guardan en el dispositivo como archivos Markdown y se sincronizan con Obsidian Sync o Git. `Ollama Notes Chat` y el plugin de Ollama son solo para escritorio, y solo Local Ollama with Web Search admite móvil. Para usar el Ollama del PC desde otro dispositivo de la misma wifi, se configuran `OLLAMA_HOST=0.0.0.0:11434` y `OLLAMA_ORIGINS=app://obsidian.md` y se reinicia. `OLLAMA_ORIGINS=*` deja el límite demasiado flojo. En un PC abierto a la LAN, permite solo `app://obsidian.md` y no expongas a internet mediante túnel un servidor sin autenticación. Los archivos de modelo no se sincronizan, así que en otro dispositivo hay que configurar aparte el servidor y el índice. Si solo usas el móvil, guarda los resúmenes como notas y sincronízalos.

También hay que valorar la seguridad de los plugins de la comunidad. La documentación oficial de seguridad de Obsidian advierte de que los plugins no pueden limitar los permisos con granularidad, de modo que pueden acceder a archivos, conectarse a internet e instalar programas. Aunque haya revisión automática y Scorecard, el apartado de acceso a internet conviene mirarlo uno mismo. Los plugins de búsqueda web envían las consultas a DuckDuckGo. En notas sensibles, apaga la búsqueda web y acota el alcance con `OLLAMA_NO_CLOUD=1` y las herramientas de baúl en Read only. De Notion AI también se puede confirmar en su documentación oficial que por defecto no entrena con los datos, los guarda 30 días o menos y cifra con TLS 1.2 o superior. Si lo importante es colaborar entre dispositivos, elige la nube; si lo importante es controlar dónde están las notas, elige lo local.
