# Tega Oil × Vevil — Sorteo

Sitio estático HTML/CSS/JS vanilla en Hostinger. **LIVE: https://veviltegaoil.com** (Hostinger, deploy desde GitHub main).
**Todo el contenido se edita en `assets/js/config.js`.** Los campos opcionales vacíos no se muestran.

## Cómo pasar al modo "ganadores"
1. Subir las fotos a `assets/img/ganadores/` (cuadradas, ~800×800, JPG).
2. Completar `ganadores: [...]` en `config.js` (y `videoSorteo` si hay video).
3. Push. Apenas hay al menos un ganador, el sitio cambia solo: el hero dice "¡Ya tenemos ganadores!", se muestra la galería y se oculta "Cómo participar" y la cuenta regresiva.

## Datos cargados (Anexo I CONAJZAR firmado)
- Promo: **Vevil Premia tu Preferencia** — alcance nacional — 10/11/2026 al 31/03/2027
- Organizador: VEVIL EAS, RUC 80161517-8, Alas Paraguayas N° 631, Asunción, 0991 895 589
- Mecánica: compra de Gs. 100.000 en cualquier producto de la EESS; documento válido: factura física
- Premios: 4 Motos CF 125 (gris, blanco, blanco, negro — 2025) + 1 Cuadriciclo AU200 (blanco/naranja — 2026)
- Sorteo: 31/03/2027 — Lista de ganadores: 02/04/2027
- Exhibición: 5 sucursales (San Lorenzo, Barcequillo, Tramo Luque–San Bernardino, Ypacaraí, Cnel. Oviedo)
- No se publican la CI ni el nombre de la representante legal.

## Fotos de premios
- Recortadas desde las imágenes del cliente → `assets/img/premios/` (motos CFMOTO Papio, cuadriciclo blanco/naranja)
- Asignación confirmada por el cliente (Vero, Tega Oil): blancas = Papio SS blanca (x2), gris = Papio blanca/negra, negra = Papio negra/amarilla

El cliente confirmó (24/10/2026) que no hay más datos. Campos opcionales en `config.js` (hora, lugar, modalidad, N° CONAJZAR, redes) quedan vacíos y no se muestran; si llegan, se completan ahí y aparecen solos.

## Marca
- Base: negro `#0B0A0D` + violeta neón `#9803FB` / `#B44DFF` (señalética de la estación) + morado manual `#44063E`
- Detalles Vevil: degradado `#BCE036 → #1EFBAB`
- Logo Tega extraído en vector del manual de marca (`assets/img/tega-logo*.svg`, `tega-iso.svg`)

## Participación y sorteo (desde 05/12/2026)
- **Sin registro online ni sorteo web.** Se eliminaron el formulario, el panel `/admin/`, el backend PHP/MySQL (`server/`), la página `/en-vivo.html` y el servidor de prueba `_dev/`.
- Participación: el cliente escribe nombre, apellido, cédula y teléfono en la factura física (≥ Gs. 100.000) y la deposita en la **urna de la estación donde compró**.
- Sorteo: **manual**, sacando las facturas de la urna de cada estación. Cada premio se sortea solo entre las facturas de su sucursal; 1 suplente por premio.
- Textos actualizados: Cómo participar, FAQ, bases (cláusulas 5, 7 vía `modalidad` en `config.js`, 14) y `condiciones.html`.
- ⚠️ Las bases del sitio deben coincidir con lo presentado a CONAJZAR (el Anexo I firmado decía "bolillero electrónico").
- Si quedaron en Hostinger, borrar a mano: `public_html/server/config.php`, `public_html/server/data/` y la base MySQL.

## Premio por sucursal
Se edita en `assets/js/config.js` → `premios[].sucursal` (nombre corto de la lista de sucursales):
  - Cuadriciclo AU200 → Tramo Luque – San Bernardino
  - Moto gris → San Lorenzo (Ortiz Guerrero)
  - Moto blanca → Coronel Oviedo
  - Moto blanca → Ypacaraí
  - Moto negra → Barcequillo (Pratt Gill)

## Caché
Hostinger/CDN guarda JS/CSS 7 días. Todos los `<script>`/`<link>` llevan `?v=AAAAMMDDHHMM`: **al cambiar cualquier JS/CSS, actualizar la versión** (comando en el historial de commits: sed sobre index.html y condiciones.html). Las páginas .html se sirven con `no-cache`.

