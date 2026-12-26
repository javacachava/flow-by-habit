# ADR 0004: Webhooks firmados, protección contra repetición y salida de red restringida

- **Estado:** propuesta aceptada para la versión de producción; el prototipo no recibe webhooks.
- **Fecha:** 2026-12-26

## Contexto

Un sistema externo dispara un flujo con una petición HTTP. Esa petición llega de fuera de la confianza del producto: puede ser falsificada, alterada o repetida por un atacante que la haya capturado. Además, un flujo que pudiera llamar a direcciones elegidas por quien lo edita permitiría usar el servidor para alcanzar la red interna (SSRF). La especificación pide firma, protección contra repetición y «sin URL arbitraria de usuario ni salida abierta».

## Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| **A. Firma HMAC-SHA256 de `id.marca_de_tiempo.cuerpo` con ventana de tiempo e identificador único** | Verifica integridad y origen; la marca de tiempo limita la repetición y el identificador la elimina; es una variante del enfoque que usan Stripe, GitHub y Standard Webhooks (HMAC sobre el cuerpo; Stripe y Standard Webhooks incluyen además la marca de tiempo), con bibliotecas en muchos lenguajes | El emisor debe implementar la firma; hay que custodiar y rotar el secreto |
| B. Token fijo en la URL o en una cabecera | Trivial de usar | No protege el cuerpo; el token aparece en registros y en historiales; se puede repetir sin límite |
| C. TLS mutuo | Autenticación fuerte del emisor | Pesado para emisores comunes; gestión de certificados |
| D. OAuth con credenciales de cliente | Estándar para integraciones entre servidores | Excesivo para un disparo simple; añade un servidor de autorización |

## Decisión

Se elige la **opción A**, siguiendo el esquema de la especificación [Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md):

- **Cabeceras:** identificador del evento, marca de tiempo en segundos y firma. La firma es HMAC-SHA256 ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)) sobre `id.marca_de_tiempo.cuerpo`, calculada con el **cuerpo sin interpretar**: se verifica antes de analizar el JSON.
- **Comparación en tiempo constante** de la firma recibida con la esperada.
- **Ventana de tiempo** de 5 minutos: una marca de tiempo fuera de la ventana se rechaza con 401.
- **Repetición:** `Run (workspace_id, trigger_event_id)` es único. Un evento repetido devuelve la ejecución existente (200) y no crea otra, y los pasos son idempotentes ([ADR 0003](0003-ejecucion-con-cola-y-pasos-idempotentes.md)).
- **Secretos:** uno por flujo, generado por el servidor, mostrado una sola vez y guardado cifrado (cifrado autenticado con una clave del almacén de secretos y un identificador de clave). La rotación mantiene dos secretos activos durante un periodo, y la revocación es inmediata.
- **Límites:** tamaño máximo del cuerpo, límite de peticiones por espacio y respuesta rápida (202); el procesamiento ocurre en el worker.
- **Respuestas que no filtran:** una firma inválida y un flujo inexistente reciben la misma respuesta.

### Salida de red

- Los tipos de paso del producto no aceptan una URL escrita por el usuario. Las únicas llamadas salientes son a la API de inteligencia artificial (dirección fija, opcional) y, si se configura, al servicio de correo.
- Si algún día un paso necesitara llamar a una dirección externa, se exigiría una lista de destinos permitidos, la resolución del nombre antes de conectar, el bloqueo de rangos privados, de enlace local y de metadatos de la nube, la desactivación de redirecciones y límites de tiempo y de tamaño, según la [guía de OWASP contra SSRF](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html).
- La red de contenedores del worker permite salida únicamente a los destinos fijos.

## Consecuencias

- El emisor recibe documentación de la firma y ejemplos de verificación en varios lenguajes.
- Las pruebas de aceptación incluyen casos negativos: firma alterada, cuerpo modificado, marca de tiempo antigua y futura, identificador repetido y secreto revocado.
- Quedan fuera los conectores salientes arbitrarios; es una limitación deliberada del producto, no una carencia.

## Referencias

- [Standard Webhooks](https://www.standardwebhooks.com/)
- [Stripe: verificar la firma de los webhooks](https://docs.stripe.com/webhooks)
- [GitHub: validar entregas de webhooks](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)
- [RFC 2104: HMAC](https://www.rfc-editor.org/rfc/rfc2104)
- [OWASP: prevención de SSRF](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
