# Publicar brillaapp.com (landing de Noronix OS, antes Brilla App) en GitHub Pages

El sitio es estático y autocontenido: `index.html` + `assets/` + `CNAME`.
La app vive aparte, en **app.brillaapp.com** (Railway) — no tocar ese subdominio.

## 0. Antes de publicar: el video demo

La sección de video de la landing busca el archivo **`assets/demo-explicacion.mp4`**.

- Si el video demo ya está producido, cópialo desde `~/workspace/brilla/contenido/`
  a `~/workspace/brilla/site/assets/demo-explicacion.mp4` antes de subir el sitio.
- Si aún no existe, publica igual: la página detecta el archivo faltante y muestra
  en su lugar un panel «Ver la demo en vivo» que enlaza a https://app.brillaapp.com.
  Cuando el video exista, súbelo con ese nombre y la página lo reproduce solo.
- El póster del reproductor es `assets/demo-poster.png` (captura real del panel).

## 1. Subir el sitio a GitHub (cuenta de Brilla: `brillaapp`)

1. Crear el repositorio público **`brillaapp.github.io`** en https://github.com/brillaapp
   (debe ser público para GitHub Pages con cuenta gratuita, y el nombre exacto
   `brillaapp.github.io` hace que sea el sitio raíz de la cuenta).
2. Subir TODO el contenido de `~/workspace/brilla/site/` a la raíz del repo, rama `main`:
   `index.html`, `CNAME`, `assets/` (y este `PUBLISH.md`, inofensivo).
3. En el repo: **Settings → Pages** → Build and deployment → Source:
   **Deploy from a branch** → Branch: `main` / `(root)` → Save.
4. En la misma pantalla, **Custom domain**: escribir `brillaapp.com` y Save
   (esto confirma el archivo `CNAME` del repo).

## 2. DNS en Squarespace (cuenta de Brilla — Jean Florenzan / jcflorenzan@gmail.com)

Dominio `brillaapp.com` → **DNS Settings**. Agregar/editar SOLO estos registros:

| Tipo  | Host (Name) | Valor (Data)        | Notas |
|-------|-------------|---------------------|-------|
| A     | @           | 185.199.108.153     | GitHub Pages |
| A     | @           | 185.199.109.153     | GitHub Pages |
| A     | @           | 185.199.110.153     | GitHub Pages |
| A     | @           | 185.199.111.153     | GitHub Pages |
| CNAME | www         | brillaapp.github.io | GitHub Pages |

Precauciones:

- Si Squarespace muestra registros **A por defecto del dominio raíz (@)** que apuntan
  a Squarespace, hay que eliminarlos: el raíz solo debe tener los 4 A de GitHub Pages.
- **No tocar** los registros **MX** (reenvío de correo hello@brillaapp.com) ni los
  TXT/SPF/DKIM/DMARC existentes.
- **No tocar** los registros del subdominio **`app`** (CNAME `app` y TXT
  `_railway-verify.app`): son de la app en Railway.
- GitHub Pages **no** necesita registro TXT de verificación en este flujo.

## 3. Activar HTTPS

1. Esperar la propagación DNS (de minutos a unas horas; TTL de Squarespace: 4 h).
2. Verificar que `http://brillaapp.com` ya sirve la landing.
3. En GitHub: repo → **Settings → Pages** → marcar **Enforce HTTPS**
   (GitHub emite el certificado Let's Encrypt automáticamente cuando el DNS
   ya apunta a Pages; si la casilla no se activa, esperar y reintentar).
4. Verificación final:
   - `https://brillaapp.com` carga la landing en inglés (toggle ES/EN funcional).
   - `https://www.brillaapp.com` redirige al dominio raíz.
   - Los botones de demo llevan a `https://app.brillaapp.com`.
   - El pie enlaza a Instagram `@getbrillaapp` y a `hello@brillaapp.com`.
   - La sección de video reproduce `assets/demo-explicacion.mp4` o muestra
     el panel «Watch the live demo» si el archivo aún no está.

## 4. Actualizaciones futuras

Editar los archivos en `~/workspace/brilla/site/`, subir los cambios al repo
`brillaapp.github.io` (rama `main`) y GitHub Pages republica solo en ~1 minuto.
