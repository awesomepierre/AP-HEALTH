# Rutina — Cómo instalarla en el celular

Esto es una PWA: una web que se instala como app. No necesita tienda ni compilar nada.

## Paso 1 — Subir los archivos (GitHub Pages, gratis)
1. Creá una cuenta en github.com si no tenés.
2. Creá un repositorio nuevo (botón "New"), ponele por ejemplo `rutina`, marcá "Public".
3. Subí TODOS estos archivos y carpetas (arrastralos en "uploading an existing file"):
   - index.html
   - manifest.json
   - sw.js
   - la carpeta icons/ (con los 3 PNG adentro)
4. Andá a Settings → Pages → en "Branch" elegí `main` y carpeta `/root` → Save.
5. Esperá 1 minuto. Te va a dar una URL tipo:
   `https://TU-USUARIO.github.io/rutina/`

## Paso 2 — Instalarla en el celular
Abrí esa URL en el navegador del celular:

**Android (Chrome):** menú (⋮) → "Instalar app" / "Agregar a pantalla de inicio".

**iPhone (Safari):** botón Compartir → "Agregar a inicio".

Listo: queda con ícono propio, pantalla completa y funciona sin internet.

## Recordatorio diario
Tocá el botón "Recordatorio" dentro de la app y aceptá los permisos.
Te avisa a las 21:00 con tu progreso y tu racha.

Nota: en iPhone las notificaciones de PWA solo funcionan si la instalaste a la
pantalla de inicio (no desde el navegador). En Android funcionan directo.

## Datos
Todo se guarda en tu celular (no se sube a ningún lado). Si borrás los datos
del navegador o desinstalás, se pierde el historial.
