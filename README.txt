
# Agenda PWA (offline + push opcional iOS)

## Archivos
- `index.html` — app
- `manifest.webmanifest` — PWA
- `sw.js` — service worker (offline + recepción de push)
- `icon-192.png`, `icon-512.png` — iconos
- `OneSignalSDKWorker.js`, `OneSignalSDKUpdaterWorker.js` — workers para OneSignal (opcional)

## Cómo publicarla (GitHub Pages)
1. Crea un repositorio nuevo en GitHub y sube **todos** estos archivos a la raíz.
2. En **Settings → Pages**: Source: *Deploy from a branch*, Branch: `main` (root). Guarda.
3. Abre la URL `https://tuusuario.github.io/tu-repo/` en **Safari** del iPhone.
4. Toca **Compartir → Añadir a pantalla de inicio**. Abre el icono para usarla **sin conexión**.

## Notificaciones en 2º plano (cerrada) en iPhone (iOS ≥ 16.4)
Necesitas Web Push. Opción simple con **OneSignal**:

1. Crea cuenta en OneSignal y una *Web App* con tu dominio de GitHub Pages.
2. Copia tu **App ID**.
3. En `index.html`, descomenta el bloque de OneSignal (al final) y pega `appId`.
4. Asegúrate de que los archivos `OneSignalSDKWorker.js` y `OneSignalSDKUpdaterWorker.js` estén en la raíz.
5. Vuelve a desplegar. En el iPhone: abre la app instalada → te pedirá **Permitir notificaciones**.
6. Ya puedes enviar notificaciones desde el panel de OneSignal (o vía API).

> Alternativa sin servicios de terceros: un servidor propio con la API Web Push (VAPID). Puedo darte un ejemplo con Netlify Functions si lo prefieres.

## Recordatorios puntuales (fiables) sin servidor
Desde la app, usa **“Añadir a Calendario (.ics)”** para cada tarea con hora. El Calendario de iOS te avisará aunque la PWA esté cerrada.

