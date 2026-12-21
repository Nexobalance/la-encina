# Bar Rubio · Fuente del Arco

Web del Bar Rubio (Calle Constitución, 3 · 06980 Fuente del Arco, Badajoz · 924 878 174).

Web en vivo: https://nexobalance.github.io/la-encina/

## Cómo está hecha
- Una sola página: `index.html` (HTML, CSS y JavaScript, sin dependencias). Solo carga las fuentes de Google Fonts.
- Se publica sola con GitHub Pages desde la rama `main`.

## Qué cambiar
- **Carta y precios**: lista `MENU` en `index.html` (parte, nombre, precio y nota opcional).
- **Horario**: lista `HOURS` (días, horas para pedir mesa y texto del horario).
- **Reservas por correo**: el formulario de mesa envía cada petición al correo de la constante `RESERVAS` en `index.html`, a través de FormSubmit (formsubmit.co). La primera petición dispara un correo de activación: hay que pulsar «Activate». Después, FormSubmit facilita un código alias que se puede poner en `RESERVAS` en lugar del correo, para que no se vea en la web.
