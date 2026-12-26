# Hoja de ruta hacia producción

La [especificación](SPEC.md) define el producto final; esta hoja de ruta ordena el trabajo restante para llegar a él. Cada fase termina con criterios de salida comprobables.

## Situación actual

| Fase | Contenido | Estado |
|---|---|---|
| 0 | Editor, reglas del grafo y vista previa en el cliente | Hecha (v0.1.0) |
| 1 | Paquete compartido de dominio, API y base de datos | Pendiente |
| 2 | Identidad y espacios de trabajo | Pendiente |
| 3 | Versiones de flujo y editor conectado a la API | Pendiente |
| 4 | Motor de ejecución con cola y worker | Pendiente |
| 5 | Webhooks firmados, aprobaciones y pasos con inteligencia artificial | Pendiente |
| 6 | Observabilidad, endurecimiento y despliegue | Pendiente |

## Fase 1: dominio compartido, API y base de datos

- Extraer `src/domain.ts` a un paquete compartido (esquemas Zod y reglas del grafo) consumido por la SPA y por la API.
- Proyecto NestJS con módulos por capacidad, Prisma Migrate con el modelo de [ARCHITECTURE.md](ARCHITECTURE.md#82-producción-modelo-relacional-objetivo) y Docker Compose con PostgreSQL y Redis.
- **Salida:** `docker compose up` levanta la API y las bases de datos; una prueba de integración aplica las migraciones y valida un grafo con los mismos casos que `tests/domain.mjs`.

## Fase 2: identidad y espacios de trabajo

- Inicio de sesión OIDC con sesión de servidor, roles por espacio y seguridad por filas ([ADR 0005](adr/0005-identidad-oidc-y-aislamiento-por-espacio.md)).
- **Salida:** una prueba con dos espacios confirma que ninguna consulta cruza el límite; una petición sin sesión recibe 401 y un rol insuficiente, 403.

## Fase 3: versiones de flujo

- Borrador editable, publicación como versión inmutable y comparación entre versiones.
- El editor usa una interfaz de acceso a datos con dos implementaciones: local (demostración) y HTTP.
- **Salida:** publicar valida el grafo en el servidor (422 con la lista de errores); una versión publicada no se puede modificar, ni desde la API ni con SQL de la aplicación.

## Fase 4: motor de ejecución

- Worker NestJS con BullMQ, reserva de plaza por espacio en PostgreSQL, pasos idempotentes y reintentos con espera creciente ([ADR 0003](adr/0003-ejecucion-con-cola-y-pasos-idempotentes.md)).
- **Salida (criterios de aceptación de la especificación):**
  - construir inicio, transformación, condición y acción, y ejecutar las dos ramas;
  - rechazar un ciclo;
  - reiniciar el worker a mitad de una ejecución sin repetir pasos terminados;
  - mostrar el error de un paso fallido en el historial;
  - no ejecutar más de tres ejecuciones a la vez por espacio.

## Fase 5: webhooks, aprobaciones e inteligencia artificial

- Disparo por webhook con firma, ventana de tiempo e identificador único ([ADR 0004](adr/0004-webhooks-firmados-y-salida-restringida.md)); rotación de secretos.
- Pasos de aprobación y borradores de correo; clasificación con inteligencia artificial opcional y esquema de salida cerrado.
- **Salida:** un webhook repetido no duplica la acción; una firma inválida o una marca de tiempo fuera de ventana se rechazan; la clasificación nunca decide un efecto sin un paso de condición o aprobación.

## Fase 6: observabilidad, endurecimiento y despliegue

- Registros estructurados, métricas de cola y de pasos, retención de datos y copias de seguridad con restauración probada.
- Contenedores, proxy con HTTPS, límites de recursos y revisión de seguridad con la lista de [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) nivel 1 como mínimo.
- **Salida:** restauración de una copia verificada; prueba de carga con tres ejecuciones simultáneas por espacio y varios espacios; revisión de accesibilidad con lector de pantalla.

## Definición de terminado (todas las fases)

- Lint, tipos, compilación y pruebas pasan en CI; sin vulnerabilidades altas en `npm audit`.
- Documentación y ADR al día; registro de cambios actualizado.
- Sin secretos ni datos personales en el repositorio.
