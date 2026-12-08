# Alquileres · Casa de la costa — PWA

App instalable (PWA) con actualización automática y datos guardados en el dispositivo.

## Archivos

```
index.html              App completa (v2.3.0)
manifest.webmanifest    Nombre, colores e íconos para instalar
sw.js                   Service worker: actualiza y permite uso offline
icons/                  Íconos 192, 512, maskable y apple-touch
```

## Publicar en GitHub Pages

1. Subí estos archivos a la **raíz** del repositorio (junto al `index.html` ya subido):
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - la carpeta `icons/` completa
2. En GitHub: **Settings → Pages**.
3. En *Build and deployment* elegí **Deploy from a branch**, branch `main` y carpeta `/ (root)`. Guardá.
4. Esperá 1–2 minutos y abrí la URL que muestra GitHub, con esta forma:
   `https://TU-USUARIO.github.io/TU-REPO/`

Tiene que abrirse por `https://` para que el navegador permita instalar la app.

## Instalar en el celular

- **Android (Chrome):** abrí la URL → menú `⋮` → **Instalar app** (o *Agregar a pantalla de inicio*).
- **iPhone (Safari):** abrí la URL → botón **Compartir** → **Agregar a pantalla de inicio**.

Queda con ícono propio y se abre a pantalla completa, como una app normal.

> **Si ya venías usando la app en el navegador y cargaste datos:** antes de instalar entrá a *Ajustes → Copia JSON*, y después de instalada usá *Restaurar* para pasar esos datos. En iPhone, el ícono agregado a la pantalla de inicio puede tener un almacenamiento separado del Safari normal.

## Cómo se actualiza sola

1. Editá `index.html`.
2. Cambiá la versión, por ejemplo:
   `const VERSION='2.3.0'` → `const VERSION='2.3.1'`
3. Subí el archivo a GitHub.
4. La próxima vez que abras la app **con internet**, baja la versión nueva y muestra el aviso *“¡App actualizada!”*.

No hace falta reinstalar nada y **los datos no se pierden**: reservas, gastos y ajustes se guardan en el `localStorage` del dispositivo y el código nuevo no los toca.

> GitHub Pages puede tardar unos minutos (hasta ~10) en publicar el cambio. Si no aparece enseguida, esperá y volvé a abrir.

## Cosas importantes

- **No cambies la URL de la app** (usuario, nombre del repo ni dominio) después de instalarla. Los datos están atados a esa dirección; si cambia, la app se ve vacía porque es otro origen.
- **Hacé copias de seguridad** desde *Ajustes → Copia JSON* de vez en cuando. Es el único seguro real: si se borran los datos del navegador (o se desinstala la app borrando datos), se recuperan con *Restaurar*.
- En iPhone, iOS puede liberar almacenamiento de sitios poco usados. La copia JSON evita cualquier susto.
- Si más adelante querés un **APK**, la forma correcta es un envoltorio (TWA) que abre la misma URL publicada. Las actualizaciones seguirían viniendo de la web, así que la PWA ya te da lo mismo sin generar APK en cada cambio.

## Probar en la computadora

Con Node instalado, desde esta carpeta:

```
npx serve .
```

Y abrí la dirección que muestra (por ejemplo `http://localhost:3000`). En `localhost` también se puede probar la instalación y el service worker.
