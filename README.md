# La Encina · Fuente del Arco

Web del restaurante La Encina (Fuente del Arco, Badajoz): cocina extremeña de siempre, a la brasa de leña de encina.

Web en vivo: https://nexobalance.github.io/la-encina/

## Cómo está hecha
- Una sola página: `index.html` (HTML, CSS y JavaScript, sin dependencias). Solo carga las fuentes de Google Fonts.
- Se publica sola con GitHub Pages desde la rama `main`.

## Cosas que cambiar antes de abrir de verdad
- **Contenido de ejemplo**: carta, precios, productores, horario, dirección exacta y teléfono son provisionales.
- **Reservas por WhatsApp**: en `index.html`, busca `const WHATSAPP = ''` y pon el número con prefijo, sin espacios (por ejemplo `34600111222`). Desde ese momento, los formularios de reserva y de eventos abren WhatsApp con el mensaje escrito.
- **Horario**: objeto `HOURS` en `index.html`.
- **Carta**: lista `MENU`; menús de temporada: `SEASONS`.
