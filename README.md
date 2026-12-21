# Bar Rubio · Fuente del Arco

Web del Bar Rubio (Calle Constitución, 3 · 06980 Fuente del Arco, Badajoz · 924 878 174).

Web en vivo: https://nexobalance.github.io/bar-rubio/

## Cómo está hecha
- Una sola página: `index.html` (HTML, CSS y JavaScript, sin dependencias). Solo carga las fuentes de Google Fonts.
- Se publica sola con GitHub Pages desde la rama `main`.

## Qué cambiar
- **Carta y precios**: lista `MENU` en `index.html` (parte, nombre, precio y nota opcional).
- **Horario**: lista `HOURS` (días, horas para pedir mesa y texto del horario).
- **Reservas por WhatsApp**: en `index.html`, busca `const WHATSAPP = ''` y pon el número con prefijo de país, sin espacios ni + (por ejemplo `34600111222`). El cliente elige día, hora, personas y nombre, ve el mensaje «Hola, quería reservar una mesa…» y lo envía por WhatsApp. Mientras el número esté vacío, el botón llama al teléfono del bar.
- **Reseñas de Google**: constante `RESENAS` en `index.html`. Ahora abre la ficha del bar en Google Maps; si pones el enlace de «Pedir reseñas» del Perfil de Empresa de Google, abrirá directamente la ventana para opinar.
