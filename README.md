# Mi Página Web — Plantilla para GitHub y Vercel

Sitio web estático de una sola página (`index.html`), 100% en español, inspirado en la estructura y estilo visual de `leofame.com/es`.

## Personalización rápida
Abre `index.html` y edita el bloque `SITE_CONFIG` y `SERVICES` al inicio de la etiqueta `<script>` para cambiar:
- Nombre de marca (`brandName`)
- Año (`year`)
- Correo de soporte (`supportEmail`)
- Precios base y paquetes

## Cómo subir a GitHub y desplegar en Vercel
1. Crea un repositorio nuevo en [github.com/new](https://github.com/new).
2. Sube los archivos de esta carpeta (`index.html`, `vercel.json`, `.gitignore`, `README.md`):
   ```bash
   git init
   git add .
   git commit -m "Sitio inicial"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
   git push -u origin main
   ```
3. Entra a [vercel.com/new](https://vercel.com/new), importa tu repositorio de GitHub y haz clic en **Deploy** (no requiere configuración de build ni framework).
