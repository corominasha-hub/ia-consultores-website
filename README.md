# IA Consultores — sitio de presentación

Sitio bilingüe de presentación para la futura plataforma SaaS de gestión de seguros dirigida a corredores y corredurías pequeñas y medianas en República Dominicana.

## Estado

- IA Consultores es la empresa; el nombre del software está pendiente.
- El producto está en concepto, diseño y prototipo.
- Los módulos y flujos aparecen como capacidades previstas, no como funcionalidades ya lanzadas.
- La forma del modelo comercial está pendiente de validación.
- Las páginas legales son borradores de estructura y requieren aprobación jurídica antes de publicarse.
- El formulario es una vista previa que no envía ni almacena los datos.
- El teléfono y la dirección reflejan los datos proporcionados por el propietario.

## Pendientes de contenido

- Acordar el alcance real del acceso técnico a los datos y respaldar cualquier promesa con arquitectura y evidencia.
- Confirmar el número de WhatsApp que recibe el formulario (constante `WHATSAPP_NUMBER` en `index.html`).
- Definir precio, alcance del piloto, condiciones de suscripción y política de soporte.
- Validar los textos legales y las afirmaciones técnicas antes de publicación externa.

## Archivos del sitio

- index.html: página principal con selector español/inglés.
- legal.html: borradores bilingües de privacidad, confidencialidad y términos.
- assets/logo.svg, logo-claro.svg, icono.svg: logotipo (concepto Emblema Camino); logo.png es su versión raster.
- assets/hector-corominas.jpg: foto del fundador.
- assets/capturas/: capturas del panel de demostración.
- assets/favicon.png, assets/icon-180.png: íconos del sitio.
- assets/og-image.png: imagen de vista previa al compartir (1200×630).
- robots.txt, sitemap.xml: indexación.

## Despliegue

Es un sitio estático (HTML + una imagen), sin paso de compilación. La raíz del repositorio es la carpeta a publicar.

- **GitHub Pages:** el flujo `.github/workflows/pages.yml` publica el sitio en cada push a `main`. Activarlo en *Settings → Pages → Source: GitHub Actions*. En una cuenta gratuita, Pages exige que el repositorio sea público.
- **Netlify, Vercel o Cloudflare Pages:** importar el repositorio, sin comando de build y con directorio de publicación `/` (raíz).
