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
| `assets/01-portada-hero/` | `01.jpg` … `08.jpg` (+ `04.mp4`/`04-poster.jpg`) | Carrusel de portada (hero): video oscuro primero, luego fotos, B/N → color al pasar el cursor. Sin panel ni álbum en hero (decisión de Lo, 2027-01-01; se puede retomar más adelante). |
| `assets/galeria/moda/` | `01.jpg` … `08.jpg` (o `.webp`) | Galería, categoría Moda. |
| `assets/galeria/backstage/` | `01.jpg` … `08.jpg` (o `.webp`) | Galería, categoría Backstage. |
| `assets/galeria/eventos/` | `01.jpg` … `08.jpg` (o `.webp`) | Galería, categoría Eventos. |
| `assets/reels/` | `01.mp4` … `08.mp4` + portada `01.jpg` … `08.jpg` | Clips verticales 9:16. Cada reel lleva su portada con el mismo número. |

Opcional: `assets/galeria/galeria.json` (manifiesto). Si existe y tiene
entradas, el index lo usa en vez de autodetectar las carpetas de galería.
Para textos usar `assets/captions.json` (ver abajo), no ese manifiesto.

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
(01–08) y, en reels, su portada JPG con el mismo número. Si Lo da el
título y la nota de esa foto/reel, se escriben en `assets/captions.json`
en su categoría/slot y ese archivo se sube junto con el material.

## Captions: título y nota por foto/reel (`assets/captions.json`)

Los textos de cada tarjeta se gestionan en **`assets/captions.json`**, sin
tocar el código. Cada foto o reel se identifica por su **categoría y su
número de slot 01–08** (el mismo número del archivo):

```json
{
  "galeria": {
    "moda":      { "01": { "titulo": "Silueta en Estudio I", "nota": "Editorial minimalista…" } },
    "backstage": { "01": { "titulo": "", "nota": "" } },
    "eventos":   { "01": { "titulo": "", "nota": "" } }
  },
  "reels":   { "01": { "titulo": "", "nota": "" } },
  "portada": { "01": { "titulo": "", "nota": "" } }
}
```

- La tarjeta muestra `NO. nn · Categoría`, el título en mayúsculas y la nota
  debajo, con el mismo estilo de siempre. La categoría sale de la carpeta
  (`moda` → Moda, etc.); opcionalmente se puede forzar con `"categoria"`:
  `"Moda"`, `"Backstage"` o `"Eventos"`.
- `titulo`/`nota` vacíos = no se muestra ese texto (la foto real sin caption
  se ve con título genérico tipo «Moda 01» y sin nota). Si `captions.json`
  falta o está dañado, la página funciona igual con los textos por defecto.
- Opcionales por foto de galería: `"descargar": true/false` (botón
  DESCARGAR), `"bloqueada": true/false` y `"pin": "1234"` (tarjeta privada
  con PIN). Ojo: el PIN queda visible en este archivo público; es solo una
  barrera visual, no seguridad real.
- `reels`: título, nota y categoría de cada clip. `portada`: título/nota
  reservados, hoy sin uso en hero (sin panel ni álbum en portadas).
- Los textos con `"_ejemplo": true` son los de la plantilla (Silueta en
  Estudio I, Preparación Tras Bastidores, Pasarela Nocturna, etc.): solo se
  ven mientras no haya fotos reales de galería y **nunca** se aplican a una
  foto real subida. Para usar uno en una foto real, se edita el texto y se
  borra la línea `_ejemplo`.
- Cuando aparece la primera foto real de galería, las 6 tarjetas de ejemplo
  (con fotos de Unsplash, incluida la bloqueada con PIN) desaparecen y solo
  se muestran las fotos reales detectadas.
- No usar `assets/galeria/galeria.json` para captions: ese manifiesto, si
  existe, **sustituye** la autodetección y habría que listar cada foto a
  mano. `captions.json` es solo la capa de textos sobre la autodetección.

## Blog (artículos 01–09, `assets/blog.json`)

Sección **Blog** en la navegación, después de Talleres. Tarjetas de
artículos **01–09** con el mismo efecto de la galería: al pasar el cursor
la portada se funde a panel oscuro `#141414` con kicker amarillo
`#FFE500`, título blanco, leyenda gris y **LEER →**. Al tocar se abre el
artículo con su texto y galería **01–06**.

| Archivo | Uso |
|---|---|
| `assets/blog/01.jpg` … `09.jpg` (o `.webp`) | Portada de cada artículo. Sin portada se ve placeholder «Blog nn». |
| `assets/blog/<nn>/01.jpg` … `06.jpg` (o `.webp`) | Galería dentro del artículo `nn`. Solo se muestran las que existan; si no hay, se usa la portada. |
| `assets/blog.json` | Textos editables, sin tocar código. |

Escribir un artículo = editar su slot en `assets/blog.json` y subir
portada/fotos con esos nombres:

```json
"01": {
  "titulo": "Fashion Night Venezuela",
  "leyenda": "La noche que la pasarela brilló en Maracaibo.",
  "categoria": "Pasarela",
  "fecha": "01 ENE 2027",
  "texto": [
    "Primer párrafo del artículo…",
    "Segundo párrafo…"
  ]
}
```

- `texto` es una lista: cada texto entre comillas es un párrafo.
- Slot vacío = tarjeta placeholder «Artículo nn»; se llena al escribir.
- Las carpetas `assets/blog/01/`…`09/` se conservan con `.gitkeep`.
