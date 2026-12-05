# evelynrosas.me

Sitio web de Evelyn Rosas, consultora de marca y marketing. Es un sitio estático (HTML, CSS y un poco de JavaScript), sin dependencias ni paso de compilación, listo para GitHub Pages.

## Estructura

```
index.html        Inicio
sobre-mi.html     Sobre mí
trabajo.html      Trabajo
contacto.html     Contacto: Brand Therapy Call, opción 2 y preguntas frecuentes
formulario.html   Formulario de contacto
css/estilos.css   Estilos compartidos (colores en :root)
js/main.js        Menú, preguntas frecuentes, calendario y formulario
img/              Fotos, logos y favicon
```

Para cambiar un texto, edita el archivo `.html` de esa página. Para cambiar un color en todo el sitio, edita las variables al principio de `css/estilos.css`.

## Publicar en GitHub Pages

1. En el repositorio: **Settings → Pages**.
2. En **Source** elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guarda.
3. En un par de minutos el sitio queda en `https://TU-USUARIO.github.io/evelynrosas-web/`.

Cada vez que subas un cambio a `main`, la web se actualiza sola.

## Conectar el dominio evelynrosas.me

1. En **Settings → Pages → Custom domain** escribe `evelynrosas.me` y guarda (esto crea el archivo `CNAME`).
2. En el panel donde compraste el dominio, añade estos registros DNS:
   - Cuatro registros **A** para `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Un registro **CNAME** para `www` que apunte a `TU-USUARIO.github.io`
3. Cuando GitHub detecte el dominio (de minutos a 24 h), marca **Enforce HTTPS**.

Comprueba las IP en la guía oficial antes de configurarlas: https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site

## Cómo funciona

- **Diseño:** cada página lleva su propio `<style>` (copiado del diseño del canvas) y `css/web.css` añade el menú, los enlaces y la versión móvil.
- **Reservas:** todos los botones de Brand Therapy Call llevan a Calendly (https://calendly.com/evelynrosas/30min). En Contacto el calendario de Calendly va insertado.
- **Formulario:** se envía a info@evelynrosas.me con FormSubmit (`data-endpoint` en `formulario.html`). La primera vez que alguien lo envíe, FormSubmit manda un correo a info@ para activarlo: hay que confirmarlo una sola vez.
- **Instagram:** https://www.instagram.com/brandsandbites/
