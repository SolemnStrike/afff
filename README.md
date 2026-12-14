# Portal de Recursos TI

Página web de recursos para soporte técnico, redes y sistemas. Un solo archivo
(`index.html`), sin dependencias ni servidor: funciona en GitHub Pages o abriendo
el archivo directamente.

## Qué contiene

- **Pantalla de inicio de sesión** que protege todo el contenido.
- **Accesos**: credenciales de las plataformas de trabajo (buscador, copiar, mostrar/ocultar).
- **Guía**: procedimientos paso a paso para soporte.
- **Descargas**: archivos alojados en Google Drive.

## Seguridad

El contenido sensible (accesos, guías y enlaces) va **cifrado** dentro de
`index.html` con **AES-256-CBC + HMAC-SHA256**, y la clave se deriva de la
contraseña con **PBKDF2 (SHA-256, 200 000 iteraciones)**. En el archivo que se
sube a GitHub **no hay contraseñas en texto plano**: solo quien inicia sesión con
un usuario válido puede descifrar y ver el contenido.

> El descifrado usa Web Crypto, que requiere un contexto seguro. Funciona en
> **GitHub Pages (https)**, en **localhost** y **abriendo el `index.html`
> localmente** (file://). No funciona si se sirve por `http://` en un dominio.

Importante: la fortaleza real depende de las contraseñas. Son cortas, así que un
atacante con el archivo podría intentar adivinarlas por fuerza bruta. Para datos
muy críticos, usa contraseñas largas y, si el repositorio puede ser público,
considera mantenerlo **privado**.

## Usuarios actuales

- Alan
- Daniel

## Cómo editar el contenido o los usuarios

El contenido va cifrado, por lo que **no se edita a mano** en `index.html`. Para
cambiarlo se usa la carpeta `generador-privado/` (que **NO se sube a GitHub**;
ya está excluida en `.gitignore` porque contiene las contraseñas en texto plano):

1. Edita `generador-privado/payload.json` (accesos, guías, descargas) y/o
   `generador-privado/users.json` (usuarios y contraseñas).
2. Ejecuta en PowerShell, dentro de esa carpeta:

   ```powershell
   powershell -ExecutionPolicy Bypass -File generar.ps1
   ```

3. Esto vuelve a cifrar y actualiza `index.html`. Sube solo `index.html`.

## Publicar en GitHub (repositorio `afff`)

1. Sube **`index.html`**, `README.md` y `.gitignore` al repositorio.
2. (Opcional) Activa **GitHub Pages**: Settings → Pages → rama `main` / carpeta
   raíz. La página quedará en `https://<usuario>.github.io/afff/`.
3. **No subas** la carpeta `generador-privado/` (guárdala en un lugar seguro).
