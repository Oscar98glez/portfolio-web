# Portfolio — Oscar González Luque

Portfolio personal de desarrollador de aplicaciones web. Sitio estático en HTML, CSS y JavaScript, sin dependencias.

- `index.html` — la web
- `cv.html` — fuente del CV (se exporta a `CV_Oscar_Gonzalez_Luque.pdf`)
- `foto.jpg` — foto de perfil
- `proyectos/` — capturas (`.jpg`/`.png`, 16:10) y vídeos cortos (`.mp4`) de las demos

## Añadir un proyecto personal

Las tarjetas de la sección **Proyectos** se generan desde la lista `PROYECTOS`, al principio del `<script>` de `index.html`. Para añadir una app, copia uno de sus bloques `{ ... }` y rellena:

| Campo | Qué es |
|---|---|
| `nombre`, `tipo`, `estado`, `descripcion` | Textos de la tarjeta (`estado` es opcional, p. ej. «En desarrollo») |
| `funciones` | Opcional: lista de `['Módulo', 'qué hace']` que sale como viñetas |
| `etiquetas` | Lista de chips: tecnologías |
| `demo` | URL pública de la demo. Vacío = «Demo próximamente»; `false` = sin botón de demo |
| `acceso` | Opcional: texto bajo los botones, p. ej. usuario y contraseña de la demo |
| `codigo` | URL del repositorio. Vacío = no aparece el botón |
| `imagen` | Captura, p. ej. `proyectos/mi-app.jpg`. Vacío = vista de ejemplo |
| `video` | Grabación corta en bucle, p. ej. `proyectos/mi-app.mp4` (tiene prioridad sobre la imagen) |
| `color` | Color de acento de la tarjeta |
