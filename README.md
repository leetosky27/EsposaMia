# Para Leidy, con todo mi amor ♥

Una experiencia web romántica, interactiva y hecha especialmente para Leidy. Este pequeño sitio reúne recuerdos, sueños y detalles de Martín en una sola página para celebrar su historia juntos.

> **La idea del proyecto:** convertir una dedicatoria personal en un recorrido que Leidy pueda explorar a su ritmo: abrir un expediente de razones, recordar sus fotos, escuchar una canción y descubrir una carta y un mensaje final.

## Contenido

- **Acceso de bienvenida:** una pantalla inicial con una palabra clave y una transición con corazones.
- **Portada:** mensaje personal y la foto favorita de Leidy.
- **Sueño de matrimonio:** la foto `matrimonio.jpeg` acompaña el deseo de Martín de casarse algún día con ella, expresado sin presión.
- **«Mi Dormilona»:** un recuerdo íntimo y tierno que celebra la confianza y la tranquilidad de compartir ese momento.
- **Expediente del amor:** fichas interactivas de razones para amarla y admirarla, con guiños a sus estudios de Gestión Documental en el SENA.
- **Galería de recuerdos:** fotos en un diseño tipo mosaico; al pulsar una se abre en un visor ampliado.
- **Lo que hace única a Leidy:** sus perritos, su madurez, la paciencia y la tranquilidad que comparte con Martín, y su pasión por el América de Cali.
- **Canción dedicada:** reproductor con controles de reproducir, pausar y avanzar por la canción.
- **Carta abierta:** sobre animado que revela una carta personal.
- **Tiempo juntos y vales:** contador desde el 21 de febrero de 2022 y vales interactivos para compartir momentos.
- **Cierre especial:** al pulsar «Sí, te elijo a ti», aparece la foto `dedicador.jpeg` y la dedicatoria de Martín, acompañada por corazones.

## Archivos del proyecto

```text
EsposaMia/
├── index.html        # Página completa: estructura, estilos y JavaScript
├── README.md         # Esta guía
├── audio/
│   └── Manuel Turizo - Quiéreme Mientras Se Pueda (Letra).mp3
└── fotos/
	├── cumplelee.jpeg
	├── dedicador.jpeg
	├── dormilona.jpeg
	├── ellahermosa.jpeg
	├── juntitos1.jpeg
	├── juntos2.jpeg
	├── juntos3.jpeg
	├── matrimonio.jpeg
	└── perritos.jpeg
```

## Cómo abrirla

1. Descarga o clona el proyecto manteniendo juntas las carpetas `fotos` y `audio` y el archivo `index.html`.
2. Abre `index.html` en un navegador moderno.
3. Escribe la clave en la pantalla de entrada y navega por la página. La canción comienza únicamente cuando se pulsa su botón de reproducción.

No se necesitan Python, PHP, extensiones, paquetes ni un servidor: está hecha con **HTML, CSS y JavaScript nativos**. Los estilos y el código de interacción están dentro de `index.html`. La tipografía de Google Fonts necesita conexión a Internet; si no hay conexión, se usan fuentes alternativas del sistema.

## Personalización

En el objeto `CONFIG`, dentro del `<script>` al final de `index.html`, puedes cambiar:

- `password`: la clave para abrir la sorpresa.
- `startDate`: la fecha desde la que se calcula el contador. Ahora está configurada como `2022-02-21T00:00:00`.
- `memories`: nombres de fotos, textos, fechas de recuerdo y descripciones de accesibilidad de la galería.

Las fotos destacadas se referencian directamente en el HTML usando rutas relativas a `fotos/`. Si reemplazas o renombras una, actualiza también su atributo `src`. Para cambiar la canción, sustituye el archivo o modifica el `src` del elemento `<source>` dentro de la sección `id="cancion"`; conserva el tipo MIME adecuado al formato.

## Publicación

El sitio se puede publicar como página estática en GitHub Pages, Netlify o Vercel. Sube `index.html` junto con las carpetas `fotos/` y `audio/`; comprueba que los nombres y mayúsculas coincidan exactamente con las rutas usadas por la página.

### Privacidad y audio

La pantalla con clave es una **barrera visual**, no autenticación segura: la contraseña y el contenido están en el código del navegador, y los archivos de fotos y audio pueden descargarse si el sitio se publica. Si el repositorio o la página son públicos, cualquiera podría ver esos materiales. Para mantenerlos privados, conserva privado el repositorio y usa un hosting con control de acceso; una contraseña implementada solo en HTML no basta.

La canción incluida pertenece a su titular. Antes de publicar el sitio con el audio accesible públicamente, verifica que tengas permiso para compartirla o que el uso cumpla las condiciones de la plataforma elegida.

---

Hecho por Martín para Leidy, con mucho cariño. ♥
