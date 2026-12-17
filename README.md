# andyechc apps — Source de AltStore

Source personal de AltStore con las apps de andyechc, siguiendo los guidelines de diseño del portfolio (`andyechc.github.io`).

- **URL del source:** <https://andyechc.is-a.dev/apps/altstore.json>
- **Web:** <https://andyechc.is-a.dev/apps/>
- **Deep link:** `altstore://source?url=https%3A%2F%2Fandyechc.is-a.dev%2Fapps%2Faltstore.json`

En AltStore/SideStore: Sources (+) → pegá la URL → Add.

## Apps

| App | Bundle ID | Versión | Categoría | IPA |
|---|---|---|---|---|
| Sonora | `com.andyechc.sonora` | 1.0.3 (4) | entertainment | [Sonora-unsigned.ipa](https://github.com/andyechc/apps/releases/latest/download/Sonora-unsigned.ipa) |
| Air Sound | `com.andyechc.airsound.ios` | 1.0 (1) | utilities | [AirSound-unsigned.ipa](https://github.com/andyechc/air-sound/releases/latest/download/AirSound-unsigned.ipa) |

Las IPAs van **sin firmar**: AltStore Classic las firma con tu Apple ID al instalar. El nombre del asset es fijo (`Sonora-unsigned.ipa`, `AirSound-unsigned.ipa`); al publicar un release nuevo con el mismo nombre, `releases/latest/download/...` y las actualizaciones del source siguen funcionando sin tocar URLs.

## Marca y assets (guidelines del portfolio)

Tokens y reglas (los mismos de `andyechc.github.io`, ver su `AGENT.md`):

- Colores: tinta `#0a0a0a`, papel `#f2f0ea`, muted `#9a9891`, acento `#346c6e`, líneas `rgba(255,255,255,0.12)`. Un solo acento contenido; sin gradientes llamativos, sin neones, sin glows ni glassmorphism de más. El punto teal `#2dd4bf` vive **solo** dentro del logo.
- Tipografía: Instrument Serif (display, regular/italic), Inter (UI y body, 400/500/600) y Space Grotesk (títulos estructurales en mayúsculas, 500/700). Como máximo esos tres roles.
- Grilla editorial fija de 96px con líneas `rgba(255,255,255,0.035)` y máscara radial; mucho aire, reglas hairline, composiciones asimétricas.
- Botón primario: pill plano en `#346c6e` con texto papel; links secundarios subrayados (`quiet-link`).

Assets:

- `assets/logo.svg` — **copia exacta** de `static/logo.svg` del portfolio (æ + punto teal). Se usa siempre como `<img>` (nav, hero, footer, source row) para que renderice igual que en el portfolio; no re-tipografiar el logo a mano.
- `assets/source-icon-v3.png` — icono del source (1024×1024): `logo.svg` exacto sobre tinta plana `#0a0a0a`, sin grilla ni glow. AltStore lo recorta en círculo.
- `assets/source-header-v2.png` — header 3:2 (1500×1000) para el About del source (`headerURL`), editorial y monocromo con los dos iconos de apps.
- `assets/og-v2.png` — preview social 1200×630; `assets/apple-touch-icon-v2.png` — touch icon 180×180.
- `assets/sonora-icon.png` y `assets/air-sound-icon.png` — iconos de apps (1024×1024).
- `assets/screenshots/` — capturas de presentación 1170×2535 (9:19.5 exacto) con datos reales, en el estilo editorial del portfolio:
  - Sonora: `sonora-01-reproductor.png` … `sonora-06-almacenamiento.png`.
  - Air Sound: `air-sound-01-discovery.png` … `air-sound-03-mac.png`.
- `assets/fonts/` — Instrument Serif, Inter y Space Grotesk (subset latin woff2, self-hosted).
- `assets/site.css` + `index.html` — landing con los mismos tokens/componentes que el portfolio (nav pill flotante, hero tipográfico, spreads numerados, noticias en filas hairline, pasos y footer). GitHub Pages sirve desde la raíz gracias a `.nojekyll`.

Caché: AltStore y GitHub Pages cachean imágenes por URL. Al cambiar un icono, header, OG o screenshot, **usar un nombre de archivo nuevo** (v2, v3, carpeta nueva) y actualizar `altstore.json`/`index.html`. Nunca pisar el mismo nombre.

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
gh release create v1.0.3 ../sonora/dist/Sonora-unsigned.ipa -R andyechc/apps \
  -t "Sonora 1.0.3" -n "Notas de la versión…"
```

3. Actualizar en `altstore.json`: `version` (igual a `CFBundleShortVersionString`), `buildVersion` (`CFBundleVersion`), `date`, `size` (bytes exactos de la IPA), `localizedDescription` y, si cambian, `screenshots`. Commit y push a `main`.
4. Verificar `https://andyechc.is-a.dev/apps/altstore.json` y que `https://github.com/andyechc/apps/releases/latest/download/Sonora-unsigned.ipa` devuelva el tamaño nuevo.

## Notas

- Mantener `identifier` (`com.andyechc.apps.source`), bundle IDs y nombres de assets (IPAs) para que las instalaciones existentes actualicen. Los assets visuales sí conviene versionarlos con nombre nuevo cuando cambian.
- **AltServer en macOS 27.2.1:** la versión 1.8.6 (105) tiene una regresión de Apple ID (`Apple.APIError -22410`) al iniciar sesión/instalar; usar **1.8.5 (103)** desde `https://cdn.altstore.io/file/altstore/altserver/1_8_5.zip` hasta que se publique un fix.
