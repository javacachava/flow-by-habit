# Operación local

Node 24, `npm ci` y `npm run dev` en loopback (4332). `npm run build` produce `dist/` y `npm run preview` sirve esa compilación en 4333. `FLOW_ORIGIN` selecciona el servidor para las pruebas. No se requieren claves ni servicios y no se publicó el proyecto.

Los datos de ejemplo se guardan por origen en el navegador y no son confidenciales ni transaccionales. El reinicio restaura el flujo inicial y elimina el historial local tras confirmación. Un producto con ejecución real necesitaría autorización separada, autenticación, validación y ejecución en servidor, aislamiento, auditoría, límites y control de efectos externos. Esta demostración no los implementa.
