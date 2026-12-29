---
title: "Cómo usar Python y Copilot en Excel: límites de dispositivos y flujos con las fórmulas =PY y xl()"
date: 2026-12-18 18:00:00 +0900
lang: es
translation_key: python-in-excel-copilot
permalink: /es/posts/python-in-excel-copilot/
description: "Cómo ejecutar análisis de Python en Excel con =PY y el análisis avanzado de Copilot, traer datos por Power Query y los límites de cada dispositivo."
image:
  path: /assets/img/posts/2026-12-18-python-in-excel-copilot-cover.jpg
  alt: "Ilustración editorial de una cuadrícula de hoja de cálculo, un gráfico de barras y una nube dentro de un contenedor de líneas punteadas conectados entre sí"
toc: true
hidden: true
---

Para ejecutar análisis con Python en Excel no hace falta instalar Python en el PC. Basta con escribir `=PY` en una celda o lanzar una pregunta en el chat de Copilot: el cálculo se ejecuta en un contenedor aislado en la nube de Microsoft y solo el resultado entra en la hoja. Por esta estructura, eso sí, si se corta la conexión a internet las fórmulas se paran, y en Excel para iPhone, iPad y Android las fórmulas de Python pueden dar error. En este artículo repasamos primero el alcance y los límites que figuran en la documentación oficial, y después el orden de ejecución para seguirlo en la práctica.

| Criterio | Trabajo manual en Excel | Copilot y Python en Excel |
| --- | --- | --- |
| Agregaciones repetitivas | Copiar y pegar funciones | Una celda con `=PY` |
| Estadística compleja | Complementos y cálculo a mano | Bibliotecas de análisis integradas |
| Creación de gráficos | Ajustar formato uno a uno | Reproducible con código |
| Exploración de datos | Filtrar a mano | Preguntas en lenguaje natural |
| Datos externos | Importar a mano | Integración con Power Query |
| Trabajo en móvil | Posible tal cual | No se puede editar |

## Qué se puede hacer

Dentro de una hoja de Excel se pueden usar tal cual las herramientas de análisis de datos de Python, y sin saber programar se le puede pedir a Copilot el mismo análisis en Python. La clave es resolver estadísticas pesadas y limpieza repetitiva de datos dentro del mismo libro (un archivo de Excel) sin otro programa.

Python en Excel trae bibliotecas de serie. Con solo nombrarlas, se cargan desde el principio cinco: pandas (herramienta para datos en forma de tabla), NumPy (cálculo con arreglos numéricos), Matplotlib y seaborn (gráficos) y statsmodels (modelos estadísticos). Además se pueden cargar cuando haga falta bibliotecas como scikit-learn (aprendizaje automático), SciPy (cálculo científico), beautifulsoup4 (análisis de documentos web) o wordcloud. Así, trabajos como «combinar varias hojas y sacar la mediana por región», «encontrar valores atípicos en la tendencia de ventas» o «agrupar clientes por hábitos de consumo parecidos» se resuelven en una sola celda.

El resultado vuelve en dos formas. Una es un valor de Excel, y la otra un objeto de Python (un valor que conserva el resultado del cálculo en forma de Python y lleva un icono de tarjeta en la celda). Si el DataFrame (el objeto de datos tabulares de pandas) que contiene un resultado en forma de tabla se deja como objeto de Python, es cómodo seguir usándolo tal cual en el siguiente cálculo en Python. En cambio, si el resultado se despliega en la hoja como números o cadenas normales, se pueden aplicar encima directamente el formato condicional, las funciones o los gráficos de Excel. Los gráficos hechos con Matplotlib vuelven como imagen y se pegan en la hoja como una figura. Claro que, como el cálculo se ejecuta en la nube y no en tu PC, sin conexión no se mueve nada.

## Cómo se hace, paso a paso

El proceso es más corto de lo que parece. Con una suscripción de Microsoft 365 compatible y el Excel más reciente, se suben los datos a la hoja y se lanza el análisis con una celda `=PY` o con Copilot. Eso sí, los archivos externos tienen que pasar obligatoriamente por Power Query (la herramienta de importación y transformación de datos que trae Excel), así que conviene abrir ese canal desde el principio.

