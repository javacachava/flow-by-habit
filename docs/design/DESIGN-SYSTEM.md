# Sistema visual — Flow by Habit

Nota del 24 de diciembre de 2026: los dos párrafos siguientes describen los prototipos estáticos de la raíz de esta carpeta. La app publicada (`app-vite`) usa la identidad de la sección final.

La propuesta usa verde profundo `#102321`/`#172E2C`, menta `#A5E3C8`, acento `#75B69A` y texto `#F2F6F3`. Space Grotesk e Inter se sirven localmente con sus licencias SIL OFL en `assets/`. El SVG original se conserva en `logo.svg`; el isotipo, favicon y variantes monocromáticas derivan del mismo vector.

Navegación, nodos, conectores, inspector, historial y diálogo comparten las escalas y radios de `tokens.json`. Los nodos son botones con estado seleccionado y foco visible; el lienzo admite desplazamiento interno y hay una presentación adaptable a móvil. Movimiento reducido respeta la preferencia del sistema. Fuentes de interacción efectivamente consultadas: n8n, Make y Zapier en `../../INVESTIGACION-FASE-01.md`; no se copiaron sus interfaces ni activos.

## Revisión visual · 1 diciembre 2026

El editor incorpora superficies verdes con profundidad, iconos diferenciados por tipo de paso y conectores claros, conservando nombres textuales y navegación con teclado. Iconos Lucide con licencia en `assets/icons/LICENSE`. Referencias de patrones: [n8n: historial](https://docs.n8n.io/workflows/executions/all-executions/) y [Zapier: editor](https://help.zapier.com/hc/en-us/articles/16722578092429-Use-the-editor-to-build-and-view-your-Zaps). No hay conexiones ni ejecución real.
# Validación visual de conexiones

El editor comunica destinos en texto además de dibujar conexiones y mantiene los nodos accesibles por teclado. Se consultaron las guías de [prevención de ciclos](https://next.reactflow.dev/examples/interaction/prevent-cycles) y [accesibilidad](https://next.reactflow.dev/learn/advanced-use/accessibility) de React Flow como referencia de interacción; esta revisión utiliza DOM y SVG propios, no React Flow ni un ejecutor de flujos.

## Lienzo de rutinas · 24 diciembre 2026

La app publicada dejó el panel oscuro de verde y menta, que se parecía a otras demos del kit solo por el tono, y adoptó una identidad propia: un estudio de luz con papel frío `#F4F6FB`, superficies blancas y tinta `#1B2238`. La navegación pasó de una barra lateral a una barra superior con dos pestañas (editor e historial), de modo que el lienzo ocupa todo el ancho útil. El lienzo lleva una malla de puntos y una barra flotante para añadir pasos.

El color tiene un significado fijo. Cada tipo de paso tiene el suyo: amarillo para el inicio manual, lila para transformar, azul para condiciones, coral para clasificar y menta para acciones. El mismo color aparece en la cabecera del nodo, en el punto de la lista de pasos, en el encabezado del inspector, en los puntos de ruta del historial y en el hilo del diálogo de detalles. Las ramas de una condición se distinguen además por texto («Sí» y «No» en el nodo, «Rama verdadera» y «Rama falsa» en el diálogo), así que el color nunca es la única señal.

La tipografía es Gabarito (variable, 400 a 900) para interfaz y títulos y Spline Sans Mono para JSON, fechas y contadores. Se retiraron las etiquetas en mayúsculas con espaciado, la numeración de las secciones, la tarjeta de espacio de trabajo y el punto de acento al final de los títulos. Los radios son 10 px en campos, 12 px en botones, 14 px en nodos, 20 px en paneles y 999 px en etiquetas y píldoras.

Al previsualizar, los nodos recorridos se iluminan en orden con un anillo de su propio color (900 ms por nodo y 320 ms de retraso entre nodos). Con `prefers-reduced-motion` el anillo aparece fijo, sin animación. El minimapa mide 156 × 104 px y vive en la esquina superior derecha del lienzo para no tapar los pasos que se añaden hacia abajo. Hasta 1100 px el inspector pasa debajo del lienzo; hasta 860 px la navegación ocupa todo el ancho; hasta 700 px la barra de añadir pasos deja de flotar; hasta 520 px se oculta el minimapa y los nodos miden 160 px; y hasta 380 px las pestañas pueden partir su texto en dos líneas para no desbordar a 320 px.
