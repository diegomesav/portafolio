# InfiniData · Portafolio

**En línea:** https://diegomesav.github.io/portafolio/ (se republica con cada `push` a `main`).

Sitio estático (HTML, CSS y JavaScript sin dependencias ni paso de compilación) que presenta las cuatro plataformas de InfiniData:

| Producto | Sector | Color en el sitio |
|---|---|---|
| **Trayecta** | Transporte de carga | verde-turquesa |
| **Predia** | Inmobiliarias | celeste |
| **Copropia** | Propiedad horizontal | azul profundo |
| **Pago por operaciones** | Talleres de confección | naranja (acento de la app) |

## Estructura

```
index.html                 Página única (español)
assets/css/styles.css      Tokens de color (tema claro/oscuro) y estilos
assets/fonts/              Plus Jakarta Sans (servida desde el sitio) y su licencia
assets/js/main.js          Tema, menú móvil, pestañas, visor de capturas, animaciones
assets/img/                Logos (claro/oscuro, horizontal), favicon, imagen social
assets/img/screens/        Capturas de las plataformas (WebP)
landing/                   Página propia de Pago por operaciones (enlazada desde su ficha)
404.html                   Página de error, con rutas absolutas a /portafolio/
sitemap.xml                Mapa del sitio para Google: agregar aquí cada página nueva
google*.html               Verificación de Search Console (no borrar)
Diego_Mesa.pdf             Hoja de vida (enlazada desde "Sobre mí")
.nojekyll                  Evita que GitHub Pages procese el sitio con Jekyll
```

## Ver en local

```bash
python -m http.server 8765
# abrir http://localhost:8765
```

## Publicar en GitHub Pages (recomendado)

1. Crear un repositorio, por ejemplo `diegomesav.github.io` (queda en la raíz del dominio) o `portafolio`.
2. Subir el contenido de esta carpeta a la rama `main`.
3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`.
4. En uno o dos minutos queda en `https://diegomesav.github.io/` (o `https://diegomesav.github.io/portafolio/`).

Para un dominio propio (por ejemplo `infinidata.co`), agregar un archivo `CNAME` con el dominio y configurar el DNS como indica GitHub.

## Alternativa: Azure Static Web Apps (plan gratuito)

Es mejor opción que un App Service F1 para un sitio estático: no se apaga por inactividad e incluye HTTPS y dominio propio.

1. Portal de Azure → **Static Web Apps → Crear** → plan **Free**.
2. Conectar el repositorio de GitHub; *App location* `/`, sin *API location* ni *Output location*.
3. Azure crea el flujo de GitHub Actions y publica en cada `push`.

## Personalizar

- **Contacto:** buscar `wa.me/573136118672` y `diegomesav0130@gmail.com` en `index.html` y `landing/index.html`.
- **Página nueva por producto:** crear su carpeta con `index.html` (título, descripción, `canonical`, Open Graph y JSON-LD propios, como en `landing/`), enlazarla desde su ficha y agregarla a `sitemap.xml`.
- **Colores:** las variables están al inicio de `assets/css/styles.css` (`:root` para claro, `[data-theme="dark"]` y `prefers-color-scheme` para oscuro).
- **Capturas:** reemplazar los archivos de `assets/img/screens/` conservando el nombre (1512×680 px). Revisar que no se vean correos, llaves Bre-B ni otros datos reales.
- **Dominio propio:** si se cambia la URL, actualizar `og:url`, `og:image`, `canonical` y JSON-LD en `index.html` y `landing/index.html`, además de `sitemap.xml`.
