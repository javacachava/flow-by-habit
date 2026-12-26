# QA — Flow by Habit

> Registro histórico de la revisión del prototipo. Menciona maquetas estáticas, capturas y pruebas de revisión que pertenecen al repositorio de portafolio y no se incluyen aquí; las pruebas de este repositorio están en `tests/` y se describen en el README.

30 noviembre 2026. `node tests/ui.mjs`: Chromium en 360, 390, 430, 768, 1440 y 1920 px; selección, edición, adición, JSON inválido, vista previa, filtrado, detalle y persistencia, sin errores JS detectados ni desbordamiento del documento. Comprobados fallback sin JavaScript y recorrido básico en Firefox a 390 px. Capturas reales en `captures/`.

`node tests/extra.mjs`: enlace de salto y navegación con teclado; axe automático en editor, historial y diálogo sin infracciones detectadas; límite de 12 pasos y reinicio local. Una carga aislada local llegó a network idle en 1017 ms: no representa rendimiento de producción. Se inspeccionó visualmente el escritorio. Pendientes: WebKit (biblioteca del sistema ausente), lector de pantalla y dispositivos físicos. Las pruebas automáticas no certifican accesibilidad. Esta interfaz no demuestra ejecución de flujos ni integración real.

## Nueva revisión visual · 1 diciembre 2026

`CHROMIUM_PATH=/usr/bin/google-chrome node tests/ui.mjs` pasó seis anchuras, flujo de edición, JSON, historial, fallback sin JS y Firefox 390. Una primera ejecución detectó contraste insuficiente en el número de navegación activo a 1440 px; se corrigió y la repetición aprobó axe. `tests/extra.mjs` pasó teclado, axe móvil y límite de 12 pasos. Continúan pendientes WebKit, lector de pantalla y hardware físico.

Se añadieron conexiones y ramas condicionales de muestra. `tests/branches.mjs` comprobó ambas ramas y el rechazo de ciclos; la previsualización permanece local y no ejecuta integraciones.

`tests/invariants.mjs` comprobó que eliminar un paso no cree ciclos, que las conexiones explícitas al paso eliminado terminen, que las condiciones requieran un booleano y que JSON inválido de otro paso detenga la vista previa. También verificó la alineación de conectores tras cambios de tamaño y de vista, axe y recorrido en Firefox. `tests/ui.mjs` volvió a pasar seis anchuras y `tests/extra.mjs` pasó teclado y límite de pasos. Son validaciones locales de interfaz, no garantías de un ejecutor real.

## WebKit automatizado · 1 diciembre 2026

`tests/webkit-front.mjs` comprobó vista previa simulada en 390 y 1440 px, ausencia de desbordamiento y errores de página, y axe en 390 sin infracciones automáticas. `tests/webkit-depth.mjs` comprobó una alternativa visible sin JavaScript en 390. El navegador WebKit de Playwright se ejecutó con bibliotecas aisladas en `/tmp`; ver `09-qa/validacion-webkit.md`. Son pruebas puntuales en WebKit automatizado, no una prueba de Safari en dispositivo físico ni una certificación.

En `tests/webkit-depth.mjs` se comprobaron además el rechazo de ciclos, ambas ramas y el historial local a 1440 px.

## Revisión bilingüe y retorno al editor · 1 diciembre 2026

`tests/flow-language.mjs` comprobó en español el editor y el historial en siete anchos de 320 a 1920 px, navegación móvil, axe automático en ambas vistas a 390 y 1440 y en el diálogo a 390. En Chromium verificó rechazo de ciclos y JSON inválido, ramas verdadera y falsa, historial, conservación del paso y nombre personalizado, confirmación antes de descartar cambios, selector sin JavaScript, vuelta real del historial y ciclos repetidos simulados de `pagehide`/`pageshow`. Firefox y WebKit automatizados verificaron una rama, cambio de idioma y recuperación de conectores tras ciclos simulados. `tests/flow-autoname.mjs` comprobó que los nombres predeterminados cambian de idioma sin reescribir los personalizados; `tests/test_flow_translation.py` verificó la generación y rechazo de textos o etiquetas sin traducción. No hubo solicitudes externas en el recorrido instrumentado. Las capturas españolas están en `captures/spanish-390.webp` y `captures/spanish-1440.webp`.

En inglés volvieron a pasar `tests/ui.mjs` en seis anchos y Firefox, `tests/branches.mjs` y `tests/invariants.mjs` en Chromium y Firefox. Faltan revisión editorial, lector de pantalla y dispositivos físicos. El editor sigue siendo una simulación local sin ejecución, integración ni efecto externo reales.

`tests/flow-case-links.mjs` comprobó los enlaces equivalentes en las fichas Astro y el portal de revisión. Se regeneraron las portadas desde las capturas locales; `npm run check` terminó sin errores ni avisos, `npm run build` generó 94 páginas y `tests/static-build.mjs` verificó la salida compilada.

## Frontend React/Vite independiente · 2 diciembre 2026

Se inspeccionaron capturas reales de escritorio y móvil en `app-vite/evidence/`. Pasaron lint, tipos y build; `npm audit --audit-level=high` registró cero vulnerabilidades y `npm ci --dry-run` terminó correctamente. La plantilla CI del subproyecto no se ejecutó en GitHub. El build dividió el lienzo React Flow del paquete inicial; Vite mostró un aviso de directiva `use no memo` del runtime de React Compiler, sin impedir la compilación.

`tests/domain.mjs` verificó validación de JSON, límite de 12 pasos, conexiones, rechazo de ciclos, ambas ramas y conservación de instantáneas. `npm test` sobre el build comprobó en Chromium 320/360/390/430/768/1440/1920 el lienzo, lista accesible, vista previa, historial y retorno; axe automático no detectó infracciones en editor y diálogo a 390/1440. También verificó conexión y movimiento reales con puntero, rechazo de ciclo visual, cambios sin guardar, estado bloqueado o incompatible, detección de otra pestaña, carga diferida del lienzo y respaldo mediante lista e inspector si falla la carga. Firefox y WebKit automatizados comprobaron condiciones, vista previa e idioma. `tests/flow-language.mjs` volvió a verificar la revisión estática anterior y el enlace español del portafolio; también se verificaron las fichas ES/EN hacia la app nueva.

La ejecución y sus resultados son simulados. No hay motor, webhook, IA, worker ni acciones externas, y el aviso entre pestañas no es transaccional. Faltan revisión editorial, lector de pantalla y controles táctiles en dispositivos físicos.

Después se comprobó el título localizado y se repitió la prueba profunda en la última compilación. El sitio principal compilado pasó rutas, imágenes y enlaces en 390/1440 y WebKit; el menú también pasó la nueva prueba de foco en ambos modos de movimiento.
