# eztaller_2

- `index.html`: CV / portafolio.
- `resumenes/`: sitio de documentación de resúmenes de asambleas (proyecto secundario).

## Resúmenes

`resumenes/index.html` lee `resumenes/<año>/00 Índice.md` y arma la navegación a partir de sus tablas
(`| # | [Video](archivo.md) | Descripción |`). Cada resumen se muestra en Markdown con índice lateral,
tabla «En esta página», navegación anterior/siguiente y búsqueda en todos los archivos (tecla `/`).

- Abrir desde un servidor (Laragon): `http://localhost/propios/eztaller_2/resumenes/`. Con `file://` el navegador bloquea la lectura de los `.md`.
- Rutas: `#/2026-2027` (índice), `#/2026-2027/05` (resumen 05), `#/2026-2027/05/<sección>`.
- Año nuevo: crear `resumenes/<año>/` con su `00 Índice.md` y agregar el año a `YEARS` en `resumenes/index.html`.
