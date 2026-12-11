# Mis ahorros — PWA sin conexión

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub.
2. Sube todos los archivos de esta carpeta a la raíz: `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png` e `icon-512.png`.
3. En GitHub abre **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/(root)`, y guarda.
6. Espera a que GitHub Pages publique el sitio y abre la URL HTTPS.

## Instalar en Android

1. Abre la página publicada en Chrome con Internet y espera a que cargue por completo.
2. Entra a **Ajustes** dentro de Mis ahorros. Si aparece **Instalar aplicación**, presiónalo.
3. Si no aparece, abre el menú de Chrome (⋮) y elige **Instalar aplicación** o **Añadir a pantalla de inicio**.

## Uso sin Internet y almacenamiento

Después de la primera visita con conexión, el navegador guarda los archivos necesarios. Luego podrás abrir la aplicación instalada sin Internet. Las metas y los movimientos se guardan localmente en ese dispositivo.

Los datos no se sincronizan entre dispositivos ni se respaldan en una cuenta. Si borras los datos del navegador o desinstalas la aplicación, podrías perderlos. No borres el almacenamiento del sitio si quieres conservarlos.

## Publicar actualizaciones

Al cambiar archivos, súbelos de nuevo a GitHub. Para forzar que los dispositivos detecten una nueva versión del caché, cambia `mis-ahorros-v1` en `sw.js` por `mis-ahorros-v2` y vuelve a publicar.
