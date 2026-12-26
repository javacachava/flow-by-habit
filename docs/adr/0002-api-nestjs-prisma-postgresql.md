# ADR 0002: API con NestJS, Prisma y PostgreSQL, y dominio de grafos compartido

- **Estado:** propuesta aceptada para la versión de producción; el prototipo no tiene servidor.
- **Fecha:** 2026-12-26

## Contexto

En el prototipo, las reglas del grafo (un inicio, hasta 12 pasos, una salida por rama, sin ciclos, JSON válido) viven en `src/domain.ts` como funciones puras de TypeScript, y el estado es un documento en `localStorage`. En producción el servidor debe ser la autoridad: un cliente modificado no puede publicar un grafo inválido. Además hacen falta versiones inmutables, datos por espacio de trabajo, restricciones de unicidad que sostengan la idempotencia y migraciones controladas.

## Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| **A. NestJS, Prisma y PostgreSQL, con un paquete de dominio compartido** | Un solo lenguaje; las reglas del grafo y los esquemas Zod se reutilizan tal cual en cliente y servidor; módulos con inyección de dependencias por capacidad; Prisma Migrate y cliente tipado; PostgreSQL ofrece restricciones, transacciones y `jsonb` | Prisma no expresa todas las restricciones en su esquema; NestJS añade ceremonia para una API pequeña |
| B. Rutas de servidor de Next.js con Prisma | Menos piezas; un solo despliegue | El worker y los webhooks de larga duración quedan acoplados al ciclo de vida de la aplicación web; el editor es una SPA y no necesita un servidor de interfaz |
| C. Spring Boot y PostgreSQL | Ecosistema maduro; ya demostrado en [Counterfield](https://github.com/javacachava/counterfield) | Las reglas del grafo habría que reescribirlas en Java y mantenerlas en paridad con el cliente |
| D. FastAPI y PostgreSQL | Rápido de escribir; ya usado en el diseño de otros prototipos del portafolio | Mismo problema de paridad de reglas; el worker y la cola de Node serían un segundo lenguaje |
| E. Una base de documentos | Encaja con el grafo como documento | Se pierden las restricciones relacionales que impiden duplicados y cruces entre espacios |

## Decisión

Se elige la **opción A**:

- **Paquete de dominio compartido** (`packages/domain`): esquemas Zod, `validGraph`, límites y tipos. La SPA lo usa para validar al editar; la API lo ejecuta de nuevo antes de publicar y es la que decide.
- **NestJS** con módulos `identity`, `workspaces`, `workflows`, `runs`, `webhooks` y `approvals`; un proceso de API y otro de worker que comparten código.
- **PostgreSQL** como fuente de verdad. La configuración de cada paso se guarda en `jsonb`, acotada por el esquema Zod del tipo de paso y por una restricción de tamaño.
- **Prisma Migrate** para el esquema. Lo que Prisma no expresa (restricciones de unicidad parciales, disparadores que impiden modificar una versión publicada, políticas de seguridad por filas) se escribe en SQL dentro de la propia migración y se prueba en CI.
- **Versiones inmutables:** publicar crea `WorkflowVersion` número N con sus pasos y conexiones; las ejecuciones apuntan a una versión, nunca al borrador.
- **Errores de validación** devueltos como `application/problem+json` ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)) con la lista de pasos afectados.

## Consecuencias

- Hay que mantener el paquete de dominio con versionado propio; un cambio de reglas exige migrar los grafos publicados o conservar la regla anterior para las versiones antiguas.
- Las pruebas de integración necesitan PostgreSQL real (contenedor), no una simulación: las restricciones forman parte del comportamiento.
- El contrato de la API se describe con OpenAPI y la SPA usa tipos generados.

## Referencias

- [NestJS: módulos y proveedores](https://docs.nestjs.com/modules)
- [Prisma: transacciones](https://www.prisma.io/docs/orm/prisma-client/queries/transactions) y [Prisma Migrate](https://www.prisma.io/docs/orm/prisma-migrate)
- [PostgreSQL: tipos JSON](https://www.postgresql.org/docs/current/datatype-json.html)
- [RFC 9457: detalles de problema para APIs HTTP](https://www.rfc-editor.org/rfc/rfc9457)
