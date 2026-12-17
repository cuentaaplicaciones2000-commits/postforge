# Guía paso a paso: Publicar PostForge en GitHub Pages y habilitar Google Login para todos

Todo lo necesario ya está generado dentro de esta carpeta (`github-pages/`):
- **Web principal**: `index.html` + `styles.css` (características del programa, enlaces legales y botones de descarga directos para Windows y Linux)
- **Políticas y consentimiento**: `privacy.html` y `terms.html` (incluye la declaración obligatoria *Google API Services User Data Policy — Limited Use*)
- **Logotipo**: `assets/logo-512.png` (512×512 PNG listo para subir a Google), `assets/logo-256.png`, `assets/logo-128.png`, `assets/logo.svg` y `assets/favicon.ico`
- **Instaladores anclados en `downloads/`**:
  - `PostForge_1.0.0_x64-setup.exe` (Instalador Windows)
  - `PostForge_1.0.0_Windows_Portable.zip` (Portable Windows sin datos personales)
  - `PostForge_1.0.0_amd64.deb` (Linux Debian/Ubuntu)
  - `PostForge-1.0.0-1.x86_64.rpm` (Linux Fedora/RHEL)
  - `PostForge_1.0.0_amd64.AppImage` (Linux Universal AppImage — ~91 MB, debajo del límite de 100 MB por archivo de GitHub)

---

## Paso 1: Crear el repositorio público en GitHub

1. Entra a [https://github.com/new](https://github.com/new).
2. En **Repository name**, escribe por ejemplo: `postforge`
3. Selecciona **Public** (obligatorio para GitHub Pages gratuito).
4. **No** marques *"Add a README file"*, `.gitignore` ni licencia (déjalo vacío).
5. Haz clic en **Create repository**.
6. Copia la URL HTTPS que aparece (ejemplo: `https://github.com/TU_USUARIO/postforge.git`).

---

## Paso 2: Subir la carpeta `github-pages` a GitHub

Abre una terminal **PowerShell** en Windows y ejecuta exactamente estos comandos (reemplaza `TU_USUARIO` por tu usuario real de GitHub):

```powershell
cd C:\Users\Ivan\post\github-pages
git init -b main
git add .
git commit -m "Publicar sitio web, politicas e instaladores de PostForge v1.0.0"
git remote add origin https://github.com/TU_USUARIO/postforge.git
git push -u origin main
```

> **Nota sobre tamaños:** el archivo más grande en `downloads/` es `PostForge_1.0.0_amd64.AppImage` (~91 MB). Como es menor a 100 MB, `git push` lo sube directo a GitHub sin errores ni necesidad de Git LFS. Si en futuras versiones supera 100 MB, súbelo en **GitHub Releases** y cambia el enlace del `.AppImage` en `index.html`.

---

## Paso 3: Activar GitHub Pages

1. Entra a tu repositorio en GitHub → pestaña **Settings** (Configuración).
2. En el menú izquierdo haz clic en **Pages**.
3. En **Source**, deja **Deploy from a branch**.
4. En **Branch**, elige **`main`** y carpeta **`/ (root)`**, luego haz clic en **Save**.
5. Espera 1 a 2 minutos y recarga la página: arriba aparecerá tu URL activa:
   - Sitio principal: `https://TU_USUARIO.github.io/postforge/`
   - Política de privacidad: `https://TU_USUARIO.github.io/postforge/privacy.html`
   - Términos de uso: `https://TU_USUARIO.github.io/postforge/terms.html`

Ábrelas en Chrome para confirmar que cargan bien la web, el logo y los enlaces antes de pasar al Paso 4.

---

## Paso 4: Completar Marca (Branding) y Publicar en Google Cloud Console (`postforge-518017`)

1. Entra a [https://console.cloud.google.com/](https://console.cloud.google.com/) y selecciona arriba a la izquierda el proyecto **`postforge-518017`**.
2. En el menú izquierdo ve a **Google Auth Platform → Desarrollo de marca** (*Branding*).
3. Completa los campos exactamente así (reemplazando `TU_USUARIO`):
   - **Nombre de la aplicación:** `PostForge`
   - **Correo de asistencia al usuario:** tu correo Gmail
   - **Logotipo de la aplicación:** haz clic en subir y selecciona `C:\Users\Ivan\post\github-pages\assets\logo-512.png`
   - **Página principal de la aplicación:** `https://TU_USUARIO.github.io/postforge/`
   - **Vínculo a la política de privacidad de la aplicación:** `https://TU_USUARIO.github.io/postforge/privacy.html`
   - **Vínculo a las condiciones de servicio de la aplicación:** `https://TU_USUARIO.github.io/postforge/terms.html`
   - **Dominios autorizados** *(si te los pide)*: agrega `github.io`
   - **Información de contacto del desarrollador:** tu correo Gmail
4. Haz clic en **Guardar**.
5. Ahora entra en el menú izquierdo a **Google Auth Platform → Público** (*Audience*):
   - Verifica que el **Tipo de usuario** sea **Externo** (*External*).
   - Haz clic en **Publicar aplicación** (*Publish App*) → **Confirmar**.
6. *(Por si te pide enviar verificación de marca/scopes)*:
   - En **Acceso a datos** (*Data Access*), verifica que solo estén agregados:
     - `https://www.googleapis.com/auth/drive.file`
     - `openid`
     - `https://www.googleapis.com/auth/userinfo.email`
     - `https://www.googleapis.com/auth/userinfo.profile`
   - `drive.file` es un scope **no sensible** / restringido por archivo creado por la app; si Google te permite publicar directo sin revisión, funcionará al instante (el usuario nuevo solo verá la pantalla estándar *"Google no verificó esta app" → Configuración avanzada → Ir a PostForge*). Si además deseas eliminar esa pantalla de advertencia para el público general, haz clic en **Preparar para verificación** desde el mismo panel usando exactamente esas URLs de GitHub Pages ya publicadas.

---

## Nota sobre la interfaz limpia en PostForge

En PostForge, la pestaña **Google Drive Backup** ahora muestra únicamente **Conectar con Google** (sin los pasos ni campos avanzados de Client ID visibles).  
Si alguna vez necesitas abrir la configuración avanzada o cambiar el Client ID manualmente, pulsa **`Ctrl + Shift + Alt + O`** (o haz **triple clic** sobre el título *"Respaldo en Google Drive y Auto-Sincronización"*).
