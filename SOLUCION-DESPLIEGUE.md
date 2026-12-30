# Corrección del despliegue de Millanel

El sitio devolvía HTTP 301 hacia su propia dirección workers.dev. Ese bucle impedía descargar deployment.json y hacía fallar la comprobación de GitHub Actions.

Se eliminó la redirección circular, se conservó workers_dev: true y se reemplazó la ruta personalizada incorrecta por vars.SITE_URL. Los scripts de preparación y verificación ahora leen esa URL explícita. Se corrigió name a millanel-susana, que es el Worker existente conectado al repositorio.

La URL principal continúa siendo https://millanel-susana.cjherrera-trabajo.workers.dev/. El HTML, sitemap y robots no se modificaron. El verificador utiliza un User-Agent propio y muestra la causa técnica de los errores de conexión cuando está disponible.

Para repetirlo: una dirección workers.dev se habilita con workers_dev: true; no se declara como custom_domain. Solo debe existir una redirección cuando el origen y el destino son diferentes. SITE_URL, el canonical, el sitemap y robots deben referirse a la misma dirección principal.
