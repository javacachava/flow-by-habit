# Documentación de Flow by Habit

Este índice sigue el esquema de [Diátaxis](https://diataxis.fr/): explicación, referencia y guías separadas. Empiece por [ARCHITECTURE.md](ARCHITECTURE.md).

## Arquitectura y plan

- [Arquitectura de Flow by Habit](ARCHITECTURE.md)
- [Hoja de ruta hacia producción](ROADMAP.md)
- [Especificación del producto: Flow by Habit — Automatización](SPEC.md)

## Decisiones de arquitectura (ADR)

- [ADR 0001: grafo visual con vista previa sin efectos](adr/0001-visual-dag.md)
- [ADR 0002: API con NestJS, Prisma y PostgreSQL, y dominio de grafos compartido](adr/0002-api-nestjs-prisma-postgresql.md)
- [ADR 0003: Ejecución con cola BullMQ, worker separado y pasos idempotentes](adr/0003-ejecucion-con-cola-y-pasos-idempotentes.md)
- [ADR 0004: Webhooks firmados, protección contra repetición y salida de red restringida](adr/0004-webhooks-firmados-y-salida-restringida.md)
- [ADR 0005: Identidad OIDC con sesión de servidor y aislamiento por espacio de trabajo](adr/0005-identidad-oidc-y-aislamiento-por-espacio.md)

## Prototipo actual

- [Arquitectura](prototype/architecture.md)
- [Alcance de revisión](prototype/acceptance.md)
- [Operación local](prototype/operations.md)
- [QA — Flow by Habit](QA.md)

## Identidad y diseño

- [Flow by Habit — identidad visual](design/BRAND.md)
- [Sistema visual — Flow by Habit](design/DESIGN-SYSTEM.md)

## Licencias y créditos

- [Licencias y recursos](licenses.md)
