# Veredo · sitio web

Sitio de Veredo: consultoría de LegalOps y LegalTech para áreas legales. Es HTML, CSS y JavaScript estático, sin dependencias ni paso de compilación.

## Estructura

- `index.html`: la página completa (estilos y script incluidos).
- `img/`: capturas reales de la plataforma, con datos de demostración.
- `video/`: videos del sitio (servicios, problema, diagnóstico y plataformas) con sus portadas.
- `favicon.svg`: el símbolo q.

## Verlo en local

Abre `index.html` en el navegador, o sirve la carpeta:

```
npx serve .
```

## Publicarlo

Cualquier hosting estático sirve (Vercel, Netlify, GitHub Pages). En Vercel: importa el repositorio y deja la configuración por defecto, sin comando de compilación.

## Pendientes antes de publicar

- Confirmar que `contacto@veredo.com.mx` existe y recibe correo.
- El formulario y la agenda guardan cada solicitud en Supabase (tabla `web.solicitudes`, función `solicitud_contacto_veredo`). Todavía no mandan aviso por correo: revisar la tabla o conectar un proveedor de correo.
