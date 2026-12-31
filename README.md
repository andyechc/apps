# andyechc apps — Source de AltStore

Source personal de AltStore con las apps de andyechc: **Sonora**, **Air Sound**, **BatMonitor** y **GCM**.

En Sonora, el botón de compartir del reproductor arma una foto promocional o un video MP4 de 30 s para historias (vertical u horizontal) con portada, canción, artista, álbum, logo, lettering opcional «Escuchando ahora…» y el minuto exacto, sobre un fondo con la portada ampliada y difuminada. En Compartir historia se elige calidad **SD** (menos de 700 KB) u **HD** (hasta ~1.5 MB) y el video anima la barra de progreso; la modal usa botones glass solo con icono. Las letras se sincronizan con la canción y el karaoke sigue la letra palabra por palabra y sílaba por sílaba, en la hoja de letra y en la franja del reproductor; cada descarga desde Telegram busca y guarda sola la letra plana y la sincronizada, también como archivo `.lrc` junto al audio. La interfaz está en español e inglés y el icono es un monograma S + nota musical diseñado en Icon Composer; al tocar una canción o Play/Shuffle se abre la modal del reproductor, cuyo menú permite ir al artista, ir al álbum o borrar la canción (también desde cada canción). El pie del reproductor y las historias usan el logo S + nota. La biblioteca carga canciones de forma incremental y Artistas tiene índice alfabético tipo Contactos. Ajustes se organiza en secciones (Telegram con tu nombre, usuario y foto de perfil; Reproductor con transición En plano o Fundido, aleatorio y repetición; Almacenamiento; Descargas con solo Wi-Fi, límite de velocidad y letras automáticas; y Acerca de con comprobación de la última versión). Los artistas con créditos múltiples (coma, `&`, feat., etc.) se muestran como fichas independientes con su propia foto y biografía, y los álbumes con el mismo título y artistas en común se unifican en uno solo. La gestión de almacenamiento suma un menú de tres puntos con **Seleccionar** y **Eliminar todo** (con confirmación). Las listas mantienen sus portadas editables: collage automatico con una carátula por canción, elegir una carátula de la lista o importar una foto de la galería; los botones Play principales son redondos, con icono y glass en el accent.

**GCM** es una billetera local de tarjetas de regalo Visa y Mastercard: saldo, movimientos e historial, verificación en el dispositivo con conectores Vanilla Gift y PerfectGift (más extractor genérico con confirmación), arte procedural hecho a código por marca, proveedor y color elegido, y datos sensibles cifrados en el Llavero. No usa cuentas, nube ni fotos.

La **web y el resumen de apps** siguen los guidelines del portfolio (`andyechc.github.io`: tinta/papel/muted/acento `#346c6e`, Instrument Serif + Inter + Space Grotesk, grilla editorial, sin glows). Los **mockups de cada app** siguen el lenguaje visual de esa app: Sonora (Apple Music, purple `#7C5CFF`, colores del álbum), Air Sound (HIG, azul `#0090E9`), BatMonitor (dark `#080808`, verde `#2EE6A6`, M PLUS 1p para cifras) y GCM (Liquid Glass nativo, acento `#343DE0`, capturas reales 9:19.5 con el arte procedural de las tarjetas).

- **URL del source:** <https://andyechc.is-a.dev/apps/altstore.json>
- **Web:** <https://andyechc.is-a.dev/apps/>
- **Deep link:** `altstore://source?url=https%3A%2F%2Fandyechc.is-a.dev%2Fapps%2Faltstore.json`

En AltStore/SideStore: Sources (+) → pegá la URL → Add.

## Apps

