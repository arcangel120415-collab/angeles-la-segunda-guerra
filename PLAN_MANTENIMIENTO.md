# Plan de mantenimiento del universo web

## Regla principal
No renombrar ni borrar IDs de escenas. Cada clip, aunque cambie de video de YouTube, mantiene su `id` interno.

## Reemplazar un video publicado
1. Identificar el `id` de escena.
2. Cambiar solo `video`, `thumbnail` y, si hace falta, `descripcion`.
3. No tocar `orden`, `capitulo` ni `titulo` salvo que cambie la narrativa.
4. Probar localmente y luego publicar.

## Agregar un clip nuevo de una parte anterior
1. Crear una nueva escena con `id` único.
2. Asignar `orden` decimal o intermedio si va entre dos escenas existentes. Ejemplo: `orden: 2.5`.
3. Definir si es `escena`, `apendice`, `historieta` o `expansion`.
4. Vincularlo con el texto literal si existe, o marcarlo como expansión cinematográfica.

## Historieta
La historieta debe vivir en `assets/historieta/` y en un futuro archivo de datos separado, por ejemplo `data/historieta.json`, para no mezclar páginas de cómic con clips de video.

## Publicación
Primero se publica una versión estable. Luego cada cambio debe salir como versión nueva: v21, v22, v23, etc.


## Feedback de lectores

El widget flotante registra interacciones simples en Google Analytics: like_historia, dislike_historia, click_sugerencia, click_youtube_canal, unlock_attempt y unlock_success. Para cambiar la palabra semanal, editar ACCESS_CODE en script.js.

## v29 - Ajustes aplicados

- Botón flotante **Sugerencia** conectado al Google Form:
  https://docs.google.com/forms/d/e/1FAIpQLScy1i3MNMXtK9IlvR3hvCsLNIQb5Znpp0OoFuU4b7bfX7A_Jg/viewform?usp=publish-editor
- Tarjeta de **Madre de Teles / Reina del Mar** marcada como oculta hasta que tenga video propio.
- Ajustes responsive para que los botones no corten texto en móvil.

## v30 - Clip 25 agregado

- Se agregó **Ángeles: La Segunda Guerra – Clip 25 | La promesa de Azazel** al **Apéndice Azazel**, después de “El duelo y la ciudadela errante”.
- Link usado:
  https://youtube.com/shorts/q-otPuQbkH4?feature=share
- El “CONTINUARÁ” quedó ahora al final del Clip 25 para que el apéndice avance de forma natural.

## Pendiente para la siguiente tanda

- Revisar en GitHub Pages que la miniatura del Clip 25 cargue correctamente. Si YouTube no entrega `maxresdefault.jpg`, cambiarla por `hqdefault.jpg`.
- Cuando la Reina del Mar tenga video propio, quitar la marca de personaje oculto en `data/personajes.json`.


## v31 - Corrección puntual
- Se eliminó temporalmente la ficha `madre-teles` del JSON visible para que no se renderice la tarjeta de Madre de Teles/Reina del Mar.
- El botón Sugerencia ahora es un enlace directo al Google Form desde el HTML, sin depender del modal ni de JavaScript.
- Se agregó cache busting `?v=31` a `style.css` y `script.js` para evitar que GitHub Pages o el navegador sigan mostrando la versión anterior.


## v32
- Madre de Teles vuelve a aparecer como tarjeta bloqueada/revelación pendiente, sin imagen y con signo de pregunta, igual que Hades y otros personajes no revelados.
- Se elimina el filtro que ocultaba por completo `madre-teles`.
- Se actualiza caché a `?v=32`.

## v34
- Reemplazado favicon por emblema estilo portada: A ígnea, halo, espadas cruzadas y II.
- Forzado cache busting de iconos, CSS y JS a `?v=34`.
- Madre de Teles queda visible como tarjeta bloqueada con `?`, sin imagen ni ficha revelada.


## v35 - Clip 26 y Reina del Mar revelada
- Se agregó el Clip 26 “La Reina del Mar” después de “La hija arrebatada al océano”.
- Se reveló la tarjeta de Madre de Teles/Reina del Mar con imagen y ficha.
- Se actualizó el enlace de “La promesa bajo la luna” al nuevo short `iFJ7rl0JJCs`.
- Se mantuvo el ícono estilo portada de v34, Forms, Analytics, historieta emergente y Clip 25.


