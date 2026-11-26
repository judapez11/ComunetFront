# ComunetFront

ComunetFront es la aplicación web cliente y panel administrativo para **ComunetMax (ISP)**. Desarrollada como una Single Page Application (SPA) con **React 18**, **Vite** y **React Router v6**, consume los servicios del backend a través del **API Gateway** centralizado.

---

## Tecnologías Principales

* **React 18** (Hooks, Componentes funcionales)
* **Vite** (Build tool y servidor de desarrollo ultrarrápido)
* **React Router v6** (Enrutamiento cliente y rutas protegidas)
* **Axios** (Cliente HTTP con interceptores para JWT)
* **CSS modular / Vanilla** (Diseño adaptable Google Stitch - Tema Claro Vibrante)

---

## Requisitos Previos

* **Node.js** (versión 18.x o superior recomendada)
* **npm** (incluido con Node.js)
* Backend de microservicios en ejecución (localmente o en servidor remoto)

---

## Configuración y Variables de Entorno

La conexión con el backend se parametriza mediante variables de entorno de Vite. Puedes crear un archivo `.env` en la raíz del proyecto tomando como referencia `.env.example`:

> ```bash
> cp .env.example .env
> ```

Variable disponible:

* `VITE_API_URL`: URL base del API Gateway (por defecto en local: `http://localhost:8080`).

---

## Instalación y Ejecución Local

1. Instalar las dependencias del proyecto:
> ```bash
> npm install
> ```

2. Iniciar el servidor de desarrollo:
> ```bash
> npm run dev
> ```
La aplicación estará disponible localmente en:
> ```bash
> http://localhost:5173
> ```

3. Previsualizar la compilación de producción:
> ```bash
> npm run preview
> ```

---

## Compilación para Producción

Para compilar y empaquetar los archivos estáticos optimizados (HTML, CSS minificado, JavaScript y assets):

> ```bash
> npm run build
> ```

Los archivos resultantes se generarán en la carpeta `dist/`.

---

## Rutas de la Aplicación

| Ruta | Componente | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `/` | `Home` | Público | Página de inicio con hero banner, beneficios y carrusel |
| `/planes` | `Planes` | Público | Catálogo interactivo de municipios con cobertura |
| `/planes/:municipioId` | `PlanesMunicipio` | Público | Lista de planes disponibles según el municipio seleccionado |
| `/cobertura` | `Cobertura` | Público | Información de cobertura de red y fibra óptica |
| `/contacto` | `Contacto` | Público | Formulario de contacto general, mapa y canales de atención |
| `/pqr` | `Pqr` | Público | Formulario para radicar peticiones, quejas y reclamos |
| `/nosotros` | `Nosotros` | Público | Misión, visión y principios corporativos |
| `/politicas` | `Politicas` | Público | Términos y condiciones del servicio |
| `/login` | `Login` | Oculto | Formulario de autenticación para administradores |
| `/admin` | `Dashboard` | Protegido | Panel administrativo para gestión de cobertura y planes |

---

## Despliegue en Servidores Web (Apache / SiteGround / Nginx)

Al ser una aplicación SPA (Single Page Application), todas las rutas virtuales (`/planes`, `/admin`, etc.) deben redirigir a `index.html` para que el enrutador de React pueda gestionarlas sin generar errores `404 Not Found` al recargar.

### Apache (.htaccess)
El proyecto incluye automáticamente el archivo `.htaccess` en `public/.htaccess`, el cual se copia a `dist/` durante el build:

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```

Para desplegar en hosting como SiteGround o servidores Apache, sube el contenido de la carpeta `dist/` directamente dentro de la carpeta raíz web (`public_html`).
