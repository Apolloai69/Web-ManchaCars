# Web-ManchaCars

Landing de captación de Manchacars (coches de ocasión, Ciudad Real) para Meta Ads. HTML y JavaScript en un solo archivo, sin compilación. Textos en español.

## Mapa
- `index.html`: la landing. La configuración está en el bloque `CONFIG`.
- `coches.js`: stock copiado de manchacars.com, con su fecha de lectura en la primera línea. Las fotos son `<id>.webp` y `<id>.png` en la raíz.
- `privacidad.html`: política de privacidad.
- `stock-diciembre/`: es una página de **AutoVallecas**, idéntica a la de su repositorio. No la uses como referencia de Manchacars.

## Reglas
- No cambies `FORM_ENDPOINT`, `WEB3FORMS_KEYS` ni `META_PIXEL_IDS` sin que lo pidan: de ellos dependen los leads y la medición.
- El guion que guarda los leads (`apps-script-leads.gs`) no está en este repositorio.
- Precio, kilómetros y disponibilidad salen de manchacars.com. Al actualizar `coches.js`, actualiza también su fecha.
- `DESTACADOS` son los coches que salen en los vídeos de campaña: se cambia con cada campaña.
- La cuota mensual es orientativa; conserva la nota legal.
- La página lleva `noindex` a propósito.
- El repositorio es público: ningún dato de clientes ni de leads.

## Comprobar
- En local: `python3 -m http.server 8000`. Los envíos del formulario son reales: para probar, vacía `FORM_ENDPOINT` y `WEB3FORMS_KEYS` en local y no subas ese cambio.
- Casi todo el tráfico llega del móvil por anuncios: mira primero a 390 px.
