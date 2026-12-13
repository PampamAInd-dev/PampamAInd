# PampamAInd

Landing de PampamAInd · *Tecnología simple para negocios de verdad.* Consultora tecnológica para profesionales, comercios y pymes sin área de sistemas.

Una pareja de bailarines hecha de puntos de oro cuenta lo que hacemos mientras bajás: se transforma en una página web, una tijera que corta la cinta de inauguración, un rompecabezas que encaja y un apretón de manos. Después vienen los clientes, cómo trabajamos y el contacto, donde la pareja vuelve a bailar al lado del formulario.

Sitio estático en un solo archivo HTML (estilos, código y puntos de las figuras van adentro), sin frameworks ni build.

## Estructura

```
index.html      la landing, versión clara (papel crema)
oscura.html     la misma landing en versión oscura (fondo noche)
assets/         logos, fuentes, fotos y videos de los clientes
marca/mail/     firma e imágenes del Gmail de PampamAInd
consultora/     la landing anterior de la consultora
```

Las fuentes del manual (Grenze Gotisch para titulares, Source Sans 3 para textos) van locales en `assets/fuentes/`, en woff2 y con su licencia OFL. La mano del apretón sale del modelo "generic-hand" de @webxr-input-profiles/assets (licencia MIT, crédito dentro del HTML).

## Ver en local

```bash
python3 -m http.server 8000
```

Después abrí http://localhost:8000 (o http://localhost:8000/oscura.html).

## Pendientes

- **Formulario de contacto:** se envía con FormSubmit (`FORM_ENDPOINT` en `index.html` y `oscura.html`) a pampamaind@gmail.com, con el mail de la persona como dirección de respuesta. El primer envío manda un mail de activación a esa casilla: hay que tocar "Activate Form" una sola vez.
- **Links del pie:** WhatsApp, LinkedIn, Instagram y GitHub todavía apuntan a `#`.
- **Landing anterior:** quedó en `/consultora/`. Decidir si se mantiene o se borra.
