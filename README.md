# VivaStore · Tienda de suscripciones de streaming

**[Español](#español) · [English](#english)**

Sitio web estático (HTML, CSS y JavaScript sin dependencias de compilación) de una tienda de suscripciones de streaming: catálogo, selección de servicios, checkout con varios métodos de pago y flujo de confirmación.
*Static website (plain HTML, CSS and JavaScript, no build step) for a streaming-subscription store: catalog, service selection, multi-method checkout and a confirmation flow.*

> Proyecto de demostración. Los datos de pago y de contacto (cuentas, teléfonos, ID de Binance, QR) son **marcadores de posición**; no es una tienda en operación. Los logotipos pertenecen a sus respectivos dueños y se usan solo de forma ilustrativa.
> *Demo project. Payment and contact details (accounts, phones, Binance ID, QR) are **placeholders**; this is not a live store. Logos belong to their respective owners and are used for illustration only.*

---

# Español

## Qué incluye

- **Catálogo** de servicios (Netflix, Disney+, HBO Max, Prime Video, Spotify, Paramount+, Crunchyroll, ViX) con precios en USD generados desde JavaScript.
- **Checkout** con datos del cliente, resumen del pedido y selección de método de pago.
- **Flujos de pago:** Binance Pay (QR e ID), pago directo (transferencia / billetera móvil) y confirmación por WhatsApp con mensaje prellenado; PayPal está preparado pero deshabilitado.
- **Páginas:** inicio, contacto, sobre nosotros, política de privacidad, pago confirmado.
- **Diseño responsivo** (consultas `@media`) y sin frameworks.

## Cómo verlo

No necesita instalación. Desde la carpeta del proyecto:

```bash
python -m http.server 8000
```

y abra `http://localhost:8000`.

---

# English

## What's inside

- **Catalog** of services (Netflix, Disney+, HBO Max, Prime Video, Spotify, Paramount+, Crunchyroll, ViX) with USD prices rendered from JavaScript.
- **Checkout** with customer details, order summary and payment-method selection.
- **Payment flows:** Binance Pay (QR and ID), direct payment (bank transfer / mobile wallet) and WhatsApp confirmation with a prefilled message; PayPal is wired up but disabled.
- **Pages:** home, contact, about, privacy policy, payment confirmed.
- **Responsive design** (`@media` queries), no frameworks.

## Run it

No install needed. From the project folder:

```bash
python -m http.server 8000
```

then open `http://localhost:8000`.

---

MIT © SmokeTKg