### Preparación: suscripción, actualización y conexión a internet

Aquí es donde primero se atasca uno. Python en Excel solo funciona en suscripciones de pago de Microsoft 365 (consumidor, comercial y educativo); no admite cuentas gratuitas de consumidor, licencias perpetuas (de un solo pago) ni licencias por dispositivo, ni entornos de activación de equipo compartido (SCA) en los que varios usuarios comparten el mismo ordenador. Si estás en alguno de esos casos, la función ni siquiera se abre.

1. Comprobar si mi suscripción es compatible (en empresas y negocios se admite en Windows Current Channel 2408 o superior, Mac 16.96 o superior y Excel para web; en las suscripciones Familia y Personal se ofrece en versión preliminar en web y Windows Current Channel 2405 o superior)
2. Poner el canal de actualización de Excel en Current Channel y actualizar a la compilación más reciente
3. Comprobar que hay conexión a internet (como el cálculo corre en la nube de Microsoft, sin conexión la fórmula no se ejecuta)
4. Comprobar que está activado el entorno conectado de Microsoft 365 (las funciones que se comunican con los servidores de Microsoft por internet, como el cálculo en la nube)
5. Abrir la pestaña `Fórmulas` en un libro nuevo y vacío y pulsar `Insertar Python`, o escribir `=PY` en una celda y elegir `PY` en la lista de autocompletado

Después de escribir `=PY`, se elige la entrada de autocompletado con la flecha abajo y Tab, o se añade el paréntesis y se escribe hasta `=PY(`, y la celda se convierte en un editor de Python. En ese estado se escribe directamente el código de Python en la celda. Entonces la celda lleva el icono PY, y la barra de fórmulas muestra el mismo icono.

### Referenciar rangos de celdas y elegir la forma de retorno

El único camino para llamar a datos de Excel desde el código de Python es la función `xl()`. Puede referenciar rangos, nombres, tablas, imágenes y conexiones de Power Query, y admite como opción el argumento `headers`, que indica si la primera fila es encabezado. Por ejemplo, `xl("A1:Z10", headers=True)` toma A1:Z1 como encabezado y trae el resto de columnas como datos tabulares. Si es una tabla, es más seguro usar el nombre y el calificador de rango completo, como `xl("MyTable[#All]", headers=True)`.

1. Con la celda de Python en modo de edición, seleccionar con el ratón las celdas o el rango que se quiere referenciar (la dirección del rango seleccionado se rellena sola en la celda)
2. Si hace falta, alternar entre modo de edición y de entrada con la tecla `F2` y ajustar la dirección a mano
3. Elegir el tipo de retorno en el menú de salida de Python de la barra de fórmulas o en `Salida de Python` del menú contextual de la celda (0 es valor de Excel, 1 es objeto de Python)
4. Para desplegar un resultado DataFrame en la hoja, pulsar el icono `Insertar datos` junto a la celda y elegir un valor como `arrayPreview`
5. Si el código se alarga, desplegar la barra de fórmulas (Ctrl+Shift+U) o activar el resaltado de sintaxis y el autocompletado con `Editor de código de Python en Excel`

Los resultados que vuelven como objeto de Python permiten abrir una vista previa pulsando el icono de tarjeta, así que es cómodo ver qué forma tiene una tabla grande. Si vuelven como valor de Excel, en cambio, el resultado se despliega tal cual en las celdas y se pueden aplicar de inmediato el formato condicional o funciones normales de Excel. Eso sí, si el valor se desborda por varias celdas y en las de abajo ya hay contenido, sale el error `#SPILL!`, así que conviene dejar vacío el espacio donde se va a desplegar el resultado.

### Traer primero los datos externos con Power Query

Aunque quieras usar `pandas.read_csv()` o `pandas.read_excel()` en el código de Python, no se ejecutan en este contenedor. Como el contenedor bloquea por completo la red, las llamadas a API externas y el acceso a archivos locales, en cuanto se llama a una función de ese tipo aparece el error `#PYTHON!`. El método correcto para datos externos es conectarlos primero con Obtener y transformar (Power Query), en la pestaña `Datos` de Excel, y llamar luego desde Python al nombre de esa conexión con `xl()`.

