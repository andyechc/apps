# Andyechc Apps — Source unificado de AltStore

Source de AltStore con todas las apps de andyechc.

## URL del source

```
https://andyechc.is-a.dev/apps/altstore.json
```

Deep link: `altstore://source?url=https://andyechc.is-a.dev/apps/altstore.json`

En AltStore/SideStore: Sources (+) → pegá la URL → Add.

## Apps

| App | Bundle ID | IPA |
|---|---|---|
| Air Sound | `com.andyechc.airsound.ios` | [AirSound-unsigned.ipa](https://github.com/andyechc/air-sound/releases/latest/download/AirSound-unsigned.ipa) |
| Sonora | `com.andyechc.sonora` | [Sonora-unsigned.ipa](https://github.com/andyechc/apps/releases/latest/download/Sonora-unsigned.ipa) |

Las IPAs van **sin firmar**: AltStore las firma con tu Apple ID al instalar.
El nombre del asset del release es fijo; al publicar un release nuevo con el
mismo nombre, las instalaciones existentes se actualizan.

## Cómo publicar una actualización

1. Generar la IPA (app Sonora, ejemplo):

```bash
xcodebuild -project Sonora.xcodeproj -scheme Sonora \
  -destination 'generic/platform=iOS' -archivePath build/Sonora.xcarchive \
  archive CODE_SIGNING_ALLOWED=NO
mkdir -p build/Payload && cp -R build/Sonora.xcarchive/Products/Applications/Sonora.app build/Payload/
cd build && zip -qry Sonora-unsigned.ipa Payload
```

2. Subir al release (`gh release create vX.Y.Z build/Sonora-unsigned.ipa` o
   reemplazar el asset de `latest`).
3. Actualizar `version`, `date` y `size` en `altstore.json` y push a `main`.
