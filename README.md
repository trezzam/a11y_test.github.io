# a11y_test.github.io

La portada actual está en [index.html](./index.html). La versión anterior se conserva sin cambios en [index_viejo.html](./index_viejo.html).

El banner de la portada conserva la proporción de [la imagen original](./banner_rural.jpg) para que el texto incrustado se vea completo también en pantallas anchas. Tiene un borde inferior color arena de 4 px, sin bordes laterales.

La portada mantiene los fallos intencionados para las pruebas de accesibilidad: entre ellos, el bajo contraste del menú y del botón de reserva, el submenú que solo se despliega al pasar el ratón, las imágenes sin texto alternativo y el uso de tablas para maquetar.

## Publicación en GitHub Pages

El [workflow de Pages](./.github/workflows/pages.yml) publica el sitio estático sin Jekyll, usando acciones compatibles con Node.js 24.

1. Sube el workflow a la rama `main`.
2. En **Settings → Pages → Build and deployment → Source**, selecciona **GitHub Actions** para sustituir el flujo automático de publicación desde una rama.
3. En **Actions → Publicar en GitHub Pages**, ejecuta **Run workflow** en `main` para el primer despliegue. Los siguientes cambios en `main` se publican automáticamente.

Si el despliegue devuelve un HTTP 500, consulta [GitHub Status](https://www.githubstatus.com/) y vuelve a ejecutarlo cuando Pages se recupere.