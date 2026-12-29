---
title: "Gemini Helium: qué mejora y qué retrocede frente a Gemini 4 Hydrogen, con tokens y costos"
date: 2026-12-19 16:00:00 +0900
lang: es
translation_key: gemini-helium
permalink: /es/posts/gemini-helium/
description: "Comparativa con tablas y gráficos de lo que Gemini Helium mejora y pierde frente a Gemini 4 Hydrogen, incluidos el uso de tokens y el costo por tarea."
image:
  path: /assets/img/posts/2026-12-19-gemini-helium-cover.jpg
  alt: ""
toc: true
hidden: true
---

El 18 de diciembre de 2026 Google presentó «Gemini Helium», un modelo ligero y rápido que sustituye a Gemini 4 Hydrogen en apenas cinco semanas. Aunque ha dejado atrás el nombre con número de generación y ha estrenado nombre nuevo, su base es la versión anterior, Hydrogen, y el precio de la API (Application Programming Interface, el canal con el que los desarrolladores llaman al modelo desde programas externos) es el mismo: 1,50 $ por cada millón de tokens de entrada (el token es la unidad mínima en la que la IA corta y entiende el texto) y 7,50 $ por cada millón de tokens de salida.
Lo que ha cambiado es que, pagando lo mismo, rinde más. En el nivel de pensamiento predeterminado (el paso en el que se elige cuánto tiempo pensar antes de responder), `high`, obtiene el mismo índice de inteligencia (una puntuación global que combina varias pruebas) de 50 que el ajuste máximo de Hydrogen, `xhigh`, mientras gasta más de un 40 % menos de tokens de salida. El costo por tarea también baja de 3,61 $ a 2,28 $, un 37 % aproximadamente. Eso sí, la tasa de alucinación (la proporción de veces que inventa con verosimilitud lo que no sabe) sube del 8 % al 18 %, más del doble, así que hay una diferencia clarísima entre lo que mejora y lo que empeora.

Resumo primero en una tabla las diferencias entre los dos modelos.

| Criterio | Gemini 4 Hydrogen | Gemini Helium |
| --- | --- | --- |
| Fecha de lanzamiento | Lanzado hace 5 semanas | Lanzado el 18 de diciembre |
| ID del modelo | `gemini-4-hydrogen` | `gemini-helium` |
| Niveles de pensamiento | 4 niveles (sin minimal) | 5 niveles (se añade minimal) |
| Índice de inteligencia (xhigh) | 50 | 55 |
| Precisión en contexto largo | 58,5 % | 86,8 % |
| Tokens de salida predeterminados | Base | Más del 40 % de ahorro |
| Costo por tarea | 3,61 $ (xhigh) | 2,28 $ (high) |
| Tasa de alucinación | 8 % | 18 % (xhigh) |
| Precio de la API | 1,50 $ / 7,50 $ | Igual |

Los benchmarks (pruebas estándar para medir la capacidad de un modelo) dan números distintos para la misma prueba según el arnés que puntúe, así que en las tablas de comparación he puesto tal cual los valores que publican la ficha del modelo y Artificial Analysis; que sirvan como referencia.

## ¿Quién puede usarlo?

Gemini Helium está abierto a todos los usuarios de la app de Gemini, pero **si se puede elegir el modelo a mano** y **si se admite el «modo IA» de la Búsqueda de Google** depende de la membresía. Si eres universitario y cumples los requisitos, con la verificación de estudiante puedes usar la membresía de pago Google AI Plus gratis durante 1 año, y además solicitarla varias veces.

| Criterio | Costo (base Corea) | Chat y tareas de la app de Gemini | Usos adicionales |
| --- | --- | --- | --- |
| Cuenta personal gratuita | 0 wones | En el chat solo se puede elegir `Automático (Auto)` / tareas con Helium | Según la pregunta, asigna automáticamente Helium o un modelo ligero |
| Beneficio para universitarios (AI Plus) | **1 año gratis** (solicitar hasta el 31/12; después, 11.000 wones al mes) | **Selección manual de Helium** en chat y tareas | 2× el uso base, 400 GB de almacenamiento |
| Google AI Plus | 11.000 wones al mes | **Selección manual de Helium** en chat y tareas | Se ajusta a mano el nivel de pensamiento (`bajo`/`medio`/`alto`) |
| Google AI Pro | Equivalente a 29.000 wones al mes (descuento estudiante 7.300 wones al mes, hasta 4 años) | Helium + **Neon** | **«Modo IA» de la Búsqueda de Google**, algunas funciones de Workspace |
| Google AI Ultra | Plan más alto | Helium + Neon + **Carbon** | «Modo IA» de la Búsqueda de Google, algunas funciones de Workspace |
| Desarrolladores (AI Studio / API) | **Tiene nivel gratuito** / pago 1,50 $·7,50 $ | Llamada directa a `gemini-helium` | En Antigravity, modelo base de las pruebas gratuita, Plus y Pro |

