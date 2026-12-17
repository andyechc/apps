# andyechc apps — Source de AltStore

Source personal de AltStore con las apps de andyechc, con la identidad de marca del portfolio (tinta `#0a0a0a`, papel `#f2f0ea`, punto teal `#2dd4bf`, æ en Instrument Serif).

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

## Marca y assets

- `assets/source-icon-v2.png` — icono del source (1024×1024): marca æ + punto teal sobre tinta, con grilla y glow. AltStore lo recorta en círculo. Usar siempre un nombre de archivo nuevo al cambiarlo: AltStore cachea imágenes por URL (la v1 blanca quedó pegada en dispositivos con el source ya agregado).
- `assets/source-header.png` — header 3:2 (1500×1000) para el About del source (`headerURL` en `altstore.json`).
- `assets/sonora-icon.png` y `assets/air-sound-icon.png` — iconos de apps (1024×1024).
- `assets/mockups/` — capturas de presentación 1170×2535 (9:19.5 exacto) con datos reales de la app:
  - Sonora: `sonora-01-reproductor.png` … `sonora-06-almacenamiento.png` (Banditos / GRIZZLY / Slaughter to Prevail / My Only Vice, biblioteca y almacenamiento reales).
  - Air Sound: `air-sound-01-discovery.png` … `air-sound-03-mac.png`.
- `assets/og.png` — preview social 1200×630.
- `assets/fonts/` — Instrument Serif, Inter y Space Grotesk (subset latin woff2, self-hosted).
- `assets/site.css` + `index.html` — landing con la marca; GitHub Pages sirve desde la raíz gracias a `.nojekyll`.

Los mockups usan `screenshots` (array de URLs) en `altstore.json`: AltStore los muestra a 9:19.5 con esquinas redondeadas. No volver a `screenshotURLs`: AltStore lo trata como legacy y asume 9:16.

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

- Mantener `identifier` (`com.andyechc.apps.source`), bundle IDs y nombres de assets para que las instalaciones existentes actualicen.
- **AltServer en macOS 27.2.1:** la versión 1.8.6 (105) tiene una regresión de Apple ID (`Apple.APIError -22410`) al iniciar sesión/instalar; usar **1.8.5 (103)** desde `https://cdn.altstore.io/file/altstore/altserver/1_8_5.zip` hasta que se publique un fix.