## v36 - Revisión lectura literal
- Corregido el bloque del Clip 26 "La Reina del Mar": la lectura vuelve a usar el texto literal del Capítulo IV del libro.
- El clip queda como complemento visual y no reemplaza ni resume el texto.
- Se retiraron dos líneas resumidas que habían quedado al final de "Subcapítulo 4.1".


## v42 — Pasajes de lectura pendientes de desbloqueo

- Mantiene visibles los clips de YouTube, sin cambiar sus URLs, orden, ID ni título.
- Solo los clips **21, 22 y 29** pasan a `lecturaEstado: "bloqueada"` en `data/escenas.json`. Su `lectura` es una lista vacía: **no contiene el texto literal del libro**.
- El texto difuminado de esos tres pasajes es exclusivamente **decorativo y ficticio**, creado en `script.js`. No contiene fragmentos auténticos del manuscrito.
- Las claves iniciales de la experiencia son: Clip 21 `ESFERA`, Clip 22 `ARES`, Clip 29 `ALMAS`. Hay que incluirlas en los clips/comunicaciones de YouTube para que los lectores puedan encontrarlas. No se supone que ya estén en los videos.
- Si un lector escribe una clave válida, el acceso se recuerda **solo en ese navegador** (`localStorage`). Por ahora recibe confirmación, pero no un texto literario, porque todavía no se ha liberado.
- Liberación futura: insertar en el correspondiente bloque la `lectura` literal aprobada, conservar `lecturaEstado: "bloqueada"` para que la clave validada sea necesaria en la interfaz. **Atención:** una vez subido el texto a un archivo público de GitHub Pages, se podrá inspeccionar; esto es un mecanismo narrativo y no protección criptográfica.
- El sistema heredado **“La puerta de la palabra”** con clave `PRIMERHIMNO` se mantiene **sin cambios**. Ya incluía en `script.js` un fragmento posterior del Capítulo IX (hasta la invocación de Hades). Debe decidirse en otra tarea si se conserva ese adelanto, se recorta o se migra; **no se alteró aquí para evitar romper un acceso previo**.
- El clip 29 conserva el título interno **“Subcapítulo 7.7”**, aunque su contenido corresponde al **Capítulo IX** del manuscrito; corregir la numeración en una revisión narrativa autorizada.
- No se tocaron apéndices, otras lecturas, personajes, historieta, Analytics, formulario, intro ni videos.

## v43 - Clip 30 y ficha Hades

- Se agregó La llamada a Hades (Clip 30, QB5v_yeDBUs) como expansión cinematográfica después de El mensaje al Olimpo (Clip 11), en la lectura y en la galería de videos. El grito de las almas (Clip 29) permanece al final.
- Se reveló Hades con su retrato original aprobado por el autor, convertido a JPG para la tarjeta existente. Se vincularon los clips 20 y 30; Poseidón también se vincula al 30.
- Se conservaron los pasajes bloqueados, claves, textos literales, apéndices, demás personajes, historieta, intro, estilos y servicios de la web. Se sincronizaron los cambios puntuales en los datos y fallbacks del script.
- Cache busting del script: v43.

## v44 - Actualización de la ficha de Hades

- Se amplió la presentación y el detalle de Hades a partir de su caracterización en el manuscrito del autor, sin revelar acontecimientos, planes concretos ni giros de la historia.
- Se sustituyó el retrato de rostro por una composición de cuerpo entero, generada a partir de las referencias visuales autorizadas de Hades y el encuadre de Zeus. Se actualizó la URL de la imagen para evitar caché anterior.
- Se conserva el nombre, categoría, estado, primera aparición y clips relacionados; la ficha mantiene el diseño y el comportamiento de las demás.
- Se preservan escenas, orden de videos, lecturas bloqueadas, textos literales, introducción, estilos y demás perfiles. Se sincronizó el texto de los dos orígenes de datos.
- Cache busting del script: v44.
