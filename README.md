# Wicked Lo — Página web (GitHub Pages)

Página de portafolio de Wicked Lo. Se publica con GitHub Pages desde la rama
`main` (raíz): https://wickedlo.github.io/wickedloph/

El `index.html` es autocontenido y usa rutas **relativas**, así que funciona
en la subruta `/wickedloph/` sin ajustes.

## Estructura de `assets/` que espera el index

El index **autodetecta** archivos por nombre fijo: prueba cada ruta y solo
muestra lo que existe. No hay que editar el código al agregar material; basta
subir el archivo con el nombre correcto en su carpeta.

| Carpeta | Archivos esperados | Uso en la página |
|---|---|---|
| `assets/01-portada-hero/` | `01.jpg` … `08.jpg` | Carrusel aleatorio de portada (hero). Solo se muestran las que existan. |
| `assets/galeria/moda/` | `01.jpg` … `08.jpg` (o `.webp`) | Galería, categoría Moda. |
| `assets/galeria/backstage/` | `01.jpg` … `08.jpg` (o `.webp`) | Galería, categoría Backstage. |
| `assets/galeria/eventos/` | `01.jpg` … `08.jpg` (o `.webp`) | Galería, categoría Eventos. |
| `assets/reels/` | `01.mp4` … `08.mp4` + portada `01.jpg` … `08.jpg` | Clips verticales 9:16. Cada reel lleva su portada con el mismo número. |

Opcional: `assets/galeria/galeria.json` (manifiesto). Si existe y tiene
entradas, el index lo usa en vez de autodetectar las carpetas de galería.

Notas:

- Los números son **slots del 01 al 08 dentro de cada carpeta** (reserva
  para ir llenando poco a poco). Las carpetas vacías se conservan con un
  archivo `.gitkeep` porque Git no guarda carpetas vacías.
- Reels: vertical 9:16, MP4 H.264, idealmente 1080×1920 y con faststart
  para que carguen rápido. La portada es un JPG con el mismo número.
- Fotos de galería: `.jpg` tiene prioridad sobre `.webp` si existen ambas.

## Carpetas reservadas de Lo (no las lee el index todavía)

Lo organiza su material local en categorías numeradas. De esas, ya existen
aquí como reserva:

- `assets/03-backstage/` (vacía)
- `assets/04-eventos-pasarela-nocturna/` (vacía)

El index actual **no** carga fotos desde esas carpetas numeradas: para que
una foto de backstage o eventos aparezca en la galería debe ir en
`assets/galeria/backstage/` o `assets/galeria/eventos/` con nombre
`01.jpg`…`08.jpg`. Si se quiere que el index lea directamente las carpetas
numeradas 01–08 de Lo, hay que ajustar el código del index.

## Regla para futuras subidas

Cuando Lo pase fotos o reels de una categoría, van en su carpeta
correspondiente de la tabla de arriba, con el siguiente número libre
(01–08) y, en reels, su portada JPG con el mismo número.
