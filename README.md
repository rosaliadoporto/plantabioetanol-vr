# Reto VR: planta de bioetanol

Recorrido de realidad virtual por una planta de bioetanol en tres zonas, hecho con A-Frame, para usar en clase con las gafas Meta Quest o en el ordenador.

- **Zona 1 · Exterior**: recepción de grano, almacenamiento de etanol, torre de refrigeración, recuperación de CO₂ y depuración de aguas.
- **Zona 2 · Fermentación y destilación**: molienda, licuefacción y sacarificación, fermentación (con vídeo) y destilación.
- **Zona 3 · Deshidratación, DDGS y control**: tamices moleculares (con imagen), centrífugas, secadero de DDGS, laboratorio y el terminal de la sala de control.

En el terminal de la sala de control sale una pregunta tipo test al azar sobre el proceso. Si se acierta, se muestra la contraseña `BIETANOL2026`. Si se falla, hay que esperar 15 segundos y sale otra pregunta. La contraseña se cambia en `const CONTRASENA`, la espera en `ESPERA_FALLO` y las preguntas en `PREGUNTAS` (la primera opción de cada una es la correcta; se mezclan al mostrarlas).

Las imágenes y vídeos de las etiquetas están en la carpeta `media`. Para añadir uno nuevo, guarda el archivo (horizontal 16:9; los vídeos en MP4) en `media` y añade `imagen: 'media/archivo.jpg'` o `video: 'media/archivo.mp4'` a la etiqueta en `ZONAS`.

## Publicarlo en GitHub Pages

1. En GitHub, crea un repositorio **público** (por ejemplo `planta-bioetanol-vr`).
2. Pulsa **Add file → Upload files** y arrastra el contenido de esta carpeta: `index.html`, `aframe.min.js`, `README.md` y las carpetas `img` y `media`.
3. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**. Guarda.
4. En uno o dos minutos tendrás el enlace: `https://TU-USUARIO.github.io/planta-bioetanol-vr/`

## Usarlo en las Meta Quest

Abre el enlace en el navegador de las gafas y pulsa el botón de gafas VR (abajo a la derecha). Apunta con el mando y pulsa el gatillo para seleccionar:

- Iconos amarillos (i): información.
- Flechas verdes: cambiar de zona.
- Candado rojo: terminal de la sala de control, con la pregunta que da la contraseña.

## Editar textos o posiciones

Todo el contenido está al principio del `<script>` de `index.html`, en el objeto `ZONAS`. Cada etiqueta tiene `u` y `v`, que indican su posición en la imagen panorámica (de 0 a 1, de izquierda a derecha y de arriba abajo).