| App | Bundle ID | Versión | Categoría | IPA |
|---|---|---|---|---|
| Sonora | `com.andyechc.sonora` | 1.0.13 (14) | entertainment | [Sonora-unsigned.ipa](https://github.com/andyechc/apps/releases/latest/download/Sonora-unsigned.ipa) |
| Air Sound | `com.andyechc.airsound.ios` | 1.0 (1) | utilities | [AirSound-unsigned.ipa](https://github.com/andyechc/air-sound/releases/latest/download/AirSound-unsigned.ipa) |
| BatMonitor | `com.andyechc.batmonitor` | 1.1 (2) | utilities | [BatMonitor-unsigned.ipa](https://github.com/andyechc/batmonitor/releases/latest/download/BatMonitor-unsigned.ipa) |
| GCM Gift Card Manager | `com.andyechc.gcm` | 1.0 (1) | finance | [GCM-unsigned.ipa](https://github.com/andyechc/apps/releases/download/gcm-v1.0/GCM-unsigned.ipa) |

Las IPAs van **sin firmar**: AltStore Classic las firma con tu Apple ID al instalar. El nombre del asset es fijo (`Sonora-unsigned.ipa`, `AirSound-unsigned.ipa`, `BatMonitor-unsigned.ipa`, `GCM-unsigned.ipa`). Para GCM usamos una URL por tag (`releases/download/gcm-v1.0/...`) en lugar de `releases/latest`, porque el `latest` del repo lo ocupa Sonora; al publicar una versión nueva de GCM hay que crear el release con `--latest=false` (ver **GCM iOS**).

## Marca y assets (guidelines del portfolio)

Tokens y reglas (los mismos de `andyechc.github.io`, ver su `AGENT.md`):

- Colores: tinta `#0a0a0a`, papel `#f2f0ea`, muted `#9a9891`, acento `#346c6e`, líneas `rgba(255,255,255,0.12)`. Un solo acento contenido; sin gradientes llamativos, sin neones, sin glows ni glassmorphism de más. El punto teal `#2dd4bf` vive **solo** dentro del logo.
- Tipografía: Instrument Serif (display, regular/italic), Inter (UI y body, 400/500/600) y Space Grotesk (títulos estructurales en mayúsculas, 500/700). Como máximo esos tres roles.
- Grilla editorial fija de 96px con líneas `rgba(255,255,255,0.035)` y máscara radial; mucho aire, reglas hairline, composiciones asimétricas.
- Botón primario: pill plano en `#346c6e` con texto papel; links secundarios subrayados (`quiet-link`).

Assets:

- `assets/logo.svg` — **copia exacta** de `static/logo.svg` del portfolio (æ + punto teal). Se usa siempre como `<img>` (nav, hero, footer, source row) para que renderice igual que en el portfolio; no re-tipografiar el logo a mano.
- `assets/source-icon-v3.png` — icono del source (1024×1024): `logo.svg` exacto sobre tinta plana `#0a0a0a`, sin grilla ni glow. AltStore lo recorta en círculo.
- `assets/source-header-v4.png` — header 3:2 (1500×1000) para el About del source (`headerURL`), editorial portfolio con los cuatro iconos de apps (Sonora, GCM, Air Sound y BatMonitor) y el copy de las cuatro apps. `source-header-v3.png` queda como asset histórico.
- `assets/og-v4.png` — preview social 1200×630 con las cuatro apps; `assets/og-v3.png` queda como histórico; `assets/apple-touch-icon-v2.png` — touch icon 180×180.
- `assets/sonora-icon-v2.png`, `assets/air-sound-icon.png`, `assets/batmonitor-icon.png` y `assets/gcm-icon.png` — iconos de apps (1024×1024). `sonora-icon-v2.png` es el monograma S + nota renderizado con Icon Composer; `gcm-icon.png` es el render 8-bit del icono de GCM hecho en Icon Composer; `sonora-icon.png` queda como asset histórico (caché).
- `assets/screenshots/` — mockups de presentación 1170×2535 (9:19.5 exacto), cada uno con el estilo de su app:
  - `assets/screenshots/sonora-v3/`: `sonora-01-reproductor.png`, `sonora-02-historia.png`, `sonora-03-artistas.png`, `sonora-04-almacenamiento.png`, `sonora-05-listas.png` y `sonora-06-letras.png`. Seis paneles 1170×2535 con composición editorial inspirada en mockups de App Store (titular grande centrado, subtítulo en pill blanca, descripción breve, iPhone con captura real y tarjetas flotantes superpuestas) sobre fondo negro con gradiente al accent purple y grilla editorial; las capturas son reales del simulador con hits populares (The Weeknd, Billie Eilish, Sabrina Carpenter, Kendrick Lamar, Bad Bunny, Taylor Swift, Lady Gaga & Bruno Mars y SZA). Las carpetas `screenshots/sonora/` y `screenshots/sonora-v2/` se retiraron al renovar la URL (cache busting de AltStore).
  - `assets/screenshots/air-sound/`: `air-sound-01-discovery.png` … `air-sound-03-mac.png` (capturas reales de la app).
  - `assets/screenshots/batmonitor/`: `batmonitor-01-resumen.png` … `batmonitor-03-estado.png` (capturas de la app BatMonitor).
  - `assets/screenshots/gcm-v1/`: `gcm-01-inicio.png`, `gcm-02-detalle.png`, `gcm-03-color.png`, `gcm-04-movimientos.png`, `gcm-05-verificacion.png` y `gcm-06-ajustes.png`. Seis capturas reales de GCM en 1170×2535 (9:19.5) en español, con el arte procedural de las tarjetas, la paleta de color del editor y la verificación simulada con `-mockLink`.
- `assets/fonts/` — Instrument Serif, Inter y Space Grotesk (subset latin woff2, self-hosted).
- `assets/site.css` + `index.html` — landing con los mismos tokens/componentes que el portfolio (nav pill flotante, hero tipográfico, spreads numerados para las cuatro apps, noticias en filas hairline, pasos y footer). GitHub Pages sirve desde la raíz gracias a `.nojekyll`.

## BatMonitor iOS

El IPA iOS se compila desde `../batmonitor/ios` (proyecto iOS 26+, versión 1.1 build 2) y se sube como asset `BatMonitor-unsigned.ipa` al release `v1.7` de `andyechc/batmonitor` (ese release también contiene el APK de Android; `releases/latest/download/BatMonitor-unsigned.ipa` resuelve al asset). El `Info.plist` usa `$(MARKETING_VERSION)` / `$(CURRENT_PROJECT_VERSION)` para que el IPA reporte 1.1 (2). La app iOS no incluye el soporte ANT que sí tiene Android; no anunciarlo en el resumen de iOS.

## GCM iOS

GCM se compila desde `../gcm` (iOS 26+, SwiftUI/SwiftData, versión 1.0 build 1) como IPA Release sin firma y se publica como asset `GCM-unsigned.ipa` en un release con tag `gcm-v1.0`:

```bash
cd ../gcm
xcodegen generate
xcodebuild -project GCM.xcodeproj -scheme GCM -configuration Release \
  -destination 'generic/platform=iOS' -derivedDataPath build/unsigned \
  CODE_SIGNING_ALLOWED=NO build
rm -rf build/dist && mkdir -p build/dist/Payload
ditto build/unsigned/Build/Products/Release-iphoneos/GCM.app build/dist/Payload/GCM.app
(cd build/dist && zip -qry GCM-unsigned.ipa Payload)
gh release create gcm-v1.0 build/dist/GCM-unsigned.ipa -R andyechc/apps \
  --latest=false -t "GCM 1.0" -n "Primera versión de GCM Gift Card Manager."
```

El bundle es `com.andyechc.gcm`, el `Info.plist` reporta `1.0` (1), `MinimumOSVersion` 26.0 y categoría `finance`. El `downloadURL` en `altstore.json` es fijo por tag: `https://github.com/andyechc/apps/releases/download/gcm-v1.0/GCM-unsigned.ipa`; el tamaño debe ser el de la IPA final (7.728.122 bytes en la 1.0). Las capturas viven en `assets/screenshots/gcm-v1/`; al renovarlas, usar una carpeta nueva (`gcm-v2/`).

Caché: AltStore y GitHub Pages cachean imágenes por URL. Al cambiar un icono, header, OG o screenshot, **usar un nombre de archivo nuevo** (v2, v3, v4, carpeta nueva) y actualizar `altstore.json`/`index.html`. Nunca pisar el mismo nombre.

`screenshots` en `altstore.json` es un array de URLs (9:19.5): AltStore las muestra con esquinas redondeadas. No volver a `screenshotURLs`: AltStore lo trata como legacy y asume 9:16.

## Cómo publicar una actualización

1. Generar la IPA Release sin firma de Sonora y empaquetarla con el nombre fijo:

```bash
cd ../sonora
xcodegen generate
xcodebuild -project Sonora.xcodeproj -scheme Sonora -configuration Release \
  -destination 'generic/platform=iOS' -derivedDataPath .build-unsigned \
  CODE_SIGNING_ALLOWED=NO build
rm -rf dist/Payload dist/Sonora-unsigned.ipa
mkdir -p dist/Payload
ditto .build-unsigned/Build/Products/Release-iphoneos/Sonora.app dist/Payload/Sonora.app
(cd dist && zip -qry Sonora-unsigned.ipa Payload)
```

2. Publicar el release en este repo con el asset de nombre fijo:

```bash
gh release create v1.0.5 ../sonora/dist/Sonora-unsigned.ipa -R andyechc/apps \
  -t "Sonora 1.0.5" -n "Notas de la versión…"
```

3. Actualizar en `altstore.json`: `version` (igual a `CFBundleShortVersionString`), `buildVersion` (`CFBundleVersion`), `date`, `size` (bytes exactos de la IPA), `localizedDescription` y, si cambian, `screenshots`. Commit y push a `main`.
4. Verificar `https://andyechc.is-a.dev/apps/altstore.json` y que `https://github.com/andyechc/apps/releases/latest/download/Sonora-unsigned.ipa` devuelva el tamaño nuevo.

Para GCM, seguir la sección **GCM iOS**: tag e URL propios (`gcm-v1.0`, `gcm-v1.1`, …), release con `--latest=false`, y actualizar `downloadURL` y `size` de su versión en `altstore.json`. No cambiar el `latest` de Sonora.

## Notas

- Mantener `identifier` (`com.andyechc.apps.source`), bundle IDs y nombres de assets (IPAs) para que las instalaciones existentes actualicen. Los assets visuales sí conviene versionarlos con nombre nuevo cuando cambian.
- **AltServer en macOS 27.2.1:** la versión 1.8.6 (105) tiene una regresión de Apple ID (`Apple.APIError -22410`) al iniciar sesión/instalar; usar **1.8.5 (103)** desde `https://cdn.altstore.io/file/altstore/altserver/1_8_5.zip` hasta que se publique un fix.
