# Flow by Habit

**Editor visual de flujos de trabajo: pasos de inicio, transformación, condición, clasificación y acción, unidos por ramas verdaderas y falsas, con validación del grafo y vista previa de la ruta.**
El repositorio contiene el prototipo funcional de la interfaz y el diseño de la arquitectura de ejecución de producción (API, cola de trabajos, webhooks firmados e identidad).

*English: visual workflow editor with validated directed acyclic graphs, conditional branches and a route preview. Includes the production architecture design: API, job queue, signed webhooks and identity.*

[![CI](https://github.com/javacachava/flow-by-habit/actions/workflows/ci.yml/badge.svg)](https://github.com/javacachava/flow-by-habit/actions/workflows/ci.yml)

[Demo en vivo](https://oliverascencio.com/demos/flow-by-habit/) · [Arquitectura](docs/ARCHITECTURE.md) · [Hoja de ruta](docs/ROADMAP.md) · [Decisiones (ADR)](docs/adr) · [Índice de documentación](docs/README.md)

![Editor de Flow by Habit con el lienzo, el inspector y la lista de pasos](docs/evidence/editor-1440.png)

## Estado

> **Prototipo, versión 0.1.0.** El editor y las reglas del grafo funcionan y están probados. No hay servidor ni motor de ejecución: la «ejecución» es una vista previa que recorre el grafo, y los datos de ejemplo viven en el navegador.

| Área | Estado | Detalle |
|---|---|---|
| Editor visual | Implementado | Lienzo con React Flow (`@xyflow/react`), cargado bajo demanda: mover, conectar, zoom y minimapa en escritorio. Si el lienzo no carga, la lista de pasos y el inspector permiten seguir editando. |
| Reglas del grafo | Implementado | Un único inicio manual, hasta 12 pasos y 24 conexiones, una salida por rama, condiciones con rama verdadera y falsa, sin ciclos y con configuración JSON validada. Dominio puro en `src/domain.ts`. |
| Vista previa de la ruta | Simulado | Recorre el grafo desde el inicio, elige la rama según el valor `example` de la condición y guarda el camino (hasta 50 recorridos). No evalúa transformaciones, no invoca inteligencia artificial y no ejecuta acciones. |
| Persistencia | Simulado | `localStorage` versionado, con aviso de cambios entre pestañas. No es privado, compartido ni transaccional. |
| Español, inglés y accesibilidad | Implementado | Interfaz bilingüe, siete anchos de pantalla, movimiento reducido, teclado y comprobación automática con axe en Chromium, Firefox y WebKit. |
| API, base de datos y espacios de trabajo | Diseñado | NestJS, Prisma y PostgreSQL. Ver [ADR 0002](docs/adr/0002-api-nestjs-prisma-postgresql.md). |
| Motor de ejecución | Diseñado | Worker separado con BullMQ y Redis, pasos idempotentes y límite por espacio. Ver [ADR 0003](docs/adr/0003-ejecucion-con-cola-y-pasos-idempotentes.md). |
| Webhooks firmados | Diseñado | Firma HMAC, ventana de tiempo y protección contra repetición. Ver [ADR 0004](docs/adr/0004-webhooks-firmados-y-salida-restringida.md). |
| Identidad y aislamiento | Diseñado | OIDC con sesión de servidor (BFF) y aislamiento por espacio de trabajo. Ver [ADR 0005](docs/adr/0005-identidad-oidc-y-aislamiento-por-espacio.md). |
| Clasificación con inteligencia artificial y correo | Diseñado | Opcional y desactivada por defecto; el correo funciona en modo de borrador. |
| Mercado de nodos, scripts de usuario, conectores OAuth y navegación autónoma | Fuera de alcance | El producto es un editor de flujos pequeños, no un competidor de plataformas generales de automatización. |

## Qué incluye

- **Cinco tipos de paso:** inicio manual, transformación, condición, clasificación y acción. Cada paso tiene un nombre opcional y una configuración JSON de hasta 4000 caracteres; la condición exige un valor booleano `example`.
- **Edición con puntero o con teclado:** arrastrar conectores entre pasos, o elegir el destino de cada rama desde el inspector. La lista de pasos es la alternativa accesible completa al lienzo.
- **Validación en el dominio:** al conectar y al guardar se comprueban el límite de pasos, la unicidad de identificadores, una salida por rama, la ausencia de ciclos y el JSON de cada paso. Un estado dañado en el almacenamiento no se sobrescribe.
- **Vista previa e historial:** cada recorrido guarda una instantánea inmutable de los pasos y de la rama elegida; las ramas verdadera y falsa se pueden comprobar cambiando el valor de la condición.
- **Interfaz:** español e inglés, tema claro, tipografías alojadas en la aplicación, movimiento reducido y enlace de salto.

## Stack

| Capa | Prototipo (hoy) | Producción (objetivo) |
|---|---|---|
| Interfaz | React 19, Vite 8, TypeScript estricto, React Flow 13 | Igual, con el dominio de grafos compartido con el servidor |
| Validación | Zod 4 en el dominio | El mismo esquema en el cliente y en la API |
| Datos | `localStorage` versionado | PostgreSQL con Prisma Migrate; versiones de flujo inmutables |
| API | No existe | NestJS con módulos por capacidad |
| Ejecución | Vista previa en el navegador | Worker separado con BullMQ y Redis |
| Identidad | No existe | OIDC con sesión de servidor (BFF) |
| Pruebas | Dominio, Playwright y axe | Además pruebas de integración con contenedores y de aislamiento entre espacios |
| Despliegue | Archivos estáticos | Contenedores detrás de un proxy inverso con HTTPS |

## Empezar

Requisitos: Node 24 (`nvm use`) y npm.

```sh
npm ci
npm run dev        # http://127.0.0.1:4332/
```

Verificación completa, igual que en CI:

```sh
npm run lint && npm run typecheck && npm run build
npx playwright install --with-deps chromium firefox webkit
npm run preview &  # sirve dist/ en http://127.0.0.1:4333/
FLOW_ORIGIN=http://127.0.0.1:4333 npm test
```

El botón de reinicio de la interfaz restaura el flujo inicial y borra el historial local tras confirmación.

## Estructura

```text
src/
  domain.ts       Esquemas Zod, validación del grafo, operaciones puras y vista previa de la ruta
  useFlow.ts      Estado persistido en localStorage y control de revisión entre pestañas
  App.tsx         Editor, lista de pasos, inspector e historial
  Canvas.tsx      Lienzo React Flow (carga diferida)
  identity.css    Identidad visual: un color por tipo de paso
public/           Marca, tipografías (Gabarito, Spline Sans Mono) y sus licencias
tests/            domain.mjs (reglas del grafo) y site.mjs (interfaz, siete anchos, axe, tres navegadores)
docs/             Arquitectura, hoja de ruta, ADR, especificación, QA, diseño y evidencias
```

## Documentación

| Documento | Contenido |
|---|---|
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Contexto, bloques, flujos de ejecución, modelo de datos, seguridad y calidad, con diagramas |
| [ROADMAP.md](docs/ROADMAP.md) | Fases hacia producción y criterios de aceptación |
| [adr/](docs/adr) | Decisiones de arquitectura con alternativas y consecuencias |
| [SPEC.md](docs/SPEC.md) | Especificación del producto de producción |
| [QA.md](docs/QA.md) | Registro histórico de verificaciones del prototipo |
| [design/](docs/design) | Identidad de marca y sistema visual |

## Calidad y seguridad

- TypeScript estricto, ESLint, compilación y pruebas en cada cambio (GitHub Actions con permisos de solo lectura y acciones fijadas por *commit*).
- `npm audit` y Dependabot semanal. Política de reporte en [SECURITY.md](SECURITY.md).
- El prototipo no recoge datos personales ni se conecta a servicios externos: todo lo que se ve es ficticio y permanece en el navegador.

## Licencia y créditos

El código y los textos propios se publican bajo licencia MIT (véase [LICENSE](LICENSE)). Las tipografías (Gabarito y Spline Sans Mono, SIL OFL), React Flow y React (MIT) y los iconos Lucide (ISC) conservan sus licencias; el detalle está en [docs/licenses.md](docs/licenses.md).

Autoría: Oliver Ascencio · [oliverascencio.com](https://oliverascencio.com)
