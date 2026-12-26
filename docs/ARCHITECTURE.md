# Arquitectura de Flow by Habit

Este documento sigue el esquema [arc42](https://arc42.org/) en versión reducida y usa el modelo [C4](https://c4model.com/) para los diagramas. Describe dos cosas por separado, para que nadie confunda una con la otra:

- **Prototipo (hoy):** lo que el repositorio ejecuta realmente.
- **Producción (objetivo):** el diseño al que se llegaría, derivado de la [especificación](SPEC.md) y razonado en los [ADR](adr).

## 1. Objetivos y alcance

Flow by Habit permite a un equipo pequeño construir flujos de trabajo cortos (hasta 12 pasos), publicarlos y ejecutarlos con trazabilidad. El valor está en que el flujo sea legible, validado y repetible, no en la cantidad de integraciones.

| Objetivo | Cómo se mide |
|---|---|
| Un flujo publicado no cambia | Cada ejecución apunta a una versión inmutable; editar crea otra versión ([ADR 0002](adr/0002-api-nestjs-prisma-postgresql.md)) |
| Un evento no produce su efecto dos veces | Una repetición del mismo webhook no crea otra ejecución; un reintento de un paso no repite su efecto ([ADR 0003](adr/0003-ejecucion-con-cola-y-pasos-idempotentes.md), [ADR 0004](adr/0004-webhooks-firmados-y-salida-restringida.md)) |
| Un grafo inválido nunca se ejecuta | La validación del cliente y la del servidor aplican las mismas reglas; un ciclo se rechaza |
| Un espacio de trabajo no ve a otro | Pruebas con dos espacios; cada consulta filtra por espacio ([ADR 0005](adr/0005-identidad-oidc-y-aislamiento-por-espacio.md)) |
| El fallo es visible | Cada ejecución y cada paso muestran estado, código de error y mensaje |
| Un reinicio del worker conserva el estado | La ejecución se reanuda desde la base de datos, sin repetir pasos terminados |

**Fuera de alcance** (de la especificación): competir con plataformas generales de automatización, mercado de nodos, navegación web autónoma, varios conectores OAuth y scripts del usuario.

## 2. Restricciones

- Grafo dirigido acíclico, un único inicio, máximo 12 pasos y 3 ejecuciones simultáneas por espacio de trabajo.
- Las cargas útiles están acotadas; los secretos se cifran o viven en un almacén de secretos; los tokens nunca se registran.
- Sin dirección arbitraria del usuario ni salida abierta a la red: los pasos no llaman a URL elegidas por quien edita el flujo.
- La clasificación con inteligencia artificial es opcional y el correo funciona en modo de borrador por defecto.
- El prototipo debe poder alojarse como sitio estático y no puede recoger datos personales.

## 3. Contexto

```mermaid
flowchart LR
    author(["Autor del flujo"])
    approver(["Aprobador"])
    caller["Sistema externo<br/>envía webhooks firmados"]
    fbh["Flow by Habit<br/>editor, versiones y ejecuciones"]
    idp["Proveedor OIDC<br/>identidad"]
    ai["API de IA<br/>opcional"]
    mail["Correo<br/>modo borrador"]
    author --> fbh
    approver --> fbh
    caller -->|"POST firmado"| fbh
    fbh -->|"inicio de sesión"| idp
    fbh -.->|"clasificación"| ai
    fbh -.-> mail
    classDef optional stroke-dasharray: 4 3,color:#5b6470
    class ai,mail optional
```

## 4. Estrategia de la solución

| Decisión | Prototipo (hoy) | Producción (objetivo) | Registro |
|---|---|---|---|
| Dónde viven las reglas del grafo | Funciones puras en `src/domain.ts` | Paquete compartido; el servidor valida de nuevo y decide | [ADR 0002](adr/0002-api-nestjs-prisma-postgresql.md) |
| Edición | React Flow más lista accesible e inspector | Igual | [ADR 0001](adr/0001-visual-dag.md) |
| Qué se ejecuta | Nada: vista previa de la ruta | Una versión publicada e inmutable del flujo | ADR 0002 |
| Motor | No existe | Worker separado, cola BullMQ y estado en PostgreSQL | [ADR 0003](adr/0003-ejecucion-con-cola-y-pasos-idempotentes.md) |
| Disparo externo | No existe | Webhook con firma HMAC, ventana de tiempo e identificador único | [ADR 0004](adr/0004-webhooks-firmados-y-salida-restringida.md) |
| Identidad | No existe | OIDC con sesión de servidor y roles por espacio | [ADR 0005](adr/0005-identidad-oidc-y-aislamiento-por-espacio.md) |

## 5. Vista de bloques

### 5.1 Prototipo (hoy)

```mermaid
flowchart TB
    subgraph browser["Navegador"]
        ui["Interfaz React<br/>App · lista · inspector · historial"]
        canvas["Lienzo React Flow<br/>carga diferida"]
        domain["Dominio puro y esquemas Zod<br/>domain.ts"]
        store[("localStorage<br/>flow-by-habit-vite-demo-v1")]
    end
    ui --> canvas
    ui --> domain
    canvas --> domain
    domain --> store
    domain --> preview["Vista previa de la ruta<br/>sin efectos"]
```

El estado completo es un documento versionado (`version: 1`, `revision`, pasos, conexiones y recorridos). Se valida con Zod antes de usarse; si no cumple el esquema, no se sobrescribe. La `revision` permite avisar de cambios hechos en otra pestaña, sin garantizar concurrencia.

### 5.2 Producción (objetivo)

```mermaid
flowchart TB
    user(["Usuario"])
    caller["Sistema externo"]
    subgraph borde["Borde"]
        proxy["Proxy inverso<br/>HTTPS"]
    end
    subgraph app["Aplicación"]
        spa["SPA React<br/>editor"]
        api["API NestJS<br/>BFF, flujos, versiones, webhooks"]
        worker["Worker NestJS<br/>ejecuta los pasos"]
    end
    subgraph data["Datos"]
        pg[("PostgreSQL<br/>fuente de verdad")]
        redis[("Redis<br/>cola BullMQ")]
        secrets["Almacén de secretos"]
    end
    idp["Proveedor OIDC"]
    ai["API de IA<br/>opcional"]
    user --> proxy
    caller --> proxy
    proxy --> spa
    proxy --> api
    api --> idp
    api --> pg
    api --> redis
    api --> secrets
    redis --> worker
    worker --> pg
    worker -.-> ai
```

La API y el worker comparten código, pero se despliegan como procesos distintos: un fallo o una carga alta del worker no impide editar ni publicar. El estado de cada ejecución se guarda en PostgreSQL; Redis solo reparte trabajo y puede reconstruirse a partir de la base de datos.

## 6. Vista de ejecución

### 6.1 Edición y validación en el prototipo

```mermaid
flowchart TD
    start(["Conectar dos pasos"]) --> srcOk{"Origen válido<br/>para la rama"}
    srcOk -->|"no"| rej["Rechazar"]
    srcOk -->|"sí"| replace["Sustituir la conexión<br/>de esa rama"]
    replace --> valid{"Grafo válido"}
    valid -->|"ciclo, destino inicial<br/>o duplicado"| rej
    valid -->|"sí"| save["Guardar y subir revisión"]
    save --> done(["Estado actualizado"])
```

Las reglas son las de `validGraph`: un solo paso de inicio, identificadores únicos, una conexión por pareja origen y rama, sin autoconexiones, ningún destino que sea el inicio, ramas `true` y `false` solo en condiciones, rama `next` en el resto, y ausencia de ciclos.

### 6.2 Publicación de una versión (objetivo)

```mermaid
sequenceDiagram
    actor A as Autor
    participant S as SPA
    participant P as API
    participant D as PostgreSQL
    A->>S: Publicar el borrador
    S->>P: POST /workflows/id/versions
    P->>P: Autenticar y comprobar rol de editor
    P->>P: Validar grafo, limites y configuracion de cada paso
    alt Grafo invalido
        P-->>S: 422 con la lista de errores por paso
    else Grafo valido
        P->>D: Insertar version con pasos y conexiones, estado publicada
        D-->>P: Version numero N
        P-->>S: 201 con el identificador de la version
    end
```

Una versión publicada no se modifica: cambiar un flujo crea la versión N+1. Las ejecuciones en curso siguen con la versión con la que empezaron.

### 6.3 Ejecución disparada por un webhook (objetivo)

```mermaid
sequenceDiagram
    participant C as Sistema externo
    participant P as API
    participant D as PostgreSQL
    participant Q as Cola BullMQ
    participant W as Worker
    C->>P: POST webhook con id, marca de tiempo y firma
    P->>P: Verificar firma sobre el cuerpo sin interpretar y ventana de tiempo
    P->>D: Insertar ejecucion en cola, unica por espacio e identificador del evento
    alt Evento repetido
        D-->>P: Conflicto de unicidad
        P-->>C: 200 con la ejecucion ya existente
    else Evento nuevo
        P->>Q: Encolar con el identificador de la ejecucion
        P-->>C: 202 aceptado
    end
    Q->>W: Entregar trabajo
    W->>D: Reservar plaza del espacio y marcar en ejecucion
    loop Cada paso del camino
        W->>D: Crear o recuperar el paso, unico por ejecucion y nodo
        W->>W: Ejecutar con limite de tiempo
        W->>D: Guardar resultado y estado en una transaccion
    end
    W->>D: Marcar la ejecucion como terminada o fallida
```

La entrega de la cola es *al menos una vez*: un trabajo puede repetirse tras un reinicio. Por eso el estado de cada paso vive en la base de datos y el efecto de un paso (por ejemplo, el registro guardado) se escribe en la misma transacción que su estado, con una restricción de unicidad que impide duplicarlo ([ADR 0003](adr/0003-ejecucion-con-cola-y-pasos-idempotentes.md)).

### 6.4 Estados de una ejecución y de un paso (objetivo)

```mermaid
stateDiagram-v2
    [*] --> Encolada
    Encolada --> EnEjecucion: plaza disponible en el espacio
    Encolada --> Cancelada: cancelada por un miembro
    EnEjecucion --> EsperandoAprobacion: paso con aprobacion
    EsperandoAprobacion --> EnEjecucion: aprobada
    EsperandoAprobacion --> Fallida: rechazada o caducada
    EnEjecucion --> Terminada: ultimo paso correcto
    EnEjecucion --> Fallida: error no recuperable o reintentos agotados
    EnEjecucion --> Cancelada: cancelada por un miembro
    Terminada --> [*]
    Fallida --> [*]
    Cancelada --> [*]
```

Cada paso (`NodeRun`) tiene un ciclo más corto: pendiente, en ejecución, correcto, fallido u omitido (rama no elegida). Un paso fallido guarda el código y el mensaje de error para mostrarlos en el historial.

## 7. Vista de despliegue

- **Prototipo:** archivos estáticos (`dist/`) servidos desde cualquier alojamiento; sin servidor propio.
- **Producción:** contenedores para la SPA, la API, el worker, PostgreSQL y Redis detrás de un proxy con HTTPS. El worker escala horizontalmente. Una copia de seguridad diaria de PostgreSQL con restauración probada; Redis no requiere copia, porque puede reconstruirse desde la base de datos ([ADR 0003](adr/0003-ejecucion-con-cola-y-pasos-idempotentes.md)).

## 8. Modelo de datos

### 8.1 Prototipo: entidades de los esquemas Zod

```mermaid
erDiagram
    STATE ||--|{ NODE : "de 1 a 12"
    STATE ||--o{ EDGE : "hasta 24"
    STATE ||--o{ RUN : "hasta 50"
    NODE ||--o{ EDGE : "origen"
    NODE ||--o{ EDGE : "destino"
    RUN ||--|{ RUN_STEP : "recorre"

    STATE {
        int version "literal 1"
        int revision "control entre pestañas"
    }
    NODE {
        string id PK
        string type "manual transform condition classify action"
        string name "hasta 80 caracteres"
        string config "JSON de hasta 4000 caracteres"
        number x "de menos 5000 a 5000"
        number y "de menos 5000 a 5000"
    }
    EDGE {
        string id PK
        string source FK
        string target FK
        string branch "next true false"
    }
    RUN {
        string id PK
        datetime at
    }
    RUN_STEP {
        string id "identificador del paso"
        string type
        string name
        string branch "nula si es el ultimo"
    }
```

### 8.2 Producción: modelo relacional objetivo

Las once entidades de la [especificación](SPEC.md), con las claves y restricciones que sostienen las garantías de la sección 1.

```mermaid
erDiagram
    WORKSPACE ||--o{ MEMBER : "tiene"
    WORKSPACE ||--o{ WORKFLOW : "contiene"
    WORKSPACE ||--o{ WEBHOOK_SECRET : "custodia"
    WORKFLOW ||--|{ WORKFLOW_VERSION : "se publica en"
    WORKFLOW_VERSION ||--|{ NODE : "define"
    WORKFLOW_VERSION ||--o{ EDGE : "define"
    WORKFLOW_VERSION ||--o{ RUN : "se ejecuta como"
    RUN ||--|{ NODE_RUN : "ejecuta pasos"
    NODE_RUN ||--o| APPROVAL : "puede requerir"
    NODE_RUN ||--o| RESULT_RECORD : "puede producir"
    MEMBER ||--o{ APPROVAL : "decide"
    WORKFLOW ||--o{ WEBHOOK_SECRET : "se firma con"

    WORKSPACE {
        uuid id PK
        text name
        int max_concurrent_runs "por defecto 3"
        timestamptz created_at
    }
    MEMBER {
        uuid id PK
        uuid workspace_id FK
        text oidc_issuer
        text oidc_subject "unico con el emisor"
        text role "admin editor viewer"
    }
    WORKFLOW {
        uuid id PK
        uuid workspace_id FK
        text name
        uuid published_version_id FK "puede ser nula"
        timestamptz archived_at
    }
    WORKFLOW_VERSION {
        uuid id PK
        uuid workflow_id FK
        int number "unico por flujo"
        text status "draft published"
        text graph_hash
        timestamptz published_at
    }
    NODE {
        uuid id PK
        uuid version_id FK
        text key "unico por version"
        text type
        text name
        jsonb config "acotado"
        numeric x
        numeric y
    }
    EDGE {
        uuid id PK
        uuid version_id FK
        text source_key
        text target_key
        text branch "next true false"
    }
    RUN {
        uuid id PK
        uuid workspace_id FK
        uuid version_id FK
        text status
        text trigger_kind "manual webhook"
        text trigger_event_id "unico por espacio"
        jsonb input "acotado"
        text error_code
        timestamptz started_at
        timestamptz finished_at
    }
    NODE_RUN {
        uuid id PK
        uuid run_id FK
        text node_key "unico por ejecucion"
        int attempts
        text status
        jsonb output "acotado"
        text error_code
        timestamptz finished_at
    }
    APPROVAL {
        uuid id PK
        uuid node_run_id FK "unico"
        uuid decided_by FK
        text status "pending approved rejected expired"
        timestamptz decided_at
    }
    RESULT_RECORD {
        uuid id PK
        uuid workspace_id FK
        uuid node_run_id FK "unico"
        text kind "record email_draft"
        jsonb payload "acotado"
    }
    WEBHOOK_SECRET {
        uuid id PK
        uuid workspace_id FK
        uuid workflow_id FK
        bytea secret_ciphertext
        text key_id
        text status "active previous revoked"
    }
```

Restricciones que sostienen las garantías:

- `RUN (workspace_id, trigger_event_id)` único: una repetición de un webhook no crea otra ejecución.
- `NODE_RUN (run_id, node_key)` único y `RESULT_RECORD (node_run_id)` único: un reintento no duplica el efecto de un paso.
- `NODE`, `EDGE` y `WORKFLOW_VERSION` no se actualizan una vez publicada la versión (se impide con un disparador o con permisos de la base de datos).
- Toda tabla de negocio lleva `workspace_id`, directo o por su ejecución; el aislamiento se refuerza con seguridad por filas ([ADR 0005](adr/0005-identidad-oidc-y-aislamiento-por-espacio.md)).

## 9. Conceptos transversales

| Tema | Decisión |
|---|---|
| Validación | Un paquete compartido con los esquemas Zod y las reglas del grafo; el servidor nunca confía en la validación del cliente |
| Seguridad | Sesión de servidor, roles por espacio, secretos cifrados, firma de webhooks, sin salida de red abierta; criterios de [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) nivel 1 como mínimo |
| Clasificación con IA | Paso opcional; envía solo los campos que el paso declara, con límite de tamaño y de tiempo; la respuesta se valida contra un esquema cerrado y nunca decide un efecto por sí sola |
| Correo | Modo de borrador por defecto: se guarda un `RESULT_RECORD` de tipo `email_draft`; enviar exige configuración explícita y una aprobación |
| Observabilidad | Registros estructurados con identificadores de ejecución y de paso, sin cargas útiles ni secretos; métricas de cola, duración y errores por tipo de paso |
| Datos | Retención configurable de ejecuciones y de cargas útiles; borrado por espacio |
| Accesibilidad | WCAG 2.2 AA: el lienzo tiene una alternativa completa con lista e inspector |

## 10. Calidad

| Escenario | Respuesta esperada |
|---|---|
| Se envía dos veces el mismo webhook | Una sola ejecución; la segunda respuesta devuelve la existente |
| El worker se reinicia a mitad de una ejecución | La ejecución se reanuda; los pasos terminados no se repiten y no se duplica ningún efecto |
| Un espacio dispara más ejecuciones que su límite | Las excedentes esperan en cola; no se pierden ni se ejecutan más de tres a la vez |
| Un miembro de otro espacio solicita un recurso ajeno | 404 sin revelar su existencia |
| Un grafo con ciclo llega a la API | 422 con el paso afectado; nada se guarda |
| Falla un paso con un error recuperable | Reintento con espera creciente hasta agotar los intentos; después, `Fallida` con el motivo visible |

## 11. Riesgos y deuda técnica

| Riesgo | Mitigación |
|---|---|
| La cola entrega *al menos una vez* | Pasos idempotentes con restricciones de unicidad; el estado vive en PostgreSQL |
| El límite por espacio no viene resuelto en la versión libre de BullMQ (los grupos con límite de concurrencia son de la edición de pago) | Reserva de plaza en PostgreSQL con bloqueo asesor por espacio ([ADR 0003](adr/0003-ejecucion-con-cola-y-pasos-idempotentes.md)) |
| Una carga útil o un paso saturan el worker | Límites de tamaño y de tiempo por paso y por ejecución; cola dedicada para la clasificación con IA |
| Un secreto de webhook se filtra | Rotación con dos secretos activos durante un periodo y revocación inmediata ([ADR 0004](adr/0004-webhooks-firmados-y-salida-restringida.md)) |
| La configuración JSON de cada paso no tiene un esquema por tipo | En el prototipo solo exige un objeto; en producción cada tipo de paso define su esquema cerrado |

## 12. Glosario

- **Flujo (workflow):** grafo de pasos con un único inicio.
- **Versión:** copia inmutable de un flujo publicado.
- **Ejecución (run):** una pasada por una versión, con su propia entrada.
- **Paso (node run):** la ejecución de un nodo dentro de una ejecución.
- **Rama:** salida de una condición (`true` o `false`) o salida única (`next`).
- **Idempotente:** repetir la operación produce el mismo efecto que hacerla una vez.
- **BFF:** servidor intermedio que guarda los tokens y entrega al navegador solo una cookie de sesión.
