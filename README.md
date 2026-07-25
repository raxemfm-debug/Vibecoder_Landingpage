# VibeCoder — Landing page

Página de venta del e-book **VibeCoder** ($21 USD, Hotmart).

**En vivo:** https://vibecoder-ia.netlify.app

---

## Cómo editar

Es un sitio estático de **un solo archivo**: todo (HTML, CSS y JS) vive en `index.html`. No hay build ni dependencias.

1. Edita `index.html`.
2. Ábrelo en el navegador para verlo.
3. Haz commit y push → Netlify despliega solo.

## Dónde está cada cosa en `index.html`

| Qué | Dónde |
|---|---|
| Enlace de pago de Hotmart | `const HOTMART_URL` (al final, en el `<script>`) — se aplica a **todos** los botones `.js-buy` |
| Bloque de precio | `<section id="oferta">` → `.pricebox` |
| Hero / titular | `<header class="hero">` |
| Preguntas frecuentes | sección FAQ, al final |
| Estilos | `<style>` en el `<head>` |

> Para cambiar el enlace de compra basta con editar `HOTMART_URL` en un solo sitio.

## Archivos

```
index.html              la landing completa
portada-C-puerta.png    portada del e-book
autor-jhoseph.jpg       foto del autor
firma-jhoseph-dorada.png
netlify.toml            configuración de despliegue y cabeceras
```

## Despliegue

Conectado a Netlify. Cada push a `main` publica automáticamente.

Si alguna vez hay que desplegar a mano: arrastrar esta carpeta al panel de Netlify.

## Datos del producto

- **Precio:** $21 USD · pago único · garantía de 7 días
- **Checkout:** https://pay.hotmart.com/B106772572P
- **Producto Hotmart:** ID 8140759
- **Instagram:** [@vibe.coderx](https://www.instagram.com/vibe.coderx)
