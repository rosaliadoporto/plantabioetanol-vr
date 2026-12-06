# Reto VR: planta de bioetanol

Recorrido de realidad virtual por una planta de bioetanol en tres zonas, hecho con A-Frame, para usar en clase con las gafas Meta Quest o en el ordenador.

- **Zona 1 · Exterior**: recepción de grano, almacenamiento de etanol, torre de refrigeración, recuperación de CO₂ y depuración de aguas.
- **Zona 2 · Fermentación y destilación**: molienda, licuefacción y sacarificación, fermentación y destilación (aquí está la contraseña).
- **Zona 3 · Deshidratación, DDGS y control**: tamices moleculares, centrífugas, secadero de DDGS, laboratorio y sala de control con el candado.

Contraseña del reto: `BIETANOL2026` (se cambia en la línea `const CONTRASENA` de `index.html`).

## Publicarlo en GitHub Pages

1. En GitHub, crea un repositorio **público** (por ejemplo `planta-bioetanol-vr`).
2. Pulsa **Add file → Upload files** y arrastra el contenido de esta carpeta: `index.html`, `aframe.min.js`, `README.md` y la carpeta `img`.
3. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**. Guarda.
4. En uno o dos minutos tendrás el enlace: `https://TU-USUARIO.github.io/planta-bioetanol-vr/`

## Usarlo en las Meta Quest

Abre el enlace en el navegador de las gafas y pulsa el botón de gafas VR (abajo a la derecha). Apunta con el mando y pulsa el gatillo para seleccionar:

- Iconos amarillos (i): información.
- Flechas verdes: cambiar de zona.
- Candado rojo: panel de control, donde se introduce la contraseña.

## Editar textos o posiciones

Todo el contenido está al principio del `<script>` de `index.html`, en el objeto `ZONAS`. Cada etiqueta tiene `u` y `v`, que indican su posición en la imagen panorámica (de 0 a 1, de izquierda a derecha y de arriba abajo).
