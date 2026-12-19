# Control de alquileres: cómo publicarla gratis

Es la misma forma en que publicaste Mis Gastos: GitHub Pages, sin cuentas para quien la usa.

## Archivos (súbelos todos, sin carpetas)
- `index.html`: la app
- `manifest.webmanifest`, `sw.js`: para instalarla en el teléfono y que abra sin internet
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`: el ícono

## Pasos
1. En GitHub, entra a la organización **misgastos-app** y crea un repositorio público llamado **Alquileres**.
2. Pulsa **Add file → Upload files**, arrastra los 6 archivos de la app (este LEEME es opcional) y pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En *Branch* elige **main** y la carpeta **/ (root)**, y pulsa **Save**.
4. En uno o dos minutos la app estará en: **https://misgastos-app.github.io/Alquileres/**

## Instalarla en el iPhone
Abre el enlace en **Safari**, toca **Compartir → Agregar a pantalla de inicio**.

## Importante sobre los datos
- Se guardan **solo en el teléfono o navegador** donde la usas. Nadie más los ve, tampoco GitHub.
- Al cerrar cada mes, toca **Descargar respaldo** (sección Respaldo). Con **Restaurar respaldo** recuperas todo en otro dispositivo o si borras el navegador.

## Si después cambias la app
Sube los archivos nuevos reemplazando los anteriores. En `sw.js` sube el número de versión (`alquileres-v2` → `alquileres-v3`, y así sucesivamente) para que los teléfonos reciban la actualización.
