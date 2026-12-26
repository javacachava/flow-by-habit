# ADR 0003: Ejecución con cola BullMQ, worker separado y pasos idempotentes

- **Estado:** propuesta aceptada para la versión de producción; el prototipo solo simula el recorrido.
- **Fecha:** 2026-12-26

## Contexto

Una ejecución debe sobrevivir a un reinicio, mostrar el error de un paso fallido y respetar el límite de tres ejecuciones simultáneas por espacio de trabajo. Las colas de trabajos entregan los mensajes *al menos una vez*: tras un reinicio, un trabajo detenido puede procesarse otra vez. El diseño tiene que ser correcto aunque un paso se intente dos veces.

## Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| **A. BullMQ (Redis) con worker separado y estado en PostgreSQL** | Reintentos con espera creciente, trabajos retrasados y detección de trabajos detenidos ya resueltos; la especificación lo prevé; Redis puede reconstruirse | Segundo almacén de datos; encolar tras confirmar en la base de datos es una escritura doble que hay que tratar |
| B. Cola en PostgreSQL (por ejemplo, pg-boss) | Una sola base de datos; encolar y crear la ejecución en la misma transacción | Menos rendimiento bruto; la especificación pide Redis; otro modelo de operación |
| C. Ejecutar dentro del proceso de la API | Lo más simple | Se pierde la ejecución al reiniciar; una carga alta bloquea la edición |
| D. Un motor de flujos duradero (Temporal u otro) | Garantías de ejecución muy fuertes | Operación pesada y desproporcionada para flujos de hasta 12 pasos |

## Decisión

Se elige la **opción A**, con PostgreSQL como fuente de verdad:

1. **Creación y encolado.** La API inserta la `Run` en estado `Encolada` y encola un trabajo con `jobId` igual al identificador de la ejecución. Si el proceso cae entre ambas operaciones, un **reconciliador** periódico vuelve a encolar las ejecuciones `Encolada` sin trabajo; BullMQ ignora un `jobId` ya existente mientras el trabajo se conserve ([identificadores de trabajo](https://docs.bullmq.io/guide/jobs/job-ids)), de modo que repetir el encolado es seguro.
2. **Límite por espacio de trabajo.** Los grupos con límite de concurrencia de BullMQ pertenecen a la edición de pago ([documentación](https://docs.bullmq.io/bullmq-pro/groups/concurrency)). Con la edición libre, el worker reserva la plaza en PostgreSQL: dentro de una transacción con un bloqueo asesor por espacio (`pg_advisory_xact_lock`) cuenta las ejecuciones `EnEjecucion` y, si hay plaza, marca la suya. Si no la hay, devuelve el trabajo a la cola con una espera.
3. **Pasos idempotentes.** Cada paso se identifica por `(run_id, node_key)`. El worker crea o recupera ese `NodeRun`; si ya está `Correcto`, lo omite. El efecto del paso (por ejemplo, un `ResultRecord`) se escribe en la misma transacción que el cambio de estado y tiene su propia restricción de unicidad. El resultado es una entrega *al menos una vez* con un efecto *una sola vez*.
4. **Reintentos.** Hasta 3 intentos con espera exponencial ([reintentos en BullMQ](https://docs.bullmq.io/guide/retrying-failing-jobs)), solo para errores recuperables (tiempo agotado, error 5xx de un servicio). Un error de validación o de configuración falla de inmediato con su código.
5. **Trabajos detenidos.** Un trabajo cuyo worker cae se devuelve a la cola ([trabajos detenidos](https://docs.bullmq.io/guide/workers/stalled-jobs)); el paso idempotente hace inocuo el reintento.
6. **Instantánea inmutable.** El worker lee la versión publicada de la ejecución, nunca el borrador, y la entrada y la salida de cada paso quedan acotadas en tamaño.
7. **Aprobaciones.** Un paso con aprobación deja la ejecución en `EsperandoAprobacion` sin ocupar un trabajo de la cola; la decisión del miembro encola la continuación.

## Consecuencias

- Redis puede perderse sin perder datos: el reconciliador reconstruye la cola desde PostgreSQL.
- El código de cada tipo de paso debe ser seguro ante reintentos; una revisión de código y una prueba de «ejecutar dos veces» por tipo de paso lo comprueban.
- Si el límite por espacio llegara a ser un cuello de botella, el cambio de cola se limita al adaptador del módulo `runs`.

## Referencias

- [BullMQ: identificadores de trabajo](https://docs.bullmq.io/guide/jobs/job-ids), [reintentos](https://docs.bullmq.io/guide/retrying-failing-jobs) y [trabajos detenidos](https://docs.bullmq.io/guide/workers/stalled-jobs)
- [PostgreSQL: bloqueos asesores](https://www.postgresql.org/docs/current/explicit-locking.html#ADVISORY-LOCKS)
- [pg-boss: cola sobre PostgreSQL](https://github.com/timgit/pg-boss)