- **Restricción de la cuenta personal gratuita**: en la app de Gemini no se puede fijar a mano el modelo Helium; solo se puede dejar en `Automático`. Google explica que asigna automáticamente un modelo ligero y rápido a las preguntas sencillas y Helium a las que requieren razonamiento, para ahorrar uso.
- **Gratuidad y descuento para universitarios**: los universitarios de unos 140 países, incluida Corea, pueden usar Google AI Plus gratis durante 12 meses si completan la verificación de estudiante con SheerID con su cuenta personal de Google **hasta el 31 de diciembre de 2026** (los universitarios de EE. UU. reciben Google AI Pro gratis 12 meses). Hay que solicitarlo con una **cuenta personal de Google**, no con el correo de la escuela; al darse de alta hay que registrar un medio de pago y, si no se cancela al cabo de un año, se cobra automáticamente. Si necesitas el modelo mayor Neon y el modo IA de búsqueda, puedes usar Google AI Pro con hasta un 74 % de descuento, a 7.300 wones al mes, durante hasta 4 años.
- **Cuidado con el nivel gratuito para desarrolladores**: en Google AI Studio y la API de Gemini puedes probar `gemini-helium` directamente en el nivel gratuito, sin plan de pago. Eso sí, los datos que se introducen en el nivel gratuito se usan para mejorar los productos de Google, así que es más seguro tratar los documentos sensibles en el nivel de pago. Las cuentas de Google Workspace de trabajo o escuela varían en su soporte según la licencia de la institución.

## Qué ha cambiado: el cambio de rendimiento de un vistazo

Lo que más mejora es la capacidad de seguir el hilo de contextos largos de entre 250 mil y 1 millón de tokens, y la automatización de tareas de varios pasos sin ayuda. En cambio, en el área multimodal (la capacidad de manejar a la vez varios tipos de entrada, como texto, imagen o vídeo), que lee entradas que no son texto como imágenes o vídeos, y en parte del trabajo de terminal no hay diferencia fuera del margen de error. La puntuación de inteligencia sube en general, pero la tasa de alucinación crece.

| Benchmark | Área medida | Hydrogen | Helium | Otros modelos |
| --- | --- | --- | --- | --- |
| GraphWalks (256k~1M) | Seguimiento de contexto largo | 58,5 % | 86,8 % | Sonnet 5.5 77,9 % · Terra 76,0 % |
| AA Index v5.1 (xhigh) | Índice de inteligencia global | 50 | 55 | Opus 5.5 55 · Sonnet 5.5 52 · Terra 47 |
| AutomationBench v1.5 | Automatización de tareas de varios pasos | 44,0 % | 52,0 % | Sonnet 5.5 35,0 % · Terra 24,0 % |
| Agents' Last Exam v1.1 | Tareas de conocimiento | 67,3 % | 74,3 % | Sonnet 5.5 68,8 % · Terra 65,0 % |
| HLE-Diamond | Ciencia y razonamiento | 58,8 % | 64,7 % | Sonnet 5.5 53,3 % · Terra 47,3 % |
| Terminal-Bench Science | Razonamiento científico (terminal) | 52,9 % | 61,0 % | Sonnet 5.5 59,9 % · Terra 58,3 % |
| SWE-sweep (mini-SWE) | Codificación agéntica | 5,3 % | 9,1 % | Terra 6,2 % · Sonnet 5.5 6,1 % |
| AA-Briefcase (Elo) | Entregables de trabajo de conocimiento | 1.563 | 1.753 | GPT-6.3 Astra 1.751 |
| AA-Omniscience precisión | Precisión de lo que sabe | 50 % | 56 % | - |
| AA-Omniscience alucinación | Invención de lo que no sabe | 8 % | 18 % (xhigh) · 30 % (low) · 59 % (minimal) | Opus 5.5 50 % · GPT-6.2 Sol 55 % |
| MKA | Comprensión multimodal | 53,4 % | 53,8 % | - |
| Video-MME-v2 | Comprensión de vídeo | 64,1 % | 64,6 % | - |
| Terminal-Bench 4.1 | Trabajo de terminal | 59,7 % | 60,0 % | Sonnet 5.5 63,9 % · Terra 53,3 % |

