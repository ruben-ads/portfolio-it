# Portfolio — Rubén Giménez Andía

Portfolio profesional estático desarrollado con HTML, CSS y JavaScript, preparado para GitHub Pages.

## Estructura

- `index.html`: contenido y secciones del portfolio.
- `assets/styles.css`: diseño responsive.
- `assets/app.js`: navegación móvil y pequeños comportamientos.
- `assets/favicon.svg`: icono.
- `.github/workflows/pages.yml`: despliegue automático al publicar cambios en `main`.

## Publicación

El workflow utiliza GitHub Actions y despliega el contenido de la raíz del repositorio.

En GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**. Después, cada push a `main` inicia un despliegue.

URL prevista: https://ruben-ads.github.io/portfolio-it/

## Seguridad y privacidad

- El repositorio del homelab se mantiene separado.
- No se incluyen direcciones IP privadas, credenciales, tokens, nombres internos de equipos ni endpoints de administración.
- Los enlaces de contacto directo no se publican hasta recibir autorización.
- Las descripciones de proyectos distinguen las tareas completadas de las verificaciones pendientes.

## Edición

Editar el contenido en `index.html` y los estilos en `assets/styles.css`. No requiere compilación ni dependencias de Node.js.

## Tecnologías

HTML5 · CSS3 · JavaScript · GitHub Actions · GitHub Pages
