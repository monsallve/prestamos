# Sistema de Préstamos

App web estática para control de préstamos, rentas, mora e interés efectivo anual (EA).  
Los datos se guardan en el **localStorage del navegador** (no hay servidor ni base de datos).

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub (público o privado).
2. Sube **todo el contenido de esta carpeta** a la raíz del repo (o a la rama `gh-pages`).
3. En el repo: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: `main` (o `gh-pages`) / carpeta **/ (root)**
4. Espera 1–2 minutos y abre:
   - `https://TU_USUARIO.github.io/NOMBRE_DEL_REPO/`

### Notas importantes

- Incluye el archivo **`.nojekyll`** (ya viene en el zip) para que GitHub Pages no procese el sitio con Jekyll.
- Funciona en **project site** (`/repo/`) y en **user site** (`usuario.github.io`).
- El CDN de jsPDF requiere internet la primera vez; después el service worker puede cachear la app.
- **Exporta tus datos** (botón Exportar) antes de cambiar de navegador o de borrar el historial del sitio.

## Archivos

| Archivo | Uso |
|---------|-----|
| `index.html` | Aplicación completa |
| `manifest.webmanifest` | PWA (instalar en móvil) |
| `sw.js` | Service Worker (modo offline básico) |
| `icon.svg` | Icono de la app |
| `.nojekyll` | Compatible con GitHub Pages |

## Uso local

Abre `index.html` en el navegador, o sirve la carpeta:

```bash
npx serve .
```
