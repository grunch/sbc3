# SBC Consultores — Sitio Web

Sitio corporativo de **SB Consultores Integrales** (Valencia, Carabobo · Venezuela). Firma de consultoría en gestión humana y desarrollo organizacional con más de 25 años de trayectoria.

🌐 **Producción (preview):** https://grunch.github.io/sbc3/

---

## Stack técnico

- **HTML5 + CSS3 + Vanilla JavaScript** — sin frameworks JS
- **Tailwind CSS** vía CDN (ver [Optimización para producción](#5-tailwind-por-cdn))
- **Inter** + **Inter Tight** (Google Fonts) — display swap
- 100% estático — sin backend, sin build step

## Estructura del proyecto

```
sbc3/
├── index.html              Landing principal (long-scroll con todas las secciones)
├── registro.html           Formulario de registro de candidatos
├── vacantes.html           Consulta de postulación por número de documento
├── sbc1.jpeg               Lámina original del brand identity (referencia)
├── README.md
├── .gitignore
└── assets/
    ├── css/
    │   └── site.css        Sistema de diseño: variables de marca, animaciones, componentes
    ├── js/
    │   └── site.js         Header sticky, menú móvil, reveal-on-scroll
    └── img/
        ├── logo-lockup.png Logo horizontal recortado del brand sheet (uso principal)
        ├── logo-symbol.png Sólo el símbolo hex (para usos compactos)
        └── favicon.svg     Favicon en colores de marca
```

### Secciones de `index.html`

1. **Header sticky** con navegación + CTAs (Postularme / Solicitar consultoría)
2. **Hero** — propuesta de valor + composición geométrica del símbolo
3. **Trust strip** — 4 marcadores de credibilidad
4. **Servicios** — 6 áreas de práctica (Reclutamiento, Formación, Evaluación, Diseño Organizacional, Seguridad Laboral, Coaching)
5. **Proceso** — 4 pasos metodológicos (Diagnóstico → Diseño → Implementación → Acompañamiento)
6. **Nosotros** — misión, visión, valores + dato de 25 años
7. **Casos de éxito** — 2 casos reales + CTA invitación
8. **Recursos** — 4 artículos descargables en PDF
9. **Contacto** — formulario + datos de contacto
10. **Footer** — logo, enlaces, contacto

---

## Cómo correr el sitio localmente

Es un sitio 100% estático, pero **no lo abras con doble-click en el `.html`** — algunos navegadores bloquean assets desde `file://`. Sírvelo desde un HTTP server local:

### Opción 1 — Python (ya viene con Linux/macOS)

```bash
cd /ruta/al/proyecto
python3 -m http.server 8000
```

Abre [http://localhost:8000](http://localhost:8000)

### Opción 2 — Node.js (con `npx`)

```bash
npx serve .
```

### Opción 3 — VS Code

Instala la extensión **Live Server** → clic derecho en `index.html` → *Open with Live Server*.

---

## Cómo desplegar a GitHub Pages (paso a paso detallado)

> **Resultado:** el sitio queda público en `https://grunch.github.io/sbc3/` sin costo.
> **Requisitos:** una cuenta de GitHub y `git` instalado. Opcionalmente `gh` (GitHub CLI) para ir más rápido.

### Paso 1 — Inicializar git en el proyecto

Desde la carpeta del proyecto:

```bash
git init -b main
git add .
git commit -m "Initial commit"
```

### Paso 2 — Crear el repositorio en GitHub

#### Opción A — Con `gh` CLI (recomendado)

```bash
# Autenticarse una sola vez si aún no lo has hecho
gh auth login

# Crear el repo y conectar el remoto
gh repo create sbc3 --public --source=. --remote=origin --description="Sitio web de SBC Consultores Integrales"
```

#### Opción B — Por interfaz web

1. Ve a [https://github.com/new](https://github.com/new)
2. **Repository name:** `sbc3`
3. **Visibility:** Public *(requerido para GitHub Pages gratis)*
4. **NO** marques "Add a README" ni `.gitignore` (ya los tienes localmente)
5. Click *Create repository*
6. En tu terminal:
   ```bash
   git remote add origin git@github.com:grunch/sbc3.git
   # o por HTTPS: git remote add origin https://github.com/grunch/sbc3.git
   ```

### Paso 3 — Subir el código

```bash
git push -u origin main
```

### Paso 4 — Activar GitHub Pages

#### Opción A — Con `gh` CLI

```bash
gh api -X POST repos/grunch/sbc3/pages \
  -f "source[branch]=main" \
  -f "source[path]=/"
```

#### Opción B — Por interfaz web

1. Ve a `https://github.com/grunch/sbc3/settings/pages`
2. **Source:** *Deploy from a branch*
3. **Branch:** `main` · folder `/ (root)`
4. Click **Save**

### Paso 5 — Esperar el deploy

GitHub tarda 30-90 segundos. Tu sitio queda público en:

```
https://grunch.github.io/sbc3/
```

Puedes ver el estado del deploy en la pestaña **Actions** del repo.

---

## Actualizar el contenido

Edita los `.html`, CSS o assets, luego:

```bash
git add .
git commit -m "Update: descripción de los cambios"
git push
```

GitHub Pages republica automáticamente en 1-2 minutos.

---

## Limitaciones conocidas y próximos pasos

### 1. Los formularios apuntan a un backend PHP

Tres formularios (`contacto`, `registro`, `vacantes`) tienen `action` apuntando a endpoints PHP (`/procesar_contacto.php`, etc.). **GitHub Pages no ejecuta PHP** — esos endpoints retornan 404 cuando el sitio está en `grunch.github.io`.

**Opciones para producción:**
- **Servicio externo** (10 min): [Formspree](https://formspree.io), [Web3Forms](https://web3forms.com) o [Netlify Forms](https://www.netlify.com/products/forms/).
- **Backend propio**: alojar el sitio en un servidor con PHP (Hostinger, DigitalOcean, AWS) y mantener GitHub Pages solo como preview.

### 2. Tailwind cargado por CDN

`index.html` (y similares) usan `<script src="https://cdn.tailwindcss.com">`. Es ideal para prototipos pero **no recomendado para producción**: añade ~3 MB de JS y causa flash de contenido sin estilos.

**Compilación a producción:**

```bash
npm init -y
npm install -D tailwindcss
npx tailwindcss init
# Configurar tailwind.config.js con los contenidos (./*.html)
npx tailwindcss -i ./input.css -o ./assets/css/tailwind.css --minify
```

Luego reemplazar el `<script>` del CDN por:

```html
<link rel="stylesheet" href="assets/css/tailwind.css" />
```

### 3. PDFs del blog faltan

Los botones "Descargar PDF" en la sección **Recursos** apuntan a `assets/pdf/*.pdf` — esa carpeta aún no existe. Sube los PDFs reales ahí cuando los tengas:

```
assets/pdf/
├── de-las-relaciones-industriales-al-talento-humano.pdf
├── atraer-y-retener-talento-en-alta-rotacion.pdf
├── gestion-del-talento-exito-organizacional.pdf
└── tendencias-recursos-humanos-2025.pdf
```

### 4. Logo

`assets/img/logo-lockup.png` fue recortado del brand sheet original (`sbc1.jpeg`) y por eso conserva el fondo navy. Idealmente, pedir al diseñador una versión **SVG con fondo transparente** del logo horizontal.

### 5. Conectar el dominio `sbc.com.ve`

Cuando estés listo para que `sbc.com.ve` apunte a este sitio:

1. Crea un archivo `CNAME` en la raíz del repo:
   ```bash
   echo "sbc.com.ve" > CNAME
   git add CNAME && git commit -m "Add custom domain" && git push
   ```
2. En tu proveedor de DNS, agrega registros A apuntando a GitHub Pages:
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```
   Y un CNAME para `www` → `grunch.github.io`
3. En `Settings → Pages` del repo → *Custom domain* → escribe `sbc.com.ve` → marca **Enforce HTTPS**.

---

## Créditos

- **Marca y contenido:** SB Consultores Integrales
- **Diseño y desarrollo:** rebuild moderno desde cero, con sistema de diseño propio basado en la identidad gráfica oficial de SBC
