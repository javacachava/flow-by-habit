# ADR 0005: Identidad OIDC con sesión de servidor y aislamiento por espacio de trabajo

- **Estado:** propuesta aceptada para la versión de producción; el prototipo no tiene identidad.
- **Fecha:** 2026-12-26

## Contexto

El producto es multiusuario y multiespacio: un miembro puede pertenecer a varios espacios, y ningún dato de un espacio debe ser visible desde otro. La especificación pide OIDC mediante una sesión de servidor (BFF) y aislamiento por espacio. Un error de autorización en una consulta es el fallo más probable y más grave de este tipo de producto.

## Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| **A. Código de autorización con PKCE gestionado por la API (BFF) y cookie de sesión `HttpOnly`** | Los tokens nunca llegan al navegador; revocación inmediata; sigue las recomendaciones actuales de seguridad de OAuth | Estado de sesión en el servidor; interfaz y API deben compartir origen |
| B. La SPA guarda los tokens | Sin estado en el servidor | Un XSS los roba; cuesta revocarlos |
| C. Usuarios y contraseñas propios | Control total | Superficie de ataque y obligaciones que un proveedor de identidad ya resuelve |

## Decisión

Se elige la **opción A**:

- **Flujo:** código de autorización con PKCE ([RFC 7636](https://www.rfc-editor.org/rfc/rfc7636)) ejecutado por la API; el proveedor devuelve el código a la API y esta guarda los tokens; el navegador recibe solo una cookie `HttpOnly`, `Secure` y `SameSite=Lax` del mismo origen. Se siguen las prácticas de [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) y se validan emisor, audiencia y firma.
- **Miembros:** `Member (workspace_id, oidc_issuer, oidc_subject)` es único. El espacio activo se toma de la membresía de la sesión, nunca de un parámetro del cliente sin comprobar.
- **Roles por espacio:** `admin`, `editor` y `viewer`, con la matriz siguiente (propuesta de partida, configurable).
- **Aislamiento en dos capas:**
  1. la capa de aplicación añade `workspace_id` a toda consulta mediante un repositorio por espacio;
  2. **seguridad por filas** de PostgreSQL ([documentación](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)) como defensa en profundidad: cada transacción fija el espacio con `set_config('app.workspace_id', ..., true)` y las políticas comparan `workspace_id` con ese valor. La aplicación se conecta con un rol sin privilegio para saltarse las políticas.
- **Denegación por defecto** y respuesta 404 (no 403) ante un recurso de otro espacio, para no revelar su existencia.
- **Auditoría** de publicación, aprobación, rotación de secretos, cambios de rol e inicios de sesión: quién, qué, cuándo; nunca tokens ni cargas útiles.

### Matriz de permisos inicial

| Acción | Administrador | Editor | Lector |
|---|:---:|:---:|:---:|
| Ver flujos, versiones y ejecuciones | sí | sí | sí |
| Editar borradores y publicar versiones | sí | sí | no |
| Ejecutar un flujo manualmente | sí | sí | no |
| Aprobar o rechazar un paso | sí | sí | no |
| Cancelar una ejecución | sí | sí | no |
| Crear, rotar o revocar secretos de webhook | sí | no | no |
| Gestionar miembros y roles | sí | no | no |

## Consecuencias

- Las pruebas de aceptación usan dos espacios y casos negativos: recurso ajeno (404), rol insuficiente (403), sesión caducada (401) y token CSRF ausente.
- El worker también fija el espacio de cada trabajo antes de tocar datos; un trabajo sin espacio se rechaza.
- Cambiar de proveedor de identidad solo afecta al módulo `identity`.

## Referencias

- [RFC 7636: PKCE](https://www.rfc-editor.org/rfc/rfc7636) y [RFC 9700: buenas prácticas de seguridad de OAuth 2.0](https://www.rfc-editor.org/rfc/rfc9700)
- [PostgreSQL: seguridad por filas](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [OWASP: hoja de autorización](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
