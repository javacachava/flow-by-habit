# Especificación del producto: Flow by Habit — Automatización

> Extracto del plan maestro. Describe la versión de producción objetivo. El prototipo implementa solo una parte; consulte la sección *Estado* del README.

**Slug:** `flow-by-habit`. **MVP:** editor y ejecutor de flujos pequeños con cinco nodos autorizados.

- Nodos: trigger manual/webhook firmado; transformación con reglas JSON declarativas; condición; clasificación IA opcional; guardar registro o preparar email como acción de demo (dos salidas de la misma familia de acción). Grafo dirigido acíclico, máximo 12 nodos y 3 ejecuciones simultáneas por espacio en demo. Historial, estados, reintentos, cancelación cooperativa y aprobación previa a efectos externos. Sin nodos de código arbitrario.
- Arquitectura: React/TS + React Flow, NestJS + Prisma/Postgres, BullMQ/Redis worker separado, OIDC mediante sesión BFF; OpenAI opcional, correo en modo stub por defecto. Webhooks con firma y protección de replay; sin URL arbitraria de usuario ni egress abierto. Validar grafo antes de publicar. Jobs idempotentes por run/node; retry con backoff acotado.
- Datos: Workspace, Member, Workflow, WorkflowVersion, Node, Edge, Run, NodeRun, Approval, ResultRecord, WebhookSecret. Snapshot inmutable por ejecución; payloads acotados, secretos cifrados/secret store, no log de tokens.
- Identidad: `#172E2C`, `#A5E3C8`, `#75B69A`, `#F2F6F3`; Space Grotesk + Inter. Nodos legibles, conectores semánticos, historial técnico y minimapa. (La app publicada usa desde el 24 de diciembre de 2026 papel frío, tinta `#1B2238`, un color por tipo de paso y Gabarito + Spline Sans Mono; ver `DESIGN-SYSTEM.md`.)
- Aceptación: construir trigger→transformación→condición→acción, ejecutar dos ramas, rechazar ciclo, replay no duplica acción, worker reinicia y conserva estado, error visible, ejecución aislada por workspace.
- Excluye: competidor de n8n, marketplace de nodos, navegación web autónoma, conectores OAuth múltiples, scripts de usuario.



