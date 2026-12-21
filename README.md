# Bar Rubio · Fuente del Arco

Web del Bar Rubio (Calle Constitución, 3 · 06980 Fuente del Arco, Badajoz · 924 878 174).

Web en vivo: https://nexobalance.github.io/la-encina/

## Cómo está hecha
- Una sola página: `index.html` (HTML, CSS y JavaScript, sin dependencias). Solo carga las fuentes de Google Fonts.
- Se publica sola con GitHub Pages desde la rama `main`.

## Qué cambiar
- **Carta y precios**: lista `MENU` en `index.html` (parte, nombre, precio y nota opcional).
- **Horario**: lista `HOURS` (días, horas para pedir mesa y texto del horario).
- **Reservas por WhatsApp**: busca `const WHATSAPP = ''` y pon el número con prefijo, sin espacios (por ejemplo `34600111222`). Mientras esté vacío, la web pide llamar por teléfono.
