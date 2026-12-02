# Clase 7 · Hallazgos hasta ahora (en curso)

Página: https://simonethg.github.io/minimoda-test/practicas/clase-07/kit/ (v1) e index-v2.html (v2). Fecha: 20/11/2026.

## Reto 1 · Lighthouse (v1): 70/100 · reporte en evidencias/lighthouse-v1.report.html

| # | Hallazgo | Criterio WCAG 2.2 | Elemento |
|---|---|---|---|
| L1 | Botón del carrito sin nombre accesible | 4.1.2 (A) | `button.icono-carrito` |
| L2 | Contraste insuficiente del precio de oferta (2,84:1, #999 sobre blanco) | 1.4.3 (AA) | `span.precio-oferta` |
| L3 | `<html>` sin atributo `lang` | 3.1.1 (A) | `html` |
| L4 | Foto principal sin `alt` | 1.1.1 (A) | `img campera-polar.png` |
| L5 | Botones de talle de 18×18 px (mínimo 24×24) | 2.5.8 (AA) | `button.talle` |
| L6 | «Agregar al carrito» con nombre accesible «btn-primary» | 2.5.3 (A) | `button#agregar` |

Pendiente: confirmar al menos dos en la página.

## Reto 4 · Celular, zoom y v2 (Playwright)

| # | Hallazgo | Criterio | Evidencia | ¿Lighthouse? |
|---|---|---|---|---|
| V1 | En v2, con menos de 600 px, el botón «Agregar al carrito» desaparece. Cambio NO pedido (el ticket MM-217 solo pedía el banner «Envío gratis», ver notas-v2.md) | visual / regresión | comparacion-v1-v2-375px.png | No |
| V2 | En 375 px la tabla de talles mide 636 px y obliga a desplazarse de costado (v1 y v2). Con zoom 200 % sobresale 4 px | 1.4.10 Reflow (AA) | v1-375px.png, v1-zoom200.png | No |
| V3 | El banner de cookies tapa el precio y los talles en 375 px | 2.4.11 (AA), confirmado con teclado (T5) | v1-375px.png | No |
| V4 | El banner superior corta el texto: «…en toda la colección de» | visual, a confirmar | v1-375px.png | No |

## Reto 2 · Teclado (v1), recorrido manual de Micaela el 01/12/2026

| # | Hallazgo | Criterio WCAG 2.2 | Cómo se encontró | ¿Lighthouse? |
|---|---|---|---|---|
| T1 | Al recorrer con Tab no se ve en qué elemento está el foco. La hoja de estilos lo apaga para toda la página: `*:focus{outline:none}` (estilos.css, línea 4) | 2.4.7 Foco visible (AA) | Recorrido con Tab y Shift+Tab, confirmado en el código | No |
| T2 | «Comprar ahora» es un `<div>` con `onclick`, no un botón: no recibe el foco con Tab ni se activa con Enter | 2.1.1 Teclado (A) | Recorrido con teclado: desde «Agregar al carrito», Tab salta directo al campo de email. Código: `<div class="btn btn-secundario" onclick=...>` | No |
| T4 | El campo de email del newsletter avisa el error solo con un borde rojo: no hay texto que diga qué está mal ni `aria-invalid`, así que un lector de pantalla o alguien que no distingue el rojo no se entera. Además, el campo no tiene etiqueta, solo el texto de ejemplo «Tu email» | 1.4.1 Uso del color (A), 3.3.1 Identificación de errores (A), 3.3.2 Etiquetas (A) | Recorrido con teclado: el borde queda rojo después de pasar por el campo. Código: clase `invalido` = `border:2px solid #DC2626`, sin mensaje | No |
| T5 | Al llegar con Tab al newsletter (campo de email y «Suscribirme»), el banner de cookies, fijo abajo, los tapa: el foco queda debajo del banner. Confirma V3 | 2.4.11 Foco no oculto (AA) | Recorrido con teclado | No |
| T3 | «Agregar al carrito» sí funciona con Enter y con la barra espaciadora | (cumple) | Recorrido con teclado | n/a |

## Reto 3 · Lector de pantalla (v1), con Chrome DevTools › Accessibility, 01/12/2026

Orca está instalado pero el atajo Super+Alt+S no está activo, así que se usó el árbol de accesibilidad de Chrome (lo que recibe el lector de pantalla).

| # | Elemento | Name que lee el lector | Hallazgo | Criterio | ¿Lighthouse? |
|---|---|---|---|---|---|
| S1 | Ícono del carrito | `""` (vacío), Role: button | El lector solo dice «botón». Confirma L1. Evidencia: evidencias/lector-carrito-sin-nombre.png | 4.1.2 (A) | Sí (L1) |
| S2 | Agregar al carrito | `btn-primary` | El nombre leído no coincide con el texto visible. Confirma L6 | 2.5.3 (A) | Sí (L6) |
| S3 | Campo de email | `Tu email` | El nombre sale del placeholder, no de una etiqueta. El lector lo anuncia, pero la etiqueta visible desaparece al escribir. Matiza T4: lo de 3.3.2 es por falta de etiqueta visible persistente | 3.3.2 (A) | No |

## Pendiente

- Reto 5: tabla final + 3 issues en micaelajara/minimoda-test (2 accesibilidad, 1 visual) con etiquetas `accesibilidad` y `visual`.
