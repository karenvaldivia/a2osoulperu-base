# SOULITE Voting Center 3.0

## Publicar gratis
1. Crea una cuenta en https://github.com/signup y un repositorio público en https://github.com/new llamado TUUSUARIO.github.io (sustituye TUUSUARIO por tu usuario real).
2. Descomprime el ZIP. Sube `index.html`, `app.js`, `config.js`, `icon.svg` y `manifest.webmanifest` a la raíz del repositorio mediante Add file > Upload files. Commit changes.
3. Settings > Pages > Deploy from a branch > main > / (root) > Save. Consulta la URL que indica Pages. La web empieza en modo demo.
4. Para actualizar diseño, reemplaza los archivos correspondientes y haz Commit changes. Conserva la dirección.

## Conectar Google Sheets
1. Crea una hoja de cálculo en Google Sheets. Archivo > Importar > Subir `votaciones.csv` > insertar nueva hoja. Repite con `recursos.csv`. Renombra las pestañas Votaciones y Recursos. Conserva la primera fila (cabeceras exactas). Elimina o sustituye todos los ejemplos antes de publicar datos reales.
2. Formatea created, start, end y updated como texto sin formato antes de introducir datos; usa fechas ISO con zona explícita: `2026-12-15T09:00:00-05:00` (Perú) o `2026-12-15T23:00:00+09:00` (Corea). Si Sheets convirtió fechas al importar, corrígelas manualmente. No uses fechas ambiguas ni horas sueltas.
3. Archivo > Compartir > Publicar en la web. Selecciona solamente Votaciones y formato CSV, publica y copia la URL generada. Repite con Recursos. Activa republicación automática si aparece esa opción. Las hojas publicadas son públicas: no incluyas datos privados. Comparte permisos de edición solo con administradoras.
4. Edita `config.js` en GitHub (icono lápiz). Pega la URL CSV de Votaciones en votesCsv, la URL CSV de Recursos en resourcesCsv y cambia demo a false. Commit changes. Si la hoja no devuelve CSV públicamente, aparecerá un aviso; no se inventarán datos. Prueba en incógnito. Los cambios se consultan al abrir la página y cada cinco minutos mientras está abierta; Google puede tardar en republicar.
5. Las imágenes requieren una URL HTTPS pública que devuelva la imagen directamente. Puedes subirlas a una carpeta `imagenes` en GitHub y usar `imagenes/banner.jpg` o URL pública. No pegues un enlace de vista previa de Drive. Los enlaces de votación deben ser los reales; si la app no tiene enlace directo usa su página oficial y acláralo en tip.

## Campos de Votaciones
- id: identificador único estable, por ejemplo kiwi-dawards-r1. No lo cambies después de compartir.
- app, name: aplicación y nombre de votación.
- created, start, end: publicación, apertura y cierre. Obligatorios; cierre posterior a apertura.
- priority: high, normal o low.
- logo, banner: URL de imagen pública o ruta relativa.
- prizeTypes: uno o varios tags separados por |, ejemplo `Premio físico|Publicidad|Banner en app|Difusión|Programa musical|Reconocimiento`.
- prize, goal: descripción del premio y objetivo.
- bonusMultiplier, bonusMinutes: ejemplo 2 y 60, solo si confirmado. Vacío si no aplica. bonusDetails: qué votos participan.
- freeVotes, tip: recomendaciones verificadas.
- tutorial, video, url, source: guía escrita, video, enlace de votación, anuncio oficial.
- updated: fecha ISO de verificación manual.
- result: escribe Victoria solo después de confirmar la victoria. La web no comprueba los resultados por sí misma.

## Recursos
Cada fila: app, notes, guide (URL guía), video (URL video), prices (URL tabla de precios), freeVotes (URL guía de recolección).

## Automatizaciones y límites
Los contadores calculan el tiempo con el reloj del dispositivo. El estado cambia solo: próxima, abierta, cierra hoy (Perú), últimas 3 h, última hora, finalizada. El bonus se activa visualmente según los datos registrados; no concede votos. Se comparten enlaces a tarjetas y se descargan eventos .ics de 15 minutos antes del cierre hasta el cierre. El usuario debe importarlos a su calendario. El navegador permite añadir acceso directo a inicio según plataforma; no incluye funcionamiento sin conexión ni notificaciones push. No hay analítica de visitas instalada. No obtiene información de las apps de forma automática. Los resultados y cambios oficiales deben verificarse manualmente. No se incluyen logos oficiales, banners reales ni enlaces inventados.

## Prueba local
Abre index.html desde la carpeta descomprimida para el modo demo. La conexión real a Sheets debe probarse desde GitHub Pages con tus URLs públicas. El archivo HTML de vista previa independiente es solo una demo y no se necesita subirlo.

## Versión 4.0
- Favoritos personales por navegador (localStorage); usa IDs únicos y permanentes.
- Ver tutoriales abre una modal con enlaces propios de la votación y recursos comunes por app. En recursos.csv, download y register son opcionales.
- Todas muestra bloques separados: activas, próximas y finalizadas. El cambio ocurre automáticamente al cierre. El resultado se registra manualmente en result.
- La configuración inicial sigue en modo demo. Cambia demo a false y configura los CSV publicados antes de compartir como sitio oficial.
