# PampamAInd

Landing de PampamAInd · *Tecnología simple para negocios de verdad.* Consultora tecnológica para profesionales, comercios y pymes sin área de sistemas.

Una pareja de bailarines hecha de puntos de oro cuenta lo que hacemos mientras bajás: se transforma en una página web, una tijera que corta la cinta de inauguración, un rompecabezas que encaja y un apretón de manos. Después vienen los clientes, cómo trabajamos y el contacto, donde la pareja vuelve a bailar al lado del formulario.

Sitio estático en un solo archivo HTML (estilos, código y puntos de las figuras van adentro), sin frameworks ni build.

## Estructura

```
index.html      la landing, versión oscura (fondo noche), con botón arriba a la derecha para pasar a la clara
clara.html      abre la principal en versión clara (para links viejos)
oscura.html     redirige a la principal (para links viejos)
assets/         logos, fuentes, fotos y videos de los clientes
marca/mail/     firma e imágenes del Gmail de PampamAInd
consultora/     la landing anterior de la consultora
```

Las fuentes del manual (Grenze Gotisch para titulares, Source Sans 3 para textos) van locales en `assets/fuentes/`, en woff2 y con su licencia OFL. La mano del apretón sale del modelo "generic-hand" de @webxr-input-profiles/assets (licencia MIT, crédito dentro del HTML).

## Ver en local

```bash
python3 -m http.server 8000
```

Después abrí http://localhost:8000 (el botón de arriba a la derecha cambia entre oscura y clara con un fundido, sin recargar).

## Pendientes

- **Formulario de contacto:** se envía a una aplicación web de Google Apps Script en la cuenta pampamaind@gmail.com (`FORM_ENDPOINT` en `index.html`), que manda el mail con el diseño de la marca y la respuesta va a la persona.
- **Links del pie:** LinkedIn y GitHub listos. Instagram no tiene link todavía, así que su ícono está oculto (el SVG está en un comentario del pie). El pie no lleva WhatsApp; el formulario pide mail o teléfono.
- **Landing anterior:** quedó en `/consultora/`. Decidir si se mantiene o se borra.
