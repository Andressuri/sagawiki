# SagaWiki

Wiki personal para sagas de libros: personajes, clanes, lugares y glosario, con mapa de relaciones interactivo y modo sin spoilers por libro. Es una web instalable (PWA): se abre con un link y se agrega a la pantalla de inicio como una app, y funciona sin internet.

Viene precargada con la wiki de Crepúsculo (hasta el libro 2).

## Qué hace la versión 0.2

- Varias sagas, cada una con su lista de libros.
- Fichas de personaje, clan, lugar y término, con grupo, descripción y libro de primera aparición.
- Selector "Voy en el libro N": oculta las fichas y relaciones de libros que aún no se leen.
- Mapa de relaciones:
  - arrastrar nombres, mover el fondo, acercar y alejar;
  - tocar un nombre para abrir su ficha o conectarlo con otro;
  - tocar una línea para editar o quitar la relación;
  - agregar personajes nuevos desde el mapa;
  - los miembros de un clan se conectan solos con líneas punteadas (según el campo "Clan o grupo").
- Copia de seguridad: copiar o descargar todos los datos y volver a importarlos.
- Los datos se guardan en el navegador del celular.

## Publicarla en GitHub Pages (una sola vez)

1. Crea un repositorio en GitHub y sube todo el contenido de esta carpeta a la rama `main`.
2. En el repositorio: **Settings, Pages, Source: GitHub Actions**.
3. Entra a la pestaña **Actions**: el flujo "Publicar en GitHub Pages" se ejecuta solo. Al terminar muestra la dirección de la web, parecida a `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.
4. Cada vez que subas cambios a `main`, la web se actualiza sola.

## Instalarla en el celular

Abre el link en Chrome, toca el menú de tres puntos y elige **Instalar app** (o **Agregar a pantalla de inicio**). Queda con ícono propio y abre en pantalla completa.

## Estructura

- `site/index.html`: toda la app (HTML, estilos y JavaScript).
- `site/manifest.webmanifest`: nombre, colores e íconos para instalarla.
- `site/sw.js`: permite usarla sin internet.
- `site/icon-*.png`: íconos de la app.
- `.github/workflows/pages.yml`: publica la carpeta `site` en GitHub Pages.

## Próximos pasos

- Paquetes de datos por saga, con información oficial etiquetada por libro, que se suma a las notas propias al terminar cada libro.
- Fotos en las fichas.
- Relaciones con dirección y tipos con color.


## Novedades v0.3
- Guardado en IndexedDB con versión de datos: al actualizar la app tus datos se convierten, nunca se borran.
- Copia automática diaria (últimas 20) y antes de cada cambio grande; se restauran desde Ajustes.
- Copia de seguridad con fotos: «Enviar copia» (WhatsApp/Drive), copiar texto o descargar. Aviso si pasan 14 días sin copia.
- Fichas: «Mis notas» (tuyas) separadas de «Del libro» (se desbloquea al terminar el libro), foto, enlaces [[Nombre]].
- Progreso por libro y capítulo, mapa con tipos/colores/flechas, cronología, tamaño de letra, opciones de saga, importar paquete de datos.
- Botón atrás del celular funciona entre pantallas.

## Novedades v0.4
- Ajustes: el selector de tamaño de letra ahora es grande y se ve completo.
- Editor de fichas: sección «Relaciones» para conectar con otras fichas al crear o editar.
- Mapa: pantalla completa, zoom con dos dedos, mapa más amplio y botón «Ordenar mapa».

## Novedades v0.5
- Nota rápida en cada ficha (sin abrir el editor).
- «Vistas hace poco»: atajos a las últimas 5 fichas consultadas.

## Novedades v0.6
- En los resúmenes y en «Del libro», los nombres de personajes, lugares, clanes y términos son enlaces a su ficha (solo la primera vez que aparecen en cada sección).
- Datos oficiales de los libros 2, 3 y 4 para más personajes.
- Botón «Ayuda» en la pantalla principal (copias, recuperar, marcar lectura, notas). Guía en PDF aparte: Guia_SagaWiki.pdf.