En la tabla, Sonnet 5.5 es Claude Sonnet 5.5, Opus 5.5 es Claude Opus 5.5 y Terra es GPT-6.1 Terra. Elo (la forma de puntuar la habilidad como en ajedrez) y AA Index (la puntuación global que Artificial Analysis combina de varias pruebas) van anotados como puntos, no como %. Terminal-Bench 4.1 es la cifra de la ficha del modelo, y Artificial Analysis, con otro arnés, mide Hydrogen 55 %→Helium 62 %, por lo que los números difieren. La precisión y la tasa de alucinación de AA-Omniscience son los valores de evaluación publicados por Artificial Analysis.

![Gráfico de barras comparando los principales benchmarks de Gemini Hydrogen y Helium](/assets/img/posts/2026-12-19-gemini-helium-benchmark-chart.png)

*Comparación de los principales benchmarks de Gemini Helium (xhigh) y Gemini Hydrogen (xhigh). Las barras gris claro son Hydrogen y las verde azulado, Helium.*

### Áreas que suben mucho

**El seguimiento de contexto largo** es lo que más llama la atención. En GraphWalks, donde se meten entre 250 mil y 1 millón de tokens y se sigue la relación entre el principio y el final, pasa de 58,5 % en Hydrogen a 86,8 % en Helium, un salto de 28,3 puntos, y adelanta también a Claude Sonnet 5.5 (77,9 %) y a GPT-6.1 Terra (76,0 %). Helium cambió la ventana de contexto (la longitud total de entrada y salida que se puede meter de una vez) para que entrada, pensamiento y salida compartan una sola de alrededor de 1,04 millones de tokens, y en tareas de meter un documento largo entero la diferencia se agranda mucho.

**La inteligencia global** sube de 50 a 55 en xhigh. Es la misma puntuación que Claude Opus 5.5 (55) y supera a Claude Sonnet 5.5 (52) y GPT-6.1 Terra (47). Artificial Analysis escribió que va 1 punto por delante de GPT-6.2 Sol (máx. 54).

**En automatización de trabajo y tareas de conocimiento** la brecha se agranda más. AutomationBench v1.5 de Zapier (Pass^5) sube de 44,0 % a 52,0 %, 8 puntos, casi el doble que GPT-6.1 Terra (24,0 %) y Claude Sonnet 5.5 (35,0 %). Agents' Last Exam v1.1 pasa de 67,3 % a 74,3 %, y AA-Briefcase sube de 1.563 Elo a 1.753 Elo, 190 puntos. En la misma evaluación de tareas de conocimiento, Presentation Elo (la puntuación que mide la calidad visual de informes y presentaciones) es de 1.884, en primer puesto, 82 puntos por delante de GPT-6.3 Astra (1.802). Frente a Hydrogen, el apartado de presentation subió 262 puntos y el de analytical 239.

**Ciencia y razonamiento** también suben: HLE-Diamond pasa de 58,8 % a 64,7 % y Terminal-Bench Science de 52,9 % a 61,0 %. **Codificación**: en SWE-sweep (la evaluación que busca y corrige errores por todo el repositorio), con el arnés mini-SWE va de 5,3 % a 9,1 %, y con el arnés de Antigravity CLI de 13,5 % a 18,9 %. En el ranking Code Arena WebDev de Arena sube de 1.699 a 1.755, 56 puntos, y se convierte en el modelo más rápido entre los 10 primeros; TrustyWebBench v1.8, que mide si escribe código seguro desde el principio, pasa de 1,5 % a 7,5 %, cinco veces más. En las pruebas internas de programación en vivo de Google redujo a menos de la mitad los cambios de código no pedidos y a casi la mitad las afirmaciones sin fundamento, y la proporción de developers que cancelan o revierten una corrección bajó un 40 %.

### Áreas que se quedan igual o incluso empeoran

