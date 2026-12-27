# ♠ Rosco Royale ♥ · Noche de casino

Juego de rosco de letras en el que dos equipos compiten por un único rosco. La pantalla grande muestra el rosco y cada jugador participa desde su móvil escaneando un QR.

Todo está en un único archivo: `index.html`.

## Publicarlo en GitHub Pages

1. Crea un repositorio en GitHub y sube `index.html`.
2. En el repositorio ve a **Settings → Pages**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
3. Al cabo de un minuto tendrás la dirección `https://TU-USUARIO.github.io/NOMBRE-REPO/`. Ábrela en el ordenador que se conecta al proyector o la tele.

> Los QR solo funcionan si la página está publicada en internet. Si abres el archivo con doble clic (`file://`), los móviles no podrán entrar.

## Cómo se juega

1. **⚙️ Configurar**
   - Pon el nombre de cada equipo y añade a sus integrantes. Con la 👑 eliges al líder.
   - Ajusta el tiempo de cada equipo. Quién empieza se sortea, aunque también puedes elegirlo.
   - En **Rosco** puedes, para cada letra, elegir *Empieza por* o *Contiene*, escribir la pregunta y la respuesta, y añadir una pista (texto, foto o las dos).
   - Si una pregunta admite varias respuestas, sepáralas con `/`. Al comprobar no se tienen en cuenta las mayúsculas ni las tildes.
   - En **Guardar / cargar** puedes descargar la configuración a un archivo o cargar las preguntas de ejemplo.
2. **📱 Sala y QR**: cada equipo escanea **su** QR, toca su nombre (o lo escribe) y entra en la mesa.
3. **🎰 Partida**
   - El presentador pulsa **¡A jugar!** (o la barra espaciadora) y el reloj del equipo empieza a correr.
   - Desde el móvil, los jugadores envían sugerencias, que aparecen en la pantalla grande y en los móviles de su equipo.
   - El líder elige una sugerencia (o escribe su propia respuesta) y pulsa **Enviar respuesta**. También puede pulsar **Paso** o pedir la **Pista**.
   - Si la respuesta coincide, cuenta como acierto y el equipo sigue jugando. Si no coincide, el presentador decide si es fallo o si la da por buena (por ejemplo, si solo hay una falta de ortografía). Mientras la letra pueda pasar al otro equipo, la respuesta correcta queda oculta y solo se indica si se parece.
   - **Rebote:** si un equipo falla o pasa, el otro juega **esa misma letra**. Si acierta, la letra es suya y sigue jugando.
   - Si tampoco la acierta, el turno vuelve al primer equipo con la letra siguiente. Si alguno de los dos falló, la letra se cierra y se enseña la respuesta. Si los dos pasaron, la letra vuelve en la siguiente vuelta.
   - Cada equipo tiene su propio reloj, que solo corre en su turno. Si a uno se le acaba, el otro sigue solo.
   - Gana el equipo con más aciertos. Si empatan, gana el que tenga menos fallos.

También se puede jugar sin móviles: el presentador marca cada letra con los botones o con el teclado.

| Tecla | Acción |
|---|---|
| Espacio | Empezar o pausar el turno |
| 1 | Acierto (o «dar por buena») |
| 2 | Fallo |
| 3 | Paso |
| P | Mostrar la pista |

## Notas técnicas

- La pantalla y los móviles se comunican directamente con **PeerJS** (WebRTC) a través de su servidor público gratuito, así que no hace falta montar ningún servidor. Sí hace falta conexión a internet.
- La configuración y la partida en curso se guardan en el navegador (`localStorage`). Si recargas la pantalla grande, la partida sigue donde estaba y los móviles se reconectan solos.
- Las preguntas quedan fijadas al empezar: si las editas durante una partida, los cambios se aplican en la siguiente. Al salir de la pantalla de partida, el reloj se pausa.
- En un mismo equipo no puede haber dos móviles conectados con el mismo nombre.
- Si en algún caso aparecen QR nuevos, hay que volver a escanearlos.
- Las fotos que subes se reducen automáticamente. Si te sale un aviso de que no hay espacio, pon menos fotos o usa enlaces (URL) a las imágenes.
- Algunas redes muy restrictivas, como las de algunas empresas, bloquean WebRTC. En ese caso, prueba con los datos móviles.