1. En la pestaña `Datos`, pulsar `Obtener datos` y elegir el origen: CSV, base de datos, servicio web, etc.
2. En la ventana de vista previa, elegir la tabla y pulsar la flecha junto a `Cargar` para entrar en `Load To...` y seleccionar `Crear solo conexión` (no hace falta desplegar la tabla en la hoja para usarla desde Python)
3. Anotar el nombre de la consulta que aparece en la ventana `Consultas y conexiones`
4. Escribir `xl("nombreDeConsulta")` en la celda de Python para recibirla como DataFrame
5. Pulsar `arrayPreview` en el icono `Insertar datos` para desplegar en la hoja el resultado procesado

Aquí hay un punto que estorba. Esta ruta de traer datos externos con Power Query y pasarlos a Python no se admite en Excel para web. Si estás trabajando en web, toca crear la consulta en Excel de escritorio o cambiar de enfoque y referenciar con `xl()` una tabla que ya esté subida a la hoja.

### Lanzar el análisis en Python preguntándole a Copilot

Copilot en Excel también usa análisis basado en Python para interpretar las preguntas. Busca y calcula los datos con forma de tabla dentro del libro y muestra la respuesta directa, junto con un bloque de código si hace falta. Eso sí, no admite datos no estructurados.

1. Pulsar el icono de Copilot en Excel para abrir el chat
2. Elegir la tabla con los datos que se quiere preguntar o poner el cursor dentro del rango
3. Escribir la pregunta en lenguaje natural en el chat y revisar la respuesta (se puede desplegar el bloque de código que acompaña a la respuesta para ver qué cálculo hizo y, si hace falta, pedir un resumen del código para verificar la lógica)
4. Seguir con las preguntas de seguimiento que aparecen debajo de la respuesta
5. Si el resultado no convence, pulsar la sugerencia de seguimiento `Get deeper results using advanced analysis mode` o escribir `Enter advanced analysis mode` en el chat
6. Editar directamente las celdas de Python creadas en la hoja nueva y actualizar cuando haga falta (para terminar, elegir `Stop advanced analysis`)

Las tablas o gráficos que aparecen en una respuesta normal del chat se insertan estáticamente en la hoja, así que más tarde no se actualizan solos. El modo de análisis avanzado, en cambio, crea celdas de Python editables en una hoja nueva, de modo que aunque cambien los datos originales se puede volver a ejecutar el mismo código y obtener el resultado más reciente. Hay una condición que conviene recordar: las funciones de edición de Copilot solo funcionan cuando la opción de cálculo está en `Automático`.

## Qué tener en cuenta al aplicarlo

La primera barrera que se encuentra uno es el dispositivo y el entorno, y la siguiente es el muro del contenedor en la nube. Si se abre en un dispositivo no compatible un archivo con fórmulas de Python, el libro se puede ver, pero en cuanto se recalcula una celda de Python aparece un error. Excel para iPad, iPhone y Android figura oficialmente en la lista de no compatibles, así que en movimiento es más seguro solo leer y dejar la edición para el escritorio o la web.

En la sintaxis de las fórmulas también hay restricciones considerables. La función `=PY` no se puede escribir ni ver directamente en la barra de fórmulas: el editor de Python la crea por ti y la mete en la celda. No se puede combinar con otras funciones de Excel, así que combinaciones como anidar una fórmula de Python dentro de `IF` o `SUM` ni siquiera se aceptan. El código de Python y el tipo de retorno, que son argumentos de la función, también tienen que ser valores fijos. En cambio, con la función `FORMULATEXT` se puede leer y comprobar la fórmula de Python que hay en la celda, y los complementos (add-in) pueden leer y escribir esta función.