No todos los indicadores suben. **Lo multimodal** va del 53,4 % al 53,8 % en MKA y del 64,1 % al 64,6 % en Video-MME-v2, cambios dentro de 0,5 puntos, así que en la práctica queda igual. **El trabajo de terminal** también se queda igual, de 59,7 % a 60,0 % en Terminal-Bench 4.1 según la ficha del modelo, y por debajo de Claude Sonnet 5.5 (63,9 %). Con la medición aparte de Artificial Analysis (55 %→62 %) sube, pero mirando solo la ficha del modelo casi no hay mejora.

Donde más preocupa es en la **tasa de alucinación**. En AA-Omniscience la precisión sube del 50 % al 56 %, 6 puntos, pero la proporción de inventar lo que no sabe salta del 8 % de Hydrogen xhigh al 18 % de Helium xhigh, más del doble. Si se baja el nivel de pensamiento se agrava: Helium low es 30 % y minimal 59 %. Artificial Analysis señala que el 18 %, con el nivel de esfuerzo máximo, es más alto que el de cualquier modelo de Gemini 4. Eso sí, sigue siendo mucho más bajo que el 50 % de Claude Opus 5.5 (max) y el 55 % de GPT-6.2 Sol (max).

## Tokens y diferencia de costo en gráficos y tablas

El ahorro de tokens se ve en la forma de «la misma inteligencia más barata». El valor predeterminado `high` saca el mismo índice 50 que el ajuste máximo de Hydrogen, `xhigh`, mientras baja el costo por tarea de 3,61 $ a 2,28 $, un 37 % aproximadamente, y ahorra más del 40 % de tokens de salida. Al revés, `xhigh` no es un ajuste para ahorrar tokens: es el ajuste con el que se paga un poco más de dinero y tiempo para comprar 5 puntos de inteligencia.

Los tokens de salida son cinco veces más caros que los de entrada (7,50 $ frente a 1,50 $). Además, los tokens que se usan en el proceso de pensamiento (thinking tokens) también se facturan en el lado de la salida, así que un ajuste que reduce más del 40 % de los tokens de salida se nota directamente en la factura.

![Gráfico comparando el ahorro en el uso de tokens y el costo por tarea](/assets/img/posts/2026-12-19-gemini-helium-tokens-chart.png)

*A la izquierda, el ahorro de tokens frente a Hydrogen; a la derecha, el costo por tarea del Artificial Analysis Intelligence Index.*


### Tokens y tiempo que se reducen en la práctica

Los registros de trabajo real fuera de los benchmarks van en la misma dirección. Eso sí, son pruebas internas de Google y experimentos propios de su plataforma, así que no se puede asegurar que se reproduzcan igual fuera.

| Prueba | Qué se reduce | Cifra |
| --- | --- | --- |
| Programación en vivo interna de Google (medium) | Costo | 20~30 % de ahorro |
| Programación en vivo interna de Google (xhigh) | Velocidad por turno de código | Hasta 2× |
| Prueba interna de código | Lecturas repetidas de archivos | 54 % menos |
| Prueba interna de código | Correcciones canceladas o revertidas | 40 % menos |
| Generación de juegos 3D en Google Playground | Tokens de entrada / tiempo | 56,7 % / 36,1 % de ahorro |
| Parking Bench (5 puzles 3D) | Tokens totales / tiempo | 30,2 % / 15,9 % de ahorro |
| Arena Agent Arena | Tiempo mediano / costo | 43 % / 17 % de ahorro |
| Velocidad de proceso | Velocidad de generación | Unos 251 tokens/sec |

En el Agent Arena Index de Arena, Helium marcó 1.284 y superó a Hydrogen (1.265), y redujo un 43 % el tiempo mediano por tarea y un 17 % el costo, con lo que consiguió un rendimiento parecido al de los grandes modelos competidores por aproximadamente la mitad de costo (1,25 $ frente a 2,42 $), según Google.

## Cómo usar de forma eficiente una IA que no deja de avanzar

### Cambiar el ID del modelo y afinar la petición en la API y AI Studio

