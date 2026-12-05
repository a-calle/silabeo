# Silabeo (Android)

Envoltorio Capacitor del juego web `www/index.html`. Paquete: `com.educacc.silabeo` (no se puede cambiar tras publicar).

## Cómo se compila
1. En el repo, Settings → Secrets and variables → Actions, crear:
   - `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` (valores en el fichero `secrets.txt` que se entrega aparte; **no se sube al repo**).
2. Actions → «Build Android AAB» → Run workflow (también se lanza solo con cada push a `main`).
3. Al terminar, el AAB firmado está en el artefacto `silabeo-aab` y en la rama `release-aab` (`silabeo.aab`).
4. Subir ese `.aab` a Play Console (prueba cerrada → producción).

## Antes de producción
- Crear la app en AdMob y poner el **ID de la app** en `.github/workflows/build.yml` (`ADMOB_APP_ID`) y el **ID del bloque recompensado** en `www/index.html` (`AD_REWARDED`), y poner `ADS_TEST=false`. Mientras tanto la app usa los IDs de prueba de Google (nunca pulsar anuncios reales propios).
- Activar GitHub Pages (rama `main`, carpeta `/docs`) para la política de privacidad.
- Ficha de Play Store, capturas y declaraciones: ver `store/listing.md`.

## Regenerar el juego
El HTML se genera desde el proyecto de diseño (plantilla + 30 tableros); aquí solo viaja el resultado.
