# Vacaciones Pigus 🏖️

App web (PWA) con paseos a pie por **Ostende, Valeria del Mar, Pinamar, Cariló y Mar de las Pampas** (partido de Pinamar, costa atlántica argentina).

- Una pestaña por localidad, con mapa esquemático interactivo, paradas numeradas, historia y consejos.
- Lugares **pet friendly** marcados con una huellita, y un interruptor para destacarlos.
- Botón **Google Maps** en cada parada para que te guíe hasta ahí.
- Botón **Descargar app**: se instala en el celular y funciona sin conexión (salvo Google Maps y las tipografías).

## Archivos

Todos van sueltos en la raíz del repositorio, sin carpetas:

```
index.html             La app completa (estilos y código incluidos)
manifest.webmanifest   Datos para instalar la app
sw.js                  Service worker (modo sin conexión)
icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png, favicon.png
.nojekyll
```

## Publicar en GitHub Pages

1. Creá un repositorio nuevo, por ejemplo `vacacionespigus`.
2. Subí **todo el contenido** de esta carpeta a la raíz del repositorio (no la carpeta en sí).
3. En el repositorio: **Settings → Pages → Build and deployment**, elegí **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guardá.
4. En uno o dos minutos la app queda en `https://opesoc2013-art.github.io/vacacionespigus/` (si usás tu cuenta opesoc2013-art y ese nombre de repositorio).

## Actualizar

Si cambiás algún archivo, subí también `sw.js` con el número de versión aumentado (`vacaciones-pigus-v7`, etc.) para que los celulares que ya la instalaron tomen los cambios.

---
Hecho por DFF