1. Buscar en la petición actual la cadena de modelo `gemini-4-hydrogen` o `gemini-3.8-flash`
2. Cambiar el ID del modelo a `gemini-helium` (el esquema esencial de la petición es igual al de Hydrogen, y sirve tanto en GenerateContent como en Interactions API de la API de Gemini)
3. Si hay sitios donde `max_output_tokens` está fijado bajo, subirlo a 65.536 o más (Helium reparte una sola ventana de 1.048.576 tokens entre entrada, pensamiento y salida, y la documentación de Google AI Studio indica 65.536 tokens como valor por defecto y máximo de una petición. La ficha del modelo anota un límite de salida síncrona por defecto de hasta 128K y hasta 1M en decodificación larga en segundo plano)
4. Si se necesita una salida larga de más de 64K, configurar a la vez `background: true` y un `max_output_tokens` de más de 65.536 (o usar la continuación de cliente del SDK reciente)
5. Tener en cuenta que el nivel de pensamiento predeterminado subió a `high` (en Gemini 3.8 Flash el predeterminado era `medium`)
6. Para cambiar el nivel de pensamiento, poner en `thinking_level` dentro de `generation_config` de la petición uno de estos valores: `minimal`, `low`, `medium`, `high`, `xhigh`

### Empezar en high y ir bajando el nivel de pensamiento

1. Dejar la mayoría de las tareas en el valor predeterminado `high` (es el valor recomendado para codificación compleja, ejecución de agentes, llamadas a herramientas y tareas de conocimiento multimodal)
2. Si hay que reducir velocidad y tokens, probar en este orden: `medium` → `low` → `minimal` (`medium` va bien para codificación interactiva, prototipado de interfaz y llamadas a herramientas sensibles a la latencia; `low` para procesamiento masivo con razonamiento ligero; `minimal` para chat rápido, extracción y clasificación donde casi se apaga el pensamiento)
3. Subir a `xhigh` solo en problemas difíciles de codificación y de agentes de varios pasos donde `high` no basta (es el que más tokens y más latencia consume)
4. Comparar los resultados por nivel con tu propio conjunto de preguntas de evaluación (aquí conviene poner `max_output_tokens` alto para que la respuesta no se corte por el límite de salida)
5. Elegir como valor final el `thinking_level` más bajo que supere el criterio de calidad (es el orden que recomienda la documentación de Google AI Studio)

### Cuidar el caché y los límites de tokens

1. Si hay peticiones repetidas con una entrada de más de 4.096 tokens, comprobar que el caché implícito (implicit caching, el servidor recuerda y reutiliza el mismo contenido enviado hace poco) funciona por defecto y aplica un 95 % de descuento a los tokens acertados en caché (0,075 $ por millón de tokens de entrada)
2. Si en código antiguo quedan el campo `cached_content` o llamadas a `cachedContents` · `caches.create`, quitarlos (Helium no admite caché explícito)
3. Presupuestar teniendo en cuenta que también se facturan los tokens de pensamiento y las instrucciones internas del sistema y declaraciones de funciones para el grounding (la función de adjuntar resultados de búsqueda como base)
4. Si hace falta grounding de la Búsqueda de Google, comprobar que en el nivel de pago hay 5.000 usos gratuitos al mes (los comparten todos los modelos de Gemini 3 o superior), después 14 $ por cada 1.000 y un tope de 1.500 al día (el nivel gratuito no ofrece grounding)

### Repartir planificación y ejecución entre modelos distintos

1. Encargar los turnos de planificación y diseño a `gemini-4-neon` o `gemini-4-carbon` y pasar los turnos de ejecución y edición a `gemini-helium`
2. Para seguir en una misma sesión de conversación, pasar `previous_interaction_id` y mantener el estado de la conversación y el paso de pensamiento
3. En trabajos con subagentes paralelos (pequeños agentes que reparten subtareas y las ejecutan a la vez), hacer que el modelo superior planifique y que Helium se reparta la investigación, la consulta de archivos y la implementación

Helium va mejor para ejecutar y verificar rápido el plan que ha dejado puesto un modelo grande que para diseñar desde cero problemas abiertos difíciles. Por eso la combinación de Neon y Helium emparejados en una misma sesión aparece a menudo en la práctica.

## Qué tener en cuenta al aplicarlo

El primer número que hay que mirar es la tasa de alucinación. Helium subió la precisión de AA-Omniscience del 50 % al 56 %, pero en la misma evaluación la proporción de inventar lo que no sabe subió hasta el 18 % en xhigh, el 30 % en low y el 59 % en minimal. Como Hydrogen xhigh era del 8 %, subió más del doble incluso en el ajuste máximo.

