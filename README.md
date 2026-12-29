# Mis gastos por voz

App web instalable para registrar gastos hablando: «Gasté 5 con 50 en almuerzo y 3 en taxi».
Guarda fecha, hora, valor, concepto y categoría, y arma un informe por mes.

## Publicarla con GitHub Pages

1. Sube estos archivos a la raíz del repositorio.
2. En el repositorio: **Settings → Pages → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`, **Save**.
3. En uno o dos minutos queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Instalarla en el celular

- **Android (Chrome):** abre el enlace → menú ⋮ → **Agregar a la pantalla principal** → **Instalar**.
- **iPhone (Safari):** abre el enlace → **Compartir** → **Agregar a inicio**.

## Datos

Los gastos se guardan solo en el navegador del teléfono (`localStorage`). No se suben a GitHub ni a ningún servidor de esta app.
Usa **Informe → Guardar copia** para tener un respaldo.
El reconocimiento de voz lo hace el navegador; Chrome puede enviar el audio a Google para transcribirlo.

## Archivos

| Archivo | Qué hace |
| --- | --- |
| `index.html` | Toda la app: pantalla, intérprete de frases, voz, informe |
| `sw.js` | Permite abrirla sin internet |
| `manifest.webmanifest`, `icon-*.png` | Nombre e ícono al instalarla |
