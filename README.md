# Bar Rubio · Fuente del Arco

Web del Bar Rubio (Calle Constitución, 3 · 06980 Fuente del Arco, Badajoz · 924 878 174).

Web en vivo: https://nexobalance.github.io/la-encina/

## Cómo está hecha
- Una sola página: `index.html` (HTML, CSS y JavaScript, sin dependencias). Solo carga las fuentes de Google Fonts.
- Se publica sola con GitHub Pages desde la rama `main`.

## Qué cambiar
- **Carta y precios**: lista `MENU` en `index.html` (parte, nombre, precio y nota opcional).
- **Horario**: lista `HOURS` (días, horas para pedir mesa y texto del horario).
- **Reservas por correo**: el formulario de mesa envía cada petición por correo.
  - Recomendado: consigue una clave gratis en web3forms.com (poniendo el correo donde quieres recibir las reservas) y ponla en `WEB3FORMS_KEY` en `index.html`. Así el correo no se ve en la web.
  - Sin clave, se usa FormSubmit con el correo de `RESERVAS` (la primera petición manda un correo de activación: hay que pulsar «Activate»).
  - Si el servicio no responde en 15 segundos, la web pide al cliente que llame por teléfono.