- **Bajar el nivel de pensamiento dispara las alucinaciones.** El 18 % de xhigh es más bajo que el 50 % de Claude Opus 5.5 (max) y el 55 % de GPT-6.2 Sol (max), pero claramente retrocede frente a Hydrogen. Deja las preguntas en las que importan números, fechas y citas en `high` o más, y usa `minimal` solo para extracción, clasificación y enrutado. Contrasta la base de las respuestas con el original y, si hace falta, ata la base con el grounding de búsqueda del nivel de pago.
- **La fecha de corte de conocimiento es marzo de 2026.** La ficha del modelo indica que el corte de conocimiento es marzo de 2026 y que en algunas áreas puede ser más antiguo. Para noticias, precios y políticas recientes hay que añadir aparte el grounding de búsqueda o material actualizado.
- **No usar `xhigh` como si fuera el valor por defecto.** La ficha del modelo advierte que en niveles de pensamiento altos a veces gasta más tokens por el rendimiento. Con la misma tarea, `high` cuesta 2,28 $ y 6,4 minutos, y `xhigh` 3,80 $ y 11,0 minutos: cuesta un 67 % más y tarda un 73 % más. Sube a `xhigh` solo cuando `high` no baste, y es mejor elegir tras evaluar por niveles el más bajo. La ficha del modelo también anota como límite que en raras ocasiones se vuelve lento o da tiempo agotado.
- **En el nivel gratuito los datos se usan para mejorar productos.** La tabla de precios de AI Studio marca Yes en «Used to improve our products» para el nivel gratuito y No para el de pago. Es más seguro tratar los documentos sensibles en el nivel de pago.
- **En la app gratuita de Gemini, Helium se aplica automáticamente.** El blog de Google explica que los usuarios gratuitos usan Helium, mediante la selección automática de modelo, en las preguntas adecuadas. No des por hecho que Helium responde siempre; conviene mirar la etiqueta del modelo.
- **Entrada de varias formas, salida solo texto.** Artificial Analysis anotó que Helium recibe entrada de texto, imagen, vídeo y audio y que solo produce texto. Si necesitas imágenes o tablas como resultado, hay que añadir aparte un modelo o herramienta de generación de imágenes.
- **Quedan problemas de compatibilidad.** Si en código anterior de Hydrogen o 3.8 Flash se dejan tal cual los ajustes de muestreo y el caché explícito, los valores se ignoran o da error `400`. Los puntos concretos están en la primera pregunta del Q&A de abajo.

