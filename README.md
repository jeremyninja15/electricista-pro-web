# Electricista Pro — sitio público

Sitio de presentación, soporte y documentación legal del complemento Electricista Pro.

- Sitio: https://jeremyninja15.github.io/electricista-pro-web/
- Soporte: https://jeremyninja15.github.io/electricista-pro-web/soporte.html
- Privacidad: https://jeremyninja15.github.io/electricista-pro-web/privacidad.html
- Términos: https://jeremyninja15.github.io/electricista-pro-web/terminos.html

## Publicación del sitio

El repositorio incluye un flujo de GitHub Actions en .github/workflows/pages.yml que publica los archivos estáticos al hacer push a main. En Settings → Pages, selecciona GitHub Actions como fuente de publicación si GitHub todavía no la ha habilitado. Revisa la pestaña Actions para confirmar que el despliegue termine correctamente.

## Separación de componentes

Este repositorio contiene únicamente el sitio estático. El servidor MCP y su despliegue Railway permanecen en el repositorio privado electricista-pro.

## Privacidad y seguridad

El servidor MCP procesa parámetros para calcular y responder, pero no incorpora una base de datos ni almacenamiento persistente propio. El proveedor de alojamiento puede procesar registros operativos. El endpoint MCP es público y no requiere autenticación propia; no envíes información personal ni confidencial.

Los cálculos son orientativos y educativos. No sustituyen la normativa vigente, el diseño profesional ni la evaluación de personal competente.

## Revisión pública

Los casos de revisión preparados están en submission/REVIEW-CASES.md. Son borradores, no pruebas ejecutadas. Las anotaciones de herramientas y la demo grabada deben verificarse antes de enviar el complemento a revisión.

Desarrollado por Jeremy Louis.
