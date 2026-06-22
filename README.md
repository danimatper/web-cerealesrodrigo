# Web corporativa Cereales Rodrigo (caso de estudio)

Diseño y desarrollo de la web corporativa de Rodrigo Sánchez Blázquez S.L. (Cereales Rodrigo), una empresa de Salamanca dedicada a la comercialización al por mayor y transporte de cereales, harinas, fertilizantes, abonos y semillas.

Web en vivo: https://cerealesrodrigo.com

> Caso de estudio. La web es pública, pero el código fuente es privado por tratarse de un proyecto de cliente. Aquí documento qué hace y cómo está construida.

## Capturas

Página principal:

![Página principal](docs/Hero.png)

Catálogo de productos:

![Catálogo de productos](docs/productos.png)

Formulario de contacto:

![Formulario de contacto](docs/Formulario.png)

## El encargo

La empresa no tenía presencia web. El objetivo fue crear un sitio corporativo rápido, bien posicionado en buscadores y fácil de mantener, que presentara la empresa y su catálogo de productos (cereales, harinas, fertilizantes, abonos y semillas) y facilitara el contacto.

## Lo que construí

- Sitio corporativo con página principal, catálogo de productos y fichas de detalle por producto.
- Páginas legales (privacidad y cookies) y banner de consentimiento de cookies conforme al RGPD.
- Formulario de contacto y email ofuscado para evitar spam de bots.
- Mapa de ubicación que solo carga tras aceptar las cookies correspondientes.

## Enfoque técnico

- SEO completo: metadatos Open Graph y Twitter Card en cada página, datos estructurados JSON-LD (Organization, LocalBusiness, Product, BreadcrumbList), sitemap y robots.txt.
- Pre-renderizado: las rutas se generan como HTML estático en el build, de modo que los buscadores indexan el contenido directamente y la carga inicial es muy rápida.
- Rendimiento: vídeo e imágenes con carga diferida, animaciones de entrada ligeras.
- Despliegue continuo: cada cambio en el repositorio lanza el build y actualiza la web en producción.

## Stack

- React + TypeScript
- Vite (con pre-renderizado en el build)
- Tailwind CSS + shadcn/ui
- React Router
- Despliegue en Vercel