## Q&A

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">Al pasar de Hydrogen a Helium da error 400 o se rompen las llamadas a herramientas: ¿qué hay que quitar?</span></summary>
    <div class="qa-a"><p>La causa más común son los ajustes de muestreo que quedan en el código antiguo. Helium pide quitar de la petición <code>temperature</code>, <code>top_p</code> y <code>top_k</code>. Los valores de <code>temperature</code> y <code>top_p</code> dentro de rango los ignora el servidor, pero si están fuera de rango devuelve un error de validación <code>400</code>, y <code>top_k</code> no está admitido en Interactions API, así que da error <code>400</code> con cualquier valor.</p><p>El caché explícito también se quita. Como Helium no admite <code>cachedContents</code> ni <code>caches.create</code>, se borra el campo <code>cached_content</code> de la petición. En cambio, con entradas de más de 4.096 tokens, el caché implícito funciona por defecto y aplica un 95 % de descuento a los tokens de entrada acertados.</p><p>Si las llamadas a herramientas se rompen con <code>MALFORMED_FUNCTION_CALL</code>, es porque se ha hecho que el modelo emita llamadas a herramientas en JSON de texto crudo mediante instrucciones del sistema, sin declarar la herramienta. Basta con declarar de forma nativa la herramienta de llamada a funciones o limitar la respuesta JSON con salida estructurada. El estado de la conversación lo mantiene el servidor con <code>previous_interaction_id</code> en modo con estado, y en modo sin estado <code>step_list</code> hay que reenviar tal cual en todos los turnos los pasos <code>thought</code>, <code>processing_call</code> y <code>processing_result</code> recibidos.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">¿Qué ha cambiado en el tratamiento predeterminado de tokens al meter archivos PDF y de vídeo?</span></summary>
    <div class="qa-a"><p>En vídeo, si se omite <code>processing</code> en la parte de vídeo de una petición síncrona con la versión del SDK Google GenAI compatible, el valor predeterminado pasa a ser <code>"auto"</code>. El servidor enruta los clips cortos por el método estático (static) y los vídeos largos por el método agéntico (agentic), y en grabaciones largas ahorra hasta un 88 % de tokens. También se puede elegir a mano <code>"processing": "static"</code> o <code>"agentic"</code>. Eso sí, las peticiones con <code>background: true</code> caen a <code>"static"</code> si se omite <code>processing</code>, así que en trabajos de vídeo en segundo plano hay que indicar <code>"auto"</code>.</p><p>Si necesitas muestreo fijo a 1 FPS o usas una sesión sin estado <code>step_list</code>, indica <code>"processing": "static"</code> y, en las sesiones sin estado, conserva entre turnos los pasos <code>processing_call</code> y <code>processing_result</code>.</p><p>En PDF, si se omite la opción <code>processing</code>, no se extrae el texto integrado para enviarlo aparte: solo se envía la imagen de página renderizada a 288 DPI (<code>page_image</code>). Gemini lee el texto de esa imagen visualmente. Si hay que enviar también el texto extraído, se configura <code>content_layers</code> como <code>["page_image", "page_text"]</code>. Si se pasa solo <code>["page_text"]</code> se quita la imagen de página, y si se indica <code>page_text</code> se facturan los tokens del texto extraído.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">¿Cuándo se reparten Helium, Neon, Carbon y 3.5 Flash-Lite, y se pueden mezclar en una misma tarea?</span></summary>
    <div class="qa-a"><p>El reparto de papeles está claro. Helium es el modelo de gran volumen y alta velocidad que continúa a Hydrogen, y va bien para tareas de gran volumen, subagentes en paralelo, uso del ordenador, codificación y trabajo diario complejo. Google presenta la configuración en la que un modelo grande como Gemini Neon planifica y coordina problemas abiertos difíciles y Helium se encarga como subagente paralelo de investigar, consultar archivos e implementar.</p><p>El diseño de arquitecturas difíciles, la depuración, la ciencia y la verificación de seguridad se encargan a Gemini Carbon. Cuando en ingeniería de software compleja y tareas de conocimiento hacen falta inteligencia de frontera y una finalización rápida de extremo a extremo, va Gemini Neon. Las tareas de clasificación masiva, enrutado y latencia objetivo por debajo de 1 segundo siguen en manos de Gemini 3.5 Flash-Lite.</p><p>También se pueden mezclar. En una misma sesión multiturno, con <code>previous_interaction_id</code>, se envían los turnos de planificación a <code>gemini-4-neon</code> (para verificación de largo plazo, <code>gemini-4-carbon</code>) y los de ejecución a <code>gemini-helium</code>. Es la combinación que presenta la documentación de Google AI Studio en la sección «Pair models».</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">¿Ha mejorado frente a Hydrogen en seguridad, como ataques de inyección indirecta o riesgos biológicos y ciberseguridad?</span></summary>
    <div class="qa-a"><p>En ataques de inyección indirecta mejoró claramente. En la evaluación de inyección indirecta 2.0 de Gray Swan, la tasa de éxito de 15 intentos de inyección fue del 1,3 %, más baja que el 3,7 % de Hydrogen y que el 3,1~9,0 % de los modelos competidores de la misma categoría.</p><p>Con el riesgo biológico pasa lo mismo. En la evaluación de red team biológico de Gray Swan redujo los ataques biológicos exitosos a cerca de un tercio respecto a Hydrogen, mientras que la proporción de rechazo de preguntas científicas normales de nivel de posgrado bajó al 3,9 %, menos que Hydrogen (6,3 %). Los intentos de saltarse las restricciones para tareas imposibles se redujeron a la mitad, la elección de atajos en codificación bajó al 1,2 % (3,2 % en Hydrogen), y de 1.000 ejecuciones de agentes de varios pasos hubo menos de 1 acción errónea. En los casos en que un monitor en tiempo real bloqueó antes de ejecutar, Helium se detuvo sin reintentar.</p><p>En la evaluación de seguridad de la ficha del modelo frente a Gemini 3.8 Flash salió: seguridad imagen-texto +3,50 puntos, rechazos innecesarios −6,00 puntos (menos), seguridad multilingüe −0,40 puntos y tono de rechazo −2,00 puntos (empeora). En la evaluación Frontier Safety, la capacidad general aumentó frente a Gemini Argon, pero quedó por debajo del umbral (MCC), así que no hizo falta la evaluación completa de capacidad crítica. Eso sí, la ficha del modelo anota que los umbrales de capacidad crítica (CCL) de biología (CBRN) y ciberseguridad no se pudieron excluir incluso tras evaluaciones dirigidas adicionales.</p></div>
  </details>
</div>
