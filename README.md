# NOS

Un escritorio minimalista para Windows 11, hecho en Rust: barra superior, dock y buscador, al estilo de un Mac.
Ligero (unos 15 MB de memoria) y sin navegador por dentro. En español y en inglés (elige solo según el idioma de Windows).

*A minimalist desktop for Windows 11 written in Rust: top bar, dock and launcher, Mac style. Lightweight (about 15 MB of RAM), no browser inside. Available in English and Spanish (picked from your Windows language).*

## Qué trae

- **Barra superior** con la app activa, reloj, programas, carpetas, volumen (también por app), red, bandeja y notificaciones.
- **Reproductor en la barra**: lo que suena (Spotify, YouTube, SoundCloud…) con su portada y los botones de pausa, siguiente y anterior. Al pulsarlo se abre un panel con un vinilo que gira, la letra sincronizada, una barra para saltar en la canción y el volumen de la app que suena.
- **Letra en el escritorio**: la letra de la canción aparece sobre el fondo, palabra a palabra y por estrofas, con el contorno del color de tu fondo (también con Wallpaper Engine). Sin tapar el centro ni los widgets; se enciende y apaga con clic derecho en el escritorio.
- **OBS desde la barra**: grabar, pausar y parar con un clic; al parar, NOS te pide el nombre del archivo. Panel con las pistas de audio en vivo y botón para silenciarlas.
- **Estado "Escuchando" en Discord** con la canción que suena (necesita una aplicación de Discord propia).
- **Dock** con miniaturas de las ventanas, autoocultar y apps fijadas que se reordenan arrastrando.
- **Buscador** con Alt+Espacio, para apps y carpetas.
- **Carpetas con [rustyfiles](https://github.com/gelenmedya/rustyfiles)**, un explorador de archivos en Rust mucho más rápido. NOS pregunta antes de instalarlo y se puede desactivar.
- **Vista rápida**: pulsa Espacio en el Explorador para ver un archivo sin abrirlo (imágenes, código, vídeo, música, comprimidos).
- **Widgets del escritorio**: reloj, tiempo, música, Steam, rendimiento y calendario, con varios estilos y tamaños.
- **Capturas de pantalla** propias (Win+Mayús+S o Impr Pant), también dentro de los juegos.
- **Modo juego**: con un juego a pantalla completa, la barra y el dock se apartan. Opción de resolución estirada 4:3.
- **Optimizador de Windows**: privacidad, publicidad y rendimiento. Todo se puede deshacer.
- **Actualizaciones automáticas** desde este repositorio: un bocadillo en el botón NOS avisa cuando hay versión nueva. Si una versión falla al arrancar, NOS vuelve sola a la anterior.
- **Modo shell (en pruebas)**: NOS puede sustituir a la barra de Windows del todo. Trae Alt+Tab propio, atajos Win+tecla, teclas de volumen y multimedia, y fondos animados (Wallpaper Engine, Lively).

## Descargas

Las versiones están en [Releases](../../releases). Descarga `NOS-x.y.z.zip`, descomprímelo donde quieras (no en "Archivos de programa") y abre `nos.exe`.

## Seguridad

- No inyecta nada en otros procesos, así que es compatible con los anticheats.
- No toca archivos de Windows.
- Para volver a la barra de Windows: menú NOS → "Volver a la barra de Windows…".