También conviene repasar los errores que aparecen a menudo. Como el cálculo corre en la nube, si el resultado tarda aparece `#BUSY!`, y si pasa de 60 segundos hay que pulsar `Restablecer tiempo de ejecución` en el `grupo Python` de la pestaña `Fórmulas` o reconectar con Ctrl+Alt+Shift+F9. `#CONNECT!` se resuelve del mismo modo. Si aparece `#TIMEOUT!` por falta de tiempo de ejecución, se puede aumentar el límite de tiempo de las fórmulas de Python en `Archivo > Opciones > Avanzado`, en el apartado de cálculo de este libro. Si una fórmula de Python referencia una celda cuyo valor cambia a menudo, como la función `RAND`, sale `#CALC!`, y el mismo error aparece si los datos que se pueden procesar de una vez superan 100 MB. `#PYTHON!` tiene muchas probabilidades de ser un error de sintaxis; si se miran la salida estándar y el mensaje de error en la ventana de diagnóstico que se abre sola, la causa sale pronto.

En cuanto a seguridad, conviene saber que los datos no se guardan en la nube. El contenedor se mantiene mientras el libro está abierto o hasta que se agota el tiempo límite y, cuando termina su uso, se destruye, sin que queden datos entre sesiones ni entre usuarios. El código de Python no puede acceder a tu ordenador ni a tu cuenta, ni tocar la red o los tokens de usuario. Los datos no se comparten con terceros ni se usan para entrenar la IA de Copilot. Eso sí, las respuestas y el código que genera Copilot pueden equivocarse, así que conviene revisar el proceso de cálculo antes de fiarse de los números, y si Copilot modifica el libro directamente, los cambios guardados los ven tal cual las personas que colaboran contigo, por lo que es bueno recordar que se puede volver atrás con el historial de versiones.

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
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">¿En qué se diferencian el cálculo estándar y el premium, y por qué no se puede elegir el modo de recálculo manual o parcial?</span></summary>
    <div class="qa-a"><p>Los suscriptores de pago de Microsoft 365 solo pueden usar de serie el cálculo estándar y el recálculo automático, y además se ofrece un cálculo premium más rápido hasta un límite mensual fijo. Cuando se agota ese límite, durante el resto del mes se baja al estándar y se reinicia a principios del mes siguiente. Si notas que el cálculo se ha vuelto lento, lo primero es comprobar si apareció un aviso como <code>Limit Exceeded: You're using standard Python in Excel calculation speeds.</code></p><p>Para usar también el recálculo manual y parcial hace falta una licencia aparte del complemento Python in Excel. Si no tienes el complemento y eliges el modo manual o parcial, aparece <code>#BLOCKED!</code> junto con un aviso de que el modo de cálculo no es compatible. Si compraste el complemento y lo estás usando en varios ordenadores, la licencia puede tardar de 24 a 72 horas en reflejarse; en ese caso hay que pulsar <code>Archivo &gt; Cuenta &gt; Actualizar licencia</code> para renovarla a mano.</p><p>En los modos manual y parcial se detiene el recálculo automático y se gana velocidad durante el desarrollo, pero las celdas con valores antiguos se marcan con una raya. En ese caso hay que recalcular a mano con la tecla F9, con <code>Fórmulas &gt; Calcular ahora</code> o con <code>Calculate Now</code> en el icono de error junto a la celda desactualizada para que los números cuadren.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">¿Qué hago si en un archivo descargado de internet las fórmulas de Python no se ejecutan o aparece #BLOCKED!?</span></summary>
    <div class="qa-a"><p>Un libro descargado de internet o de una fuente no fiable sigue las mismas directivas de seguridad que cualquier otro archivo de Excel. En la Vista protegida (Protected View, la pantalla de seguridad que impide editar al abrir el archivo) las fórmulas de Python no se ejecutan, y tampoco funcionan por defecto en un libro abierto con Microsoft Defender Application Guard. Primero hay que mover el archivo a una ubicación de confianza, permitir la edición y volver a abrirlo.</p><p><code>#BLOCKED!</code> tiene varias causas. Si el entorno conectado de Microsoft 365 está apagado, hay que permitirlo en la configuración de privacidad; el mismo error sale también si no se cumplen los requisitos de licencia o versión o si se inició sesión con un tipo de cuenta no compatible. Cuando se han reciclado los recursos de cálculo o se ha superado el límite de conexiones, se arregla con <code>Fórmulas &gt; Restablecer tiempo de ejecución</code>, y si aparece <code>Python functions disabled</code>, se pulsa <code>Habilitar contenido</code> en la cinta o se pide al administrador.</p><p>Para cambiar las alertas de seguridad mismas mediante una directiva, en un símbolo del sistema con permisos de administrador se ajusta el valor <code>PythonFunctionWarnings</code> bajo <code>HKCU\\software\\policies\\microsoft\\office\\16.0\\excel\\security</code>. El valor 0 es el predeterminado y apaga todas las alertas de seguridad; 1 muestra una barra de aviso al abrir archivos con fórmulas de Python, y 2 bloquea todas las funciones de Python de ese libro y las devuelve como <code>#BLOCKED!</code>. Por ejemplo, se ejecuta así: <code>reg add HKCU\\software\\policies\\microsoft\\office\\16.0\\excel\\security /v PythonFunctionWarnings /t REG_DWORD /d 1 /f</code>.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">He repartido celdas de Python por varias hojas y no encuentra las variables. ¿Cómo fijo el orden de cálculo y la configuración inicial?</span></summary>
    <div class="qa-a"><p>Python en Excel calcula en orden de fila en la hoja, primero de arriba abajo. Recorre una fila de la columna A a la XFD de izquierda a derecha y luego baja a la fila siguiente. Este orden se mantiene también al pasar de una hoja a otra, siguiendo el orden de las hojas del libro, así que la hoja con los datos y las variables del análisis tiene que ir antes que la hoja que los calcula. Si la celda que define una variable está detrás de la celda que la referencia, no encuentra el nombre y da error.</p><p>Por eso la documentación oficial recomienda reunir las sentencias import y las distintas configuraciones en la primera hoja de cálculo del libro. También se puede dejar la primera hoja vacía como uso exclusivo de inicialización. La carga de bibliotecas, además de escribirse tal cual en la celda, se puede gestionar en el panel que se abre con <code>Fórmulas &gt; Inicialización</code>, que hace un papel parecido al <code>init.py</code> de un proyecto de Python local y se aplica por separado a cada libro.</p><p>En ese panel, junto a las sentencias que cargan NumPy, pandas, Matplotlib, statsmodels y seaborn, vienen de serie <code>import excel</code>, <code>import warnings</code>, <code>warnings.simplefilter('ignore')</code>, <code>excel.set_xl_scalar_conversion(...)</code> y <code>excel.set_xl_array_conversion(...)</code>. Las sentencias de bibliotecas de delante se pueden cambiar o borrar, pero las cinco últimas es más seguro dejarlas, porque borrarlas puede desajustar el cálculo. Conviene recordar también que cambiar la configuración inicial afecta igualmente al análisis en Python de Copilot en Excel.</p></div>
  </details>
  <details class="qa-item">
    <summary class="qa-q"><span class="qa-badge">Q</span><span class="qa-q-text">¿Se pueden sustituir las macros VBA o las tablas dinámicas existentes por fórmulas de Python, o usarlas juntas?</span></summary>
    <div class="qa-a"><p>En resumen: sustituir no se puede, solo convivir. Las funciones de Python no pueden devolver objetos como macros, código VBA u otras fórmulas, y el código de Python no puede acceder a fórmulas, gráficos, tablas dinámicas, macros ni propiedades VBA dentro del libro. Lo único que puede leer y escribir son los valores de celdas indicados con <code>xl()</code> y los datos que entran por una conexión de Power Query. La automatización con macros, como pulsar un botón y generar un informe y guardar el archivo, tiene que quedarse tal cual en VBA.</p><p>Con las tablas dinámicas pasa igual: las celdas de Python no pueden crearlas ni cambiar sus campos directamente. Pero si el resultado de Python se devuelve como valor de Excel y se despliega en la hoja, ese rango sí se puede usar como origen de una tabla dinámica o de un gráfico de Excel. Al contrario, también funciona la combinación de leer con <code>xl()</code> celdas de resultado de una tabla dinámica ya creada. Es decir, es más realista repartir papeles: las celdas de Python se ocupan de los cálculos de agregación y análisis, y VBA y las tablas dinámicas de los disparadores de automatización y del formato de los informes.</p></div>
  </details>
</div>